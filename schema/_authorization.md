# 🛡️ Authorization (RBAC)

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Model

**Role-Based Access Control (RBAC)** powered by standard Laravel Gates/Policies and the `spatie/laravel-permission` package.

- Laravel handles request authentication.
- Spatie database models handle **authorization** (roles & permissions).
- A **User** has exactly one **Role** (stored via Spatie's polymorphic tables).
- A **Role** is assigned many **Permissions**.
- Permissions follow the `resource:action` pattern (e.g., `user:create`).
- A `SuperAdmin` role is defined, which bypasses all permission checks dynamically.

---

## 2. Database Models (Spatie-Compatible)

The package automatically handles mapping tables:

- `roles`: `id`, `name`, `guard_name` ('api')
- `permissions`: `id`, `name`, `resource`, `action`, `guard_name` ('api')
- `role_has_permissions`: Pivot mapping roles to permissions.
- `model_has_roles`: Polylink connecting User to Role.

---

## 3. Permission Matrix

| Permission | SuperAdmin | Admin | Manager | Editor | Viewer |
|------------|:---:|:---:|:---:|:---:|:---:|
| `user:create` | ✅ | ✅ | ❌ | ❌ | ❌ |
| `user:read` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `user:update` | ✅ | ✅ | ❌ | ❌ | ❌ |
| `user:delete` | ✅ | ❌ | ❌ | ❌ | ❌ |
| `role:create` | ✅ | ❌ | ❌ | ❌ | ❌ |
| `role:read` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `role:update` | ✅ | ❌ | ❌ | ❌ | ❌ |
| `role:delete` | ✅ | ❌ | ❌ | ❌ | ❌ |
| `content:create` | ✅ | ✅ | ✅ | ✅ | ❌ |
| `content:read` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `content:update` | ✅ | ✅ | ✅ | ✅ | ❌ |
| `content:delete` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `audit:read` | ✅ | ✅ | ❌ | ❌ | ❌ |
| `settings:read` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `settings:update` | ✅ | ✅ | ❌ | ❌ | ❌ |

---

## 4. Permission Guards & Middleware

### 4.1 SuperAdmin Bypass (Gate Before)
Configure the `SuperAdmin` to bypass permission checks. This is registered in the application boot cycle:

```php
// app/Providers/AppServiceProvider.php
namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Illuminate\Support\Facades\Gate;

class AppServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        // Implicitly grant "SuperAdmin" role all permissions
        Gate::before(function ($user, $ability) {
            return $user->hasRole('SuperAdmin') ? true : null;
        });
    }
}
```

### 4.2 Route Protection
API routes are secured using Sanctum's authentication guard, and checked for permissions using Laravel's standard `can:` middleware or Spatie's permission middleware:

```php
// routes/api.php
use App\Http\Controllers\UserController;
use Illuminate\Support\Facades\Route;

Route::middleware(['auth:sanctum'])->group(function () {
    // Standard user operations
    Route::post('/users', [UserController::class, 'store'])
        ->middleware('can:user:create');
        
    Route::get('/users', [UserController::class, 'index'])
        ->middleware('can:user:read');
        
    Route::patch('/users/{user}', [UserController::class, 'update'])
        ->middleware('can:user:update');
        
    Route::delete('/users/{user}', [UserController::class, 'destroy'])
        ->middleware('can:user:delete');
});
```

### 4.3 Controller Policy Enforcement
If finer domain logic checks are required, use Laravel Policies (`php artisan make:policy UserPolicy`):

```php
// app/Policies/UserPolicy.php
namespace App\Policies;

use App\Models\User;

class UserPolicy
{
    public function view(User $user, User $model): bool
    {
        return $user->can('user:read');
    }

    public function delete(User $user, User $model): bool
    {
        // Viewer cannot delete, only SuperAdmin (handled by Gate::before)
        return $user->can('user:delete');
    }
}
```

---

## 5. Role Hierarchy

`SuperAdmin` > `Admin` > `Manager` > `Editor` > `Viewer`

- Higher roles **inherit** all permissions of lower roles (set up during database seeding).
- `SuperAdmin` bypasses all permission validations dynamically.

---

## 6. Rules

1. **Never** hardcode role name checks (e.g., `if ($user->hasRole('Admin'))`) inside business logic. Always validate permissions (e.g., `if ($user->can('user:update'))`).
2. Authentication middleware (`auth:sanctum`) **must** always run before authorization checks.
3. Every new database model or resource module **must** register its core permission hooks in this matrix and write appropriate seeding configurations.
4. Role assignments are restricted to users possessing both `user:update` and `role:read` permissions.
