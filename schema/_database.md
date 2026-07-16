# 🗄️ Database & Eloquent

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Database

| Item | Value |
|------|-------|
| Engine | MySQL 8.0+ / MariaDB |
| Hosting | **o2switch MySQL Database** |
| ORM | Eloquent (Laravel Native) |
| Configuration | `config/database.php` |
| Migrations | `database/migrations/` |
| Seeders | `database/seeders/` |
| Factories | `database/factories/` |

---

## 2. Database Connection

Laravel manages database connections automatically via the PDO extension based on the configurations in `config/database.php`.

In Laravel, the query log can be logged in development environments using database event listeners:

```php
// app/Providers/AppServiceProvider.php
namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;

class AppServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        if (config('app.env') === 'local') {
            DB::listen(function ($query) {
                Log::debug('SQL query executed', [
                    'sql' => $query->sql,
                    'bindings' => $query->bindings,
                    'time' => "{$query->time}ms"
                ]);
            });
        }
    }
}
```

---

## 3. Base Database Migrations

Database tables are defined using standard Laravel migration files:

### 3.1 Users Migration
```php
// database/migrations/2026_07_16_000001_create_users_table.php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->uuid('id')->primary();
            $table->string('email')->unique();
            $table->string('password'); // Password stored hashed
            $table->string('first_name');
            $table->string('last_name');
            $table->boolean('is_active')->default(true);
            $table->timestamp('last_login_at')->nullable();
            $table->foreignId('role_id')->nullable(); // Set null if role deleted
            $table->timestamps();
            
            $table->index('email');
            $table->index('role_id');
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('users');
    }
};
```

### 3.2 Roles & Permissions Migrations (Spatie-compatible structure)
```php
// database/migrations/2026_07_16_000002_create_roles_and_permissions_tables.php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up(): void
    {
        Schema::create('roles', function (Blueprint $table) {
            $table->id();
            $table->string('name')->unique(); // e.g., 'SuperAdmin', 'Admin'
            $table->string('description')->nullable();
            $table->timestamps();
        });

        Schema::create('permissions', function (Blueprint $table) {
            $table->id();
            $table->string('name'); // e.g., 'user:create'
            $table->string('resource'); // e.g., 'user'
            $table->string('action'); // e.g., 'create'
            $table->timestamps();

            $table->unique(['resource', 'action']);
        });

        // Pivot table for Role-Permission (Many-to-Many)
        Schema::create('permission_role', function (Blueprint $table) {
            $table->foreignId('permission_id')->constrained()->onDelete('cascade');
            $table->foreignId('role_id')->constrained()->onDelete('cascade');
            $table->primary(['permission_id', 'role_id']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('permission_role');
        Schema::dropIfExists('permissions');
        Schema::dropIfExists('roles');
    }
};
```

### 3.3 Audit Logs Migration
```php
// database/migrations/2026_07_16_000003_create_audit_logs_table.php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up(): void
    {
        Schema::create('audit_logs', function (Blueprint $table) {
            $table->uuid('id')->primary();
            $table->string('action'); // 'create', 'update', 'delete'
            $table->string('resource'); // e.g., 'user', 'product'
            $table->uuid('resource_id')->nullable();
            $table->uuid('actor_id')->nullable();
            $table->json('old_data')->nullable(); // Snapshot before change
            $table->json('new_data')->nullable(); // Snapshot after change
            $table->string('ip')->nullable();
            $table->string('user_agent')->nullable();
            $table->timestamps();

            $table->index(['resource', 'resource_id']);
            $table->index('actor_id');
            $table->index('created_at');
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('audit_logs');
    }
};
```

---

## 4. Model Conventions

- **Primary Key**: Use `HasUuids` trait for models requiring UUID primary keys (e.g., `User`, `AuditLog`). For system configurations/roles, standard auto-incrementing integers (`BigInteger`) can be used.
- **Timestamps**: Always include `created_at` and `updated_at` columns (handled automatically by Eloquent).
- **Soft Deletes**: Use Laravel's native `Illuminate\Database\Eloquent\SoftDeletes` trait for user-facing models — never hard delete entities.
- **User Activation**: Use `is_active` boolean column to temporarily block/allow active users.
- **Relationships**: Define using Eloquent methods (`belongsTo`, `hasMany`, `belongsToMany`, etc.) and ensure foreign keys are constrained.

---

## 5. Migration & DB Commands

Run these command line operations via terminal/SSH:

```bash
# Create a new migration file
php artisan make:migration create_products_table

# Run pending migrations
php artisan migrate

# Run migrations in production (disables prompts)
php artisan migrate --force

# Seed database with initial data
php artisan db:seed

# Rollback last migration batch
php artisan migrate:rollback

# Wipe database, run migrations, and seed (dev only)
php artisan migrate:fresh --seed
```

---

## 6. Seed Script

Seed files reside in `database/seeders/` and populate core permissions:

```php
// database/seeders/DatabaseSeeder.php
namespace Database\Seeders;

use Illuminate\Database\Seeder;
use App\Models\Permission;
use App\Models\Role;

class DatabaseSeeder extends Seeder
{
    private const PERMISSIONS = [
        'user' => ['create', 'read', 'update', 'delete'],
        'role' => ['create', 'read', 'update', 'delete'],
        'content' => ['create', 'read', 'update', 'delete'],
        'audit' => ['read'],
        'settings' => ['read', 'update'],
    ];

    public function run(): void
    {
        // 1. Create permissions
        foreach (self::PERMISSIONS as $resource => $actions) {
            foreach ($actions as $action) {
                Permission::firstOrCreate(
                    ['resource' => $resource, 'action' => $action],
                    ['name' => "{$resource}:{$action}"]
                );
            }
        }

        // 2. Create roles and sync permissions
        $viewer = Role::firstOrCreate(['name' => 'Viewer', 'description' => 'Read-only viewer']);
        $viewer->permissions()->sync(
            Permission::whereIn('name', ['content:read', 'settings:read'])->pluck('id')
        );

        $admin = Role::firstOrCreate(['name' => 'Admin', 'description' => 'System administrator']);
        $admin->permissions()->sync(
            Permission::whereNotIn('name', ['role:delete', 'user:delete'])->pluck('id')
        );

        $superAdmin = Role::firstOrCreate(['name' => 'SuperAdmin', 'description' => 'Full access operator']);
        $superAdmin->permissions()->sync(Permission::pluck('id'));
    }
}
```

---

## 7. Rules

1. **Always** deploy the database on the **o2switch MySQL server**. Standard relational configurations must be defined in `config/database.php`.
2. **Never** write raw SQL queries in controller or service logic. Use Eloquent query builder constraints.
3. **Never** mutate database state directly on production MySQL databases — always generate and apply migrations.
4. **Always** define indexes for search keys, foreign keys, and ordering columns inside migrations.
5. All sensitive models (like `User`) must have soft deleting and `is_active` constraints.
6. Passwords **must** be stored securely using PHP's native bcrypt/argon2 algorithms (handled automatically via Eloquent's hashed casting attribute).
