# Full Code Examples — Laravel 12+

## Full Example: `Item` Module

### File Structure
```
app/
├── Actions/
│   └── CreateItemAction.php
├── Exceptions/
│   └── Handler.php              ← Add custom renderable
├── Http/
│   ├── Controllers/
│   │   └── API/
│   │       └── ItemController.php
│   ├── Requests/
│   │   ├── Item/
│   │   │   ├── CreateRequest.php
│   │   │   ├── UpdateRequest.php
│   │   │   ├── DeleteRequest.php
│   │   │   └── PaginationRequest.php
│   ├── Resources/
│   │   └── ItemResource.php
│   ├── Models/
│   │   └── Item.php
│   ├── Policies/
│   │   └── ItemPolicy.php
│   ├── Repositories/
│   │   ├── Contracts/
│   │   │   └── ItemRepositoryInterface.php
│   │   └── ItemRepository.php
│   └── Services/
│       └── ItemService.php
└── Providers/
    └── AppServiceProvider.php   ← Bind interface to implementation
```

---

## Model

```php
namespace App\Models;

use Illuminate\Database\Eloquent\{Factories\HasFactory, Model, SoftDeletes};
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Item extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = [
        'title',
        'slug',
        'description',
        'is_active',
        'user_id',
        'image',
    ];

    protected $hidden = ['deleted_at'];

    protected $casts = [
        'is_active'  => 'boolean',
        'created_at' => 'datetime',
        'updated_at' => 'datetime',
        'deleted_at' => 'datetime',
    ];

    public function author(): BelongsTo
    {
        return $this->belongsTo(User::class, 'user_id');
    }
}
```

---

## Migration

```php
// database/migrations/xxxx_create_items_table.php
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('items', function (Blueprint $table) {
            $table->uuid('id')->primary()->default(DB::raw('gen_random_uuid()'));
            $table->string('title');
            $table->string('slug')->unique()->nullable();
            $table->text('description')->nullable();
            $table->boolean('is_active')->default(true);
            $table->string('image')->nullable();
            $table->foreignUuid('user_id')->constrained('users')->cascadeOnDelete();
            $table->timestamps();
            $table->softDeletes();

            // Indexes
            $table->index(['user_id', 'is_active']);
            $table->index('created_at');
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('items');
    }
};
```

---

## CreateRequest (with Policy)

```php
namespace App\Http\Requests\Item;

use App\Models\Item;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class CreateRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', Item::class);
    }

    public function rules(): array
    {
        return [
            'title'       => ['required', 'string', 'max:255'],
            'slug'        => ['nullable', 'string', 'max:255', 'unique:items,slug'],
            'description' => ['nullable', 'string', 'max:5000'],
            'is_active'   => ['required', Rule::in([true, false, 1, 0])],
            'image'       => ['nullable', 'image', 'mimes:jpg,jpeg,png,webp', 'max:2048'],
        ];
    }
}
```

---

## UpdateRequest (with ID ignore)

```php
namespace App\Http\Requests\Item;

use App\Models\Item;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class UpdateRequest extends FormRequest
{
    public function authorize(): bool
    {
        $item = Item::findOrFail($this->route('id'));
        return $this->user()->can('update', $item);
    }

    public function rules(): array
    {
        return [
            'title'       => ['required', 'string', 'max:255'],
            'slug'        => [
                'nullable', 'string', 'max:255',
                Rule::unique('items', 'slug')->ignore($this->route('id')),
            ],
            'description' => ['nullable', 'string', 'max:5000'],
            'is_active'   => ['required', Rule::in([true, false, 1, 0])],
            'image'       => ['nullable', 'image', 'mimes:jpg,jpeg,png,webp', 'max:2048'],
        ];
    }
}
```

---

## AppServiceProvider (binding interface)

```php
namespace App\Providers;

use App\Repositories\Contracts\ItemRepositoryInterface;
use App\Repositories\ItemRepository;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->bind(ItemRepositoryInterface::class, ItemRepository::class);
    }

    public function boot(): void
    {
        // Prevent lazy loading in local environment
        if ($this->app->isLocal()) {
            \Illuminate\Database\Eloquent\Model::preventLazyLoading();
        }
    }
}
```

---

## Exception Handler

```php
// app/Exceptions/Handler.php
namespace App\Exceptions;

use App\Helpers\Response\{ApiResponse, ResponseCode};
use Illuminate\Foundation\Exceptions\Handler as ExceptionHandler;
use Symfony\Component\HttpFoundation\Response;

class Handler extends ExceptionHandler
{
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

        $this->renderable(function (\Illuminate\Auth\AuthenticationException $e, $request) {
            if ($request->expectsJson()) {
                return ApiResponse::error(ResponseCode::UNAUTHORIZED_USER, Response::HTTP_UNAUTHORIZED);
            }
        });
    }
}
```

---

## Routes

```php
// routes/api.php
use App\Http\Controllers\API\ItemController;
use Illuminate\Support\Facades\Route;

Route::middleware(['auth:sanctum', 'throttle:api'])->group(function () {
    Route::apiResource('items', ItemController::class);
    
    // Bulk delete (if separate endpoint needed)
    Route::delete('items', [ItemController::class, 'destroyBulk'])->name('items.destroy-bulk');
});
```

---

## ResponseCode (full version)

```php
namespace App\Helpers\Response;

class ResponseCode
{
    // Success
    public const SUCCESS = '00';

    // Format & Validation
    public const FORMAT_ERROR      = 'FE';
    public const VALIDATION_ERROR  = 'VE';
    public const UNPROCESSABLE     = 'UP';

    // Database
    public const TIMEOUT_DB        = 'DT';
    public const NOT_FOUND_DB      = 'DN';
    public const FAILED_INSERT_DB  = 'DI';
    public const FAILED_UPDATE_DB  = 'DU';
    public const FAILED_DELETE_DB  = 'DF';
    public const DUPLICATE_ENTRY   = 'DE';

    // User & Auth
    public const UNAUTHORIZED_USER = 'UU';
    public const INVALID_CREDENTIALS = 'IC';
    public const FORBIDDEN         = 'FB';

    // Server & Rate Limiting
    public const SERVER_ERROR      = 'ISE';
    public const RATE_LIMITED      = 'RL';

    private const MESSAGES = [
        self::SUCCESS              => 'Success',
        self::FORMAT_ERROR         => 'Format Error',
        self::VALIDATION_ERROR     => 'Validation Error',
        self::UNPROCESSABLE        => 'Unprocessable Entity',
        self::TIMEOUT_DB           => 'Timeout Database',
        self::NOT_FOUND_DB         => 'Data Not Found',
        self::FAILED_INSERT_DB     => 'Failed Insert Database',
        self::FAILED_UPDATE_DB     => 'Failed Update Database',
        self::FAILED_DELETE_DB     => 'Failed Delete Database',
        self::DUPLICATE_ENTRY      => 'Duplicate Entry',
        self::UNAUTHORIZED_USER    => 'User Unauthorized',
        self::INVALID_CREDENTIALS  => 'Invalid Credentials',
        self::FORBIDDEN            => 'Access Forbidden',
        self::SERVER_ERROR         => 'Internal Server Error',
        self::RATE_LIMITED         => 'Too Many Requests',
    ];

    public static function getMessage(string $code): string
    {
        return self::MESSAGES[$code] ?? 'Unknown Status';
    }
}
```
