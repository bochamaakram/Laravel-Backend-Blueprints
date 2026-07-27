# 🧪 Testing Strategy

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-27

---

## 1. Testing Stack

| Tool | Purpose |
|------|---------|
| **Pest** (or PHPUnit) | Test runner, suite execution & assertions |
| Laravel Testing Client | HTTP integration tests mapping redirects & sessions |
| Inertia Assertion Helpers | Verify rendered page component names and component props |
| Model Factories | Test database seeding and mock data generation |
| Database Transactions | `RefreshDatabase` trait for database isolation |

---

## 2. Test Types & Coverage

| Type | Location | Target | Min Coverage |
|------|----------|--------|-------------|
| **Unit** | `tests/Unit/` | Independent services, helpers, utilities | 80% |
| **Feature** | `tests/Feature/` | Web routes, Controllers rendering Inertia views, validation redirects, policies | 70% |

---

## 3. Test File Structure

```
tests/
├── Feature/
│   └── UserControllerTest.php    # HTTP route tests for user views/actions
├── Unit/
│   └── UserServiceTest.php       # Domain service testing for UserService
└── TestCase.php                  # Base test configuration class
```

---

## 4. Laravel Factory Pattern

Model Factories reside in `database/factories/` and populate database instances during tests using the Faker library:

```php
// database/factories/UserFactory.php
namespace Database\Factories;

use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Facades\Hash;
use App\Models\User;
use App\Models\Role;

class UserFactory extends Factory
{
    protected $model = User::class;

    public function definition(): array
    {
        return [
            'first_name' => $this->faker->firstName(),
            'last_name' => $this->faker->lastName(),
            'email' => $this->faker->unique()->safeEmail(),
            'password' => Hash::make('Password@123'),
            'role_id' => fn() => Role::where('name', 'Viewer')->first()->id,
            'is_active' => true,
        ];
    }
}
```

---

## 5. Test Database Configuration

- Tests must run on an isolated database configuration (e.g., an in-memory SQLite database, or a separate MySQL database like `backoffice_test`).
- Configured in the `phpunit.xml` configuration file:
  ```xml
  <env name="DB_CONNECTION" value="sqlite"/>
  <env name="DB_DATABASE" value=":memory:"/>
  ```
- Use the `Illuminate\Foundation\Testing\RefreshDatabase` trait. This trait automatically migrates the database structure before tests begin, and wraps every individual test execution in a database transaction, rolling changes back on test completion.

---

## 6. Testing Commands

Execute commands in terminal/SSH:

```bash
# Run the entire test suite
php artisan test

# Run tests with HTML coverage report
php artisan test --coverage-html=coverage/

# Run a specific test class
php artisan test --filter=UserControllerTest

# Run tests in watch/parallel mode
php artisan test --parallel
```

---

## 7. Pest Test Example (Inertia Assertions)

Writing feature tests utilizing Pest's expressive API integrated with Inertia's assertions package:

```php
// tests/Feature/UserControllerTest.php
use App\Models\User;
use App\Models\Role;
use Inertia\Testing\AssertableInertia as Assert;
use function Pest\Laravel\actingAs;
use function Pest\Laravel\get;
use function Pest\Laravel\post;

uses(Tests\TestCase::class, Illuminate\Foundation\Testing\RefreshDatabase::class);

beforeEach(function () {
    // Seed initial roles/permissions required
    $this->artisan('db:seed');
    
    // Create an Admin user
    $this->adminRole = Role::where('name', 'Admin')->first();
    $this->adminUser = User::factory()->create([
        'role_id' => $this->adminRole->id
    ]);
});

test('admin can retrieve users list view', function () {
    actingAs($this->adminUser);

    get('/users')
        ->assertStatus(200)
        ->assertInertia(fn (Assert $page) => $page
            ->component('User/Index')
            ->has('users.data')
            ->has('filters')
        );
});

test('submitting invalid form redirects back with errors', function () {
    actingAs($this->adminUser);

    post('/users', [
        'email' => 'invalid-email',
    ])
        ->assertStatus(302)
        ->assertSessionHasErrors(['email', 'first_name']);
});

test('unauthenticated request is redirected to login', function () {
    get('/users')
        ->assertStatus(302)
        ->assertRedirect('/login');
});
```

---

## 8. Rules

1. **Never** execute tests against a development database configuration.
2. Maintain clean state: every test must be isolated from database mutations in other tests.
3. Mock third-party service calls (e.g., Mail, Notification, Storage) using Laravel's built-in Facade mocks (e.g., `Mail::fake()`).
4. Utilize Model Factories to instantiate rows in the database. Never hardcode IDs or raw column values inline.
5. **Assert Inertia Layouts**: Feature tests for route listing/rendering views must assert the exact Page Component Name and verify required key props exist.
