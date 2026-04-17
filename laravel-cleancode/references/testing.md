# Testing Standards — Laravel 12+

## Testing Structure

```
tests/
├── Unit/
│   └── Services/
│       └── ItemServiceTest.php     ← Business logic test (mock Repository)
├── Feature/
│   └── API/
│       └── ItemControllerTest.php  ← End-to-end HTTP endpoint test
└── Pest.php / TestCase.php
```

---

## 1. Unit Test — Service

Use **mocks** for Repositories so tests don't touch the DB:

```php
// tests/Unit/Services/ItemServiceTest.php
namespace Tests\Unit\Services;

use App\Repositories\Contracts\ItemRepositoryInterface;
use App\Services\ItemService;
use Mockery;
use Tests\TestCase;

class ItemServiceTest extends TestCase
{
    private ItemService $service;
    private $repositoryMock;

    protected function setUp(): void
    {
        parent::setUp();
        $this->repositoryMock = Mockery::mock(ItemRepositoryInterface::class);
        $this->service = new ItemService($this->repositoryMock);
    }

    public function test_save_creates_item_successfully(): void
    {
        $data = ['title' => 'Test', 'description' => null, 'is_active' => true];

        $this->repositoryMock
            ->shouldReceive('create')
            ->once()
            ->with($data)
            ->andReturn((object) array_merge(['id' => '123'], $data));

        $result = $this->service->save($data);

        $this->assertEquals('Test', $result->title);
    }

    public function test_get_by_id_returns_null_when_not_found(): void
    {
        $this->repositoryMock
            ->shouldReceive('findById')
            ->once()
            ->with('nonexistent')
            ->andReturn(null);

        $result = $this->service->getById('nonexistent');

        $this->assertNull($result);
    }

    public function test_delete_removes_file_before_db_deletion(): void
    {
        $item = (object) ['id' => '1', 'image' => 'images/test.jpg'];

        $this->repositoryMock->shouldReceive('findById')->with('1')->andReturn($item);
        $this->repositoryMock->shouldReceive('bulkDelete')->with(['1'])->andReturn(1);

        \Illuminate\Support\Facades\Storage::fake('public');
        \Illuminate\Support\Facades\Storage::put('images/test.jpg', 'fake content');

        $result = $this->service->deleteById('1');

        $this->assertTrue($result > 0);
        \Illuminate\Support\Facades\Storage::assertMissing('images/test.jpg');
    }

    protected function tearDown(): void
    {
        Mockery::close();
        parent::tearDown();
    }
}
```

---

## 2. Feature Test — API Controller

Test HTTP endpoints using the database (SQLite in-memory recommended):

```php
// tests/Feature/API/ItemControllerTest.php
namespace Tests\Feature\API;

use App\Models\{Item, User};
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Sanctum\Sanctum;
use Tests\TestCase;

class ItemControllerTest extends TestCase
{
    use RefreshDatabase;

    private User $user;

    protected function setUp(): void
    {
        parent::setUp();
        $this->user = User::factory()->create();
        Sanctum::actingAs($this->user);
    }

    public function test_index_returns_paginated_items(): void
    {
        Item::factory(3)->create(['user_id' => $this->user->id]);

        $response = $this->getJson('/api/items');

        $response->assertOk()
            ->assertJsonStructure([
                'response_code',
                'response_desc',
                'response_data' => [
                    'result',
                    'meta' => ['current_page', 'total', 'last_page', 'per_page'],
                ],
            ]);
    }

    public function test_store_creates_item(): void
    {
        $payload = [
            'title'     => 'New Item',
            'is_active' => true,
        ];

        $response = $this->postJson('/api/items', $payload);

        $response->assertOk()
            ->assertJsonPath('response_code', '00');

        $this->assertDatabaseHas('items', ['title' => 'New Item']);
    }

    public function test_store_fails_validation_without_title(): void
    {
        $response = $this->postJson('/api/items', ['is_active' => true]);

        $response->assertStatus(422)
            ->assertJsonPath('response_code', 'VE');
    }

    public function test_show_returns_404_for_nonexistent_item(): void
    {
        $response = $this->getJson('/api/items/nonexistent-id');

        $response->assertNotFound()
            ->assertJsonPath('response_code', 'DN');
    }

    public function test_update_item_successfully(): void
    {
        $item = Item::factory()->create(['user_id' => $this->user->id]);

        $response = $this->putJson("/api/items/{$item->id}", [
            'title'     => 'Updated Title',
            'is_active' => false,
        ]);

        $response->assertOk();
        $this->assertDatabaseHas('items', ['id' => $item->id, 'title' => 'Updated Title']);
    }

    public function test_destroy_deletes_item(): void
    {
        $item = Item::factory()->create(['user_id' => $this->user->id]);

        $response = $this->deleteJson("/api/items/{$item->id}");

        $response->assertOk();
        $this->assertDatabaseMissing('items', ['id' => $item->id]);
    }

    public function test_unauthenticated_request_returns_401(): void
    {
        // Reset auth
        $this->app['auth']->forgetGuards();

        $response = $this->getJson('/api/items');
        $response->assertUnauthorized();
    }
}
```

---

## 3. Factory

A Factory is required for every Model being tested:

```php
// database/factories/ItemFactory.php
namespace Database\Factories;

use Illuminate\Database\Eloquent\Factories\Factory;

class ItemFactory extends Factory
{
    public function definition(): array
    {
        return [
            'title'       => fake()->sentence(3),
            'slug'        => fake()->slug(),
            'description' => fake()->paragraph(),
            'is_active'   => fake()->boolean(80), // 80% active
            'user_id'     => \App\Models\User::factory(),
        ];
    }

    public function inactive(): static
    {
        return $this->state(['is_active' => false]);
    }
}
```

---

## 4. PHPUnit / Pest Configuration

```xml
<!-- phpunit.xml — use SQLite in-memory for speed -->
<php>
    <env name="APP_ENV" value="testing"/>
    <env name="DB_CONNECTION" value="sqlite"/>
    <env name="DB_DATABASE" value=":memory:"/>
    <env name="CACHE_DRIVER" value="array"/>
    <env name="QUEUE_CONNECTION" value="sync"/>
    <env name="MAIL_MAILER" value="array"/>
</php>
```

---

## 5. Testing Checklist

- [ ] Every Service has a Unit Test
- [ ] Every API endpoint has a Feature Test (happy path + error cases)
- [ ] Factory available for all Models
- [ ] Tests use `RefreshDatabase` for data isolation
- [ ] Auth test: unauthenticated request → 401
- [ ] Authorization test: unauthorized action → 403
