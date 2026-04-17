# Performance & Caching — Laravel 12+

## 1. Eager Loading — Avoid N+1 Queries

### N+1 Detection (set in AppServiceProvider during development)
```php
// app/Providers/AppServiceProvider.php
public function boot(): void
{
    if (app()->isLocal()) {
        \Illuminate\Database\Eloquent\Model::preventLazyLoading(true);
        // Will throw an exception if lazy loading occurs — forces developer to fix
    }
}
```

### Eager Loading in the Repository
```php
public function paginate(array $filters, int $perPage = 15)
{
    return $this->model
        ->with(['author', 'category'])         // Always required relations
        ->withCount(['comments'])              // Relation count
        ->when($filters['search'] ?? null, fn($q, $s) =>
            $q->where('title', 'ILIKE', "%{$s}%")
        )
        ->paginate($filters['perPage'] ?? $perPage);
}
```

### Conditional Eager Loading in the Resource
```php
// Load relations only if present in the request
public function findById(string $id, array $with = [])
{
    return $this->model->with($with)->find($id);
}

// Call:
$this->itemRepository->findById($id, ['author', 'tags']);
```

---

## 2. Caching

### Cache Repository Pattern
```php
namespace App\Repositories;

use Illuminate\Support\Facades\Cache;

class ItemRepository implements ItemRepositoryInterface
{
    private const CACHE_TTL = 3600; // 1 hour
    private const CACHE_PREFIX = 'items';

    public function findById(string $id)
    {
        return Cache::remember(
            "{$this::CACHE_PREFIX}:{$id}",
            self::CACHE_TTL,
            fn() => $this->model->with(['author'])->find($id)
        );
    }

    public function create(array $data): Item
    {
        $item = $this->model->create($data);
        Cache::tags([self::CACHE_PREFIX])->flush(); // Invalidate list cache
        return $item;
    }

    public function update(string $id, array $data): bool
    {
        $result = $this->model->where('id', $id)->update($data);
        Cache::forget("{$this::CACHE_PREFIX}:{$id}"); // Invalidate item cache
        Cache::tags([self::CACHE_PREFIX])->flush();
        return $result > 0;
    }

    public function delete(string $id): bool
    {
        Cache::forget("{$this::CACHE_PREFIX}:{$id}");
        return $this->model->destroy($id) > 0;
    }
}
```

> Use `Cache::tags()` only if the driver supports tagging (Redis, Memcached). Not available in `file` and `database` drivers.

### Cache Config for Production
```env
CACHE_DRIVER=redis
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
```

---

## 3. Query Optimization

### Select Only Required Fields
```php
// ❌ DON'T — retrieves all columns (including unnecessary ones)
$items = Item::all();

// ✅ DO — select only required columns
$items = Item::select(['id', 'title', 'is_active', 'created_at'])->paginate(15);
```

### Use `chunk` or `cursor` for Large Data
```php
// ❌ Can cause OOM for large data
$items = Item::where('is_active', true)->get();

// ✅ Process per batch
Item::where('is_active', true)->chunk(500, function ($items) {
    foreach ($items as $item) {
        // process
    }
});

// ✅ Or use cursor (more memory efficient)
foreach (Item::where('is_active', true)->cursor() as $item) {
    // process one by one
}
```

### Database Indexing
Ensure frequently queried columns have indexes:
```php
// migration
$table->index(['user_id', 'is_active']);      // Composite index
$table->index('created_at');                   // For sorting
$table->fullText(['title', 'description']);    // For full-text search (MySQL 5.7+)
```

---

## 4. Queues for Intensive Operations

Do not run intensive operations (emails, notifications, exports) synchronously:

```php
// app/Actions/CreateItemAction.php
use App\Jobs\SendItemCreatedNotification;

public static function run(array $data): Item
{
    return DB::transaction(function () use ($data) {
        $item = Item::create($data);

        // ✅ Dispatch to queue, don't run immediately
        SendItemCreatedNotification::dispatch($item)->afterCommit();

        return $item;
    });
}
```

---

## 5. Response Optimization

### Use API Resources with Selectable Fields
```php
// Request: GET /api/items?fields=id,title,is_active
public function toArray(Request $request): array
{
    $fields = $request->fields ? explode(',', $request->fields) : null;

    $data = [
        'id'         => $this->id,
        'title'      => $this->title,
        'is_active'  => (bool) $this->is_active,
        'created_at' => $this->created_at?->format('Y-m-d H:i:s'),
    ];

    return $fields ? array_intersect_key($data, array_flip($fields)) : $data;
}
```

### Response Compression
```php
// Enable Gzip compression in kernel or nginx
// In AppServiceProvider:
if (!app()->isLocal()) {
    \Illuminate\Support\Facades\URL::forceScheme('https');
}
```

---

## 6. Profiling & Monitoring

### Install Telescope for Development
```bash
composer require laravel/telescope --dev
php artisan telescope:install
```

### Query Log during Development
```php
// Active in AppServiceProvider if APP_DEBUG=true
if (config('app.debug')) {
    DB::listen(function ($query) {
        if ($query->time > 100) { // Query > 100ms
            Log::warning('Slow query detected', [
                'sql'      => $query->sql,
                'bindings' => $query->bindings,
                'time'     => $query->time . 'ms',
            ]);
        }
    });
}
```
