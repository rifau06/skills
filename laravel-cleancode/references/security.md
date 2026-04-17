# Security Standards — Laravel 12+

## 1. Authorization: Policy & Gate

### Policy Required for Every Important Model
```bash
php artisan make:policy ItemPolicy --model=Item
```

```php
// app/Policies/ItemPolicy.php
namespace App\Policies;

use App\Models\{Item, User};

class ItemPolicy
{
    public function viewAny(User $user): bool
    {
        return $user->hasPermissionTo('items.view');
    }

    public function view(User $user, Item $item): bool
    {
        return $user->hasPermissionTo('items.view') || $user->id === $item->user_id;
    }

    public function create(User $user): bool
    {
        return $user->hasPermissionTo('items.create');
    }

    public function update(User $user, Item $item): bool
    {
        // Only owner or admin can update
        return $user->id === $item->user_id || $user->hasRole('admin');
    }

    public function delete(User $user, Item $item): bool
    {
        return $user->id === $item->user_id || $user->hasRole('admin');
    }

    public function forceDelete(User $user, Item $item): bool
    {
        return $user->hasRole('admin');
    }
}
```

### Register Policies
```php
// app/Providers/AuthServiceProvider.php (or AppServiceProvider in Laravel 12)
protected $policies = [
    Item::class => ItemPolicy::class,
];
```

### Use in FormRequest
```php
public function authorize(): bool
{
    return $this->user()->can('create', Item::class);
}

// For update/delete (model instance exists):
public function authorize(): bool
{
    $item = Item::findOrFail($this->route('id'));
    return $this->user()->can('update', $item);
}
```

### Use in Controller (alternative)
```php
public function update(ItemUpdateRequest $request, string $id): JsonResponse
{
    $item = $this->itemService->getById($id);
    $this->authorize('update', $item); // Throws AuthorizationException if failed
    // ...
}
```

---

## 2. Mass Assignment Protection

### Models MUST use $fillable, not $guarded = []
```php
// ❌ DON'T — too broad
protected $guarded = [];

// ✅ DO — explicit
protected $fillable = [
    'title',
    'description',
    'is_active',
    'user_id',
];

// Sensitive fields must be in $hidden
protected $hidden = [
    'password',
    'remember_token',
    'api_key',
    'secret',
];
```

---

## 3. Rate Limiting

```php
// app/Providers/RouteServiceProvider.php or bootstrap/app.php
RateLimiter::for('api', function (Request $request) {
    return Limit::perMinute(60)->by($request->user()?->id ?: $request->ip());
});

RateLimiter::for('auth', function (Request $request) {
    return Limit::perMinute(5)->by($request->ip()); // Stricter for login
});
```

```php
// routes/api.php
Route::middleware(['auth:sanctum', 'throttle:api'])->group(function () {
    Route::apiResource('items', ItemController::class);
});
```

---

## 4. Input Sanitization

### Avoid Raw SQL — Always use Query Builder / Eloquent
```php
// ❌ DON'T
DB::select("SELECT * FROM items WHERE title = '{$title}'");

// ✅ DO
DB::select('SELECT * FROM items WHERE title = ?', [$title]);

// ✅ BETTER — use Eloquent
Item::where('title', $title)->get();
```

### Strict Data Type Validation in Requests
```php
'id'        => ['required', 'uuid'],          // Not just 'string'
'email'     => ['required', 'email:rfc,dns'],  // Validate DNS as well
'url'       => ['required', 'url:http,https'], // Protocol whitelist
'file'      => ['required', 'file', 'mimes:jpg,png,pdf', 'max:2048'],
'amount'    => ['required', 'numeric', 'min:0', 'max:999999999'],
```

---

## 5. API Authentication

### Use Laravel Sanctum (default) or Passport
```php
// routes/api.php
Route::post('/login', [AuthController::class, 'login']);  // Public

Route::middleware('auth:sanctum')->group(function () {
    Route::post('/logout', [AuthController::class, 'logout']);
    Route::apiResource('items', ItemController::class);
});
```

### Don't Expose Tokens in Response Logs
```php
// ApiResponse::error() — ensure this exists:
'input' => request()->except(['password', 'api_key', 'token', 'secret', '_token']),
```

---

## 6. CORS Configuration

```php
// config/cors.php — Do not use '*' in production
'allowed_origins' => env('APP_ENV') === 'production'
    ? ['https://yourdomain.com']
    : ['*'],

'allowed_methods' => ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
'allowed_headers' => ['Content-Type', 'Authorization', 'X-Requested-With'],
```

---

## 7. Sensitive Data

- Don't log passwords, tokens, or API keys
- Use `$hidden` in Models for sensitive fields
- Use `$casts` for encrypting sensitive fields:
```php
protected $casts = [
    'api_key' => 'encrypted',
    'secret'  => 'encrypted',
];
```
