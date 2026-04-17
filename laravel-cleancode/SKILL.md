---
name: laravel-cleancode
description: >
  Clean, secure, structured, and maintainable Laravel 12+ coding standards.
  Use this skill EVERY TIME the user requests to create, review, or fix Laravel code —
  including Controllers, Services, Repositories, Requests, Resources, Actions, Migrations, Tests, or folder
  structures. Also active when the user mentions "Laravel", "Inertia", "API endpoint", "Eloquent",
  "Form Request", "PHP clean code", or requests a code review for a Laravel project.
---

# Laravel 12+ Clean Code Standard

This guide regulates code writing standards across all layers of a Laravel application. 
Read specific references only when needed:

- **Security & Authorization** → `references/security.md`
- **Testing Standards** → `references/testing.md`
- **Performance & Caching** → `references/performance.md`
- **Full Code Examples** → `references/examples.md`

---

## 1. Layer Architecture

```
Request → Controller → Service → Repository → Model
                ↓           ↓
           FormRequest   Action (optional, for side effects)
                ↓
           Resource/Response
```

### Layer Responsibilities

| Layer | Responsibility | FORBIDDEN |
|---|---|---|
| Controller | Receive requests, call services, return responses | Business logic, direct queries |
| FormRequest | Validation & input authorization | Business logic |
| Service | Business orchestration, DB transactions | Direct queries to Model |
| Repository | Eloquent queries, CRUD, pagination | Business logic |
| Action | Isolated side-effects (notif, log, etc) | Complex queries |
| Resource | JSON output transformation | Business logic |

---

## 2. Controller

### API Controller (JSON)
```php
namespace App\Http\Controllers\API;

use App\Helpers\Response\{ApiResponse, ResponseCode};
use App\Http\Controllers\Controller;
use App\Http\Requests\{ItemCreateRequest, ItemUpdateRequest, ItemDeleteRequest, PaginationRequest};
use App\Http\Resources\ItemResource;
use App\Services\ItemService;
use Illuminate\Http\JsonResponse;
use Symfony\Component\HttpFoundation\Response;

class ItemController extends Controller
{
    public function __construct(
        protected ItemService $itemService
    ) {}

    public function index(PaginationRequest $request): JsonResponse
    {
        try {
            $data = $this->itemService->getPaginate($request->validated());
            return ApiResponse::success(ItemResource::collection($data), ResponseCode::SUCCESS, $data);
        } catch (\Throwable $e) {
            return ApiResponse::error(ResponseCode::TIMEOUT_DB, Response::HTTP_INTERNAL_SERVER_ERROR, $e->getMessage());
        }
    }

    public function store(ItemCreateRequest $request): JsonResponse
    {
        try {
            $data = $this->itemService->save($request->validated());
            return ApiResponse::success(new ItemResource($data));
        } catch (\Throwable $e) {
            return ApiResponse::error(ResponseCode::FAILED_INSERT_DB, Response::HTTP_INTERNAL_SERVER_ERROR, $e->getMessage());
        }
    }

    public function show(string $id): JsonResponse
    {
        $data = $this->itemService->getById($id);
        if (!$data) {
            return ApiResponse::error(ResponseCode::NOT_FOUND_DB, Response::HTTP_NOT_FOUND);
        }
        return ApiResponse::success(new ItemResource($data));
    }

    public function update(ItemUpdateRequest $request, string $id): JsonResponse
    {
        try {
            $data = $this->itemService->update($request->validated(), $id);
            if (!$data) {
                return ApiResponse::error(ResponseCode::NOT_FOUND_DB, Response::HTTP_NOT_FOUND);
            }
            return ApiResponse::success(new ItemResource($data));
        } catch (\Throwable $e) {
            return ApiResponse::error(ResponseCode::FAILED_UPDATE_DB, Response::HTTP_INTERNAL_SERVER_ERROR, $e->getMessage());
        }
    }

    public function destroy(ItemDeleteRequest $request, ?string $id = null): JsonResponse
    {
        try {
            $result = $this->itemService->deleteById($id ?? $request->validated()['id']);
            if (!$result) {
                return ApiResponse::error(ResponseCode::NOT_FOUND_DB, Response::HTTP_NOT_FOUND);
            }
            return ApiResponse::success('Deleted successfully');
        } catch (\Throwable $e) {
            return ApiResponse::error(ResponseCode::FAILED_DELETE_DB, Response::HTTP_INTERNAL_SERVER_ERROR, $e->getMessage());
        }
    }
}
```

### Web Controller (Inertia)
```php
// REQUIRED return type: \Inertia\Response for rendering, \Illuminate\Http\RedirectResponse for actions
public function index(PaginationRequest $request): \Inertia\Response
{
    $items = $this->itemService->getPaginate($request->validated());
    return Inertia::render('Items/Index', [
        'items' => ItemResource::collection($items)->resolve(),
        'filters' => $request->only(['search', 'sortBy', 'order']),
    ]);
}

public function store(ItemCreateRequest $request): RedirectResponse
{
    $this->itemService->save($request->validated());
    return back()->with('success', 'Item created successfully.');
}
```

---

## 3. Form Request

### Mandatory Rules
- **One class = one task**: `CreateRequest`, `UpdateRequest`, `DeleteRequest`, `PaginationRequest`
- Method `authorize()` **MUST NOT** always `return true` — check Policy or role
- Use `Rule::unique()->ignore()` for updates
- `DeleteRequest` supports bulk delete with `exists` validation

```php
// authorize() MUST check permissions, not just return true
public function authorize(): bool
{
    // Option 1: Check via Gate/Policy
    return $this->user()->can('create', Item::class);
    
    // Option 2: Check role (if using Spatie)
    return $this->user()->hasPermissionTo('items.create');
    
    // Option 3: Only for public endpoints/already guarded by middleware
    return true; // Document the reason with a comment
}
```

### PaginationRequest
```php
public function rules(): array
{
    return [
        'search'  => ['nullable', 'string', 'min:3', 'max:100', 'regex:/^[\pL\pN\s\-\_\.\,]+$/u'],
        'page'    => ['nullable', 'integer', 'min:1', 'max:1000'],
        'perPage' => ['nullable', 'integer', 'min:1', 'max:100'], // max 100, not 10000
        'sortBy'  => ['nullable', 'string', Rule::in(['created_at', 'updated_at', 'id', 'name', 'title'])],
        'order'   => ['nullable', 'string', Rule::in(['asc', 'desc'])],
    ];
}
```

> ⚠️ `perPage` max **100**, not 10000 — prevents memory exhaustion and DoS attacks.

### DeleteRequest (Bulk Support)
```php
public function rules(): array
{
    return [
        'id'   => ['required_without:ids', 'string', 'exists:items,id'],
        'ids'  => ['required_without:id', 'array', 'min:1', 'max:100'],
        'ids.*'=> ['string', 'exists:items,id'],
    ];
}
```

---

## 4. Service

### Mandatory Rules
- Use **Constructor Injection** for Repositories
- Use `DB::transaction(fn)` — cleaner and automatic rollback
- Throw specific exceptions catchable by the Controller
- Handle side-effects (file deletion, etc.) before DB operations

```php
namespace App\Services;

use App\Repositories\Contracts\ItemRepositoryInterface;
use Illuminate\Support\Facades\{DB, Storage};
use InvalidArgumentException;

class ItemService
{
    public function __construct(
        protected ItemRepositoryInterface $itemRepository  // Use Interface
    ) {}

    public function getPaginate(array $filters)
    {
        return $this->itemRepository->paginate($filters);
    }

    public function getById(string $id)
    {
        return $this->itemRepository->findById($id);
    }

    public function save(array $data)
    {
        return DB::transaction(function () use ($data) {
            return $this->itemRepository->create([
                'title'       => $data['title'],
                'description' => $data['description'] ?? null,
                'is_active'   => $data['is_active'],
            ]);
        });
    }

    public function update(array $data, string $id)
    {
        return DB::transaction(function () use ($data, $id) {
            $item = $this->itemRepository->findById($id);
            if (!$item) return null;

            return $this->itemRepository->update($id, [
                'title'       => $data['title'],
                'description' => $data['description'] ?? null,
                'is_active'   => $data['is_active'],
            ]);
        });
    }

    public function deleteById(array|string $id): bool
    {
        $ids = (array) $id;

        // Handle side-effects BEFORE DB transaction
        foreach ($ids as $itemId) {
            $item = $this->itemRepository->findById($itemId);
            if ($item?->image && Storage::exists($item->image)) {
                Storage::delete($item->image);
            }
        }

        return DB::transaction(function () use ($ids) {
            return $this->itemRepository->bulkDelete($ids);
        });
    }
}
```

---

## 5. Repository

### Must Use Interface

```php
// app/Repositories/Contracts/ItemRepositoryInterface.php
namespace App\Repositories\Contracts;

interface ItemRepositoryInterface
{
    public function paginate(array $filters, int $perPage = 15);
    public function findById(string $id);
    public function create(array $data);
    public function update(string $id, array $data): bool;
    public function delete(string $id): bool;
    public function bulkDelete(array $ids): int;
}
```

```php
// app/Repositories/ItemRepository.php
namespace App\Repositories;

use App\Models\Item;
use App\Repositories\Contracts\ItemRepositoryInterface;

class ItemRepository implements ItemRepositoryInterface
{
    public function __construct(protected Item $model) {}

    public function paginate(array $filters, int $perPage = 15)
    {
        return $this->model
            ->with(['author'])  // Eager loading — avoid N+1
            ->when($filters['search'] ?? null, fn($q, $s) =>
                $q->where('title', 'ILIKE', "%{$s}%")
            )
            ->orderBy($filters['sortBy'] ?? 'created_at', $filters['order'] ?? 'desc')
            ->paginate($filters['perPage'] ?? $perPage);
    }

    public function findById(string $id)
    {
        return $this->model->with(['author'])->find($id);
    }

    public function create(array $data): Item
    {
        return $this->model->create($data);
    }

    public function update(string $id, array $data): bool
    {
        return $this->model->where('id', $id)->update($data) > 0;
    }

    public function delete(string $id): bool
    {
        return $this->model->destroy($id) > 0;
    }

    public function bulkDelete(array $ids): int
    {
        return $this->model->whereIn('id', $ids)->delete();
    }
}
```

### Register in AppServiceProvider
```php
// app/Providers/AppServiceProvider.php
public function register(): void
{
    $this->app->bind(
        \App\Repositories\Contracts\ItemRepositoryInterface::class,
        \App\Repositories\ItemRepository::class,
    );
}
```

---

## 6. Eloquent Resource

```php
namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class ItemResource extends JsonResource
{
    /**
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return [
            'id'          => $this->id,
            'title'       => $this->title,
            'slug'        => $this->slug,
            'description' => $this->description,
            'is_active'   => (bool) $this->is_active,
            'created_at'  => $this->created_at?->format('Y-m-d H:i:s'),
            'updated_at'  => $this->updated_at?->format('Y-m-d H:i:s'),

            // Relationships only if loaded (avoid N+1)
            'author'      => new UserResource($this->whenLoaded('author')),

            // Conditional field based on role
            'secret_key'  => $this->when($request->user()?->can('viewSecret', $this->resource), fn() => $this->secret_key),
        ];
    }
}
```

---

## 7. ApiResponse & ResponseCode

### ResponseCode — Add missing codes
```php
// Additions from previous version:
public const VALIDATION_ERROR  = 'VE';
public const DUPLICATE_ENTRY   = 'DE';  // For unique constraint violation
public const FORBIDDEN         = 'FB';  // For authorization error
public const RATE_LIMITED      = 'RL';  // For rate limiting
public const UNPROCESSABLE     = 'UP';  // For 422
```

### ApiResponse — Correct pattern
- `ApiResponse::success()` for 2xx
- `ApiResponse::error()` for 4xx / 5xx
- Always include `response_id` for traceability
- Log errors with full context (url, method, user_id)

---

## 8. Action Class

Use Actions for operations with isolated side-effects that can be called from anywhere:

```php
namespace App\Actions;

use App\Models\Task;
use Illuminate\Support\Facades\DB;

class CreateTaskAction
{
    public static function run(array $data): Task
    {
        return DB::transaction(function () use ($data) {
            $task = Task::create([
                'title'      => $data['title'],
                'project_id' => $data['project_id'],
                'user_id'    => $data['user_id'] ?? auth()->id(),
                'status'     => 'pending',
                'priority'   => $data['priority'] ?? 'medium',
            ]);

            // Side effects here (notifications, activity log, etc.)
            // Example: SendTaskNotification::dispatch($task);

            return $task;
        });
    }
}
```

> Actions are called from the Service, not directly from the Controller.

---

## 9. Centralized Exception Handling

Create custom exceptions and register them in the Handler:

```php
// app/Exceptions/Handler.php — add in register()
public function register(): void
{
    $this->renderable(function (\Illuminate\Validation\ValidationException $e, $request) {
        if ($request->expectsJson()) {
            return ApiResponse::error(
                ResponseCode::VALIDATION_ERROR,
                Response::HTTP_UNPROCESSABLE_ENTITY,
                $e->errors()
            );
        }
    });

    $this->renderable(function (\Illuminate\Auth\Access\AuthorizationException $e, $request) {
        if ($request->expectsJson()) {
            return ApiResponse::error(ResponseCode::FORBIDDEN, Response::HTTP_FORBIDDEN);
        }
    });

    $this->renderable(function (\Illuminate\Database\Eloquent\ModelNotFoundException $e, $request) {
        if ($request->expectsJson()) {
            return ApiResponse::error(ResponseCode::NOT_FOUND_DB, Response::HTTP_NOT_FOUND);
        }
    });
}
```

---

## 10. Checklist Before Commit

- [ ] Controller does not contain direct queries or business logic
- [ ] `authorize()` in FormRequest **does not** always `return true` without reason
- [ ] `perPage` is limited to a maximum of 100
- [ ] Repository uses an Interface
- [ ] Service uses `DB::transaction(fn)` not manual begin/commit
- [ ] Eager loading (`with([...])`) is applied in the Repository
- [ ] All methods have return type hints
- [ ] Centralized Exception Handler is configured
- [ ] Service Unit tests and Controller Feature tests exist
- [ ] No `dd()`, `var_dump()`, or `dump()` left behind

---

## Further References

Read the following reference files as needed:
- `references/security.md` — Policy, Gate, Rate Limiting, Mass Assignment
- `references/testing.md` — Service Unit Test, API Feature Test, Mock Repository
- `references/performance.md` — Caching, Eager Loading, Query Optimization
- `references/examples.md` — Full code examples per layer
