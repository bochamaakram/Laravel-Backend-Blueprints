# 📏 Conventions & Coding Standards

> **Status:** Source of Truth  
> **Applies to:** All Laravel backend code  
> **Last Updated:** 2026-07-27

---

## 1. Language & Runtime

| Item | Standard |
|------|----------|
| Language | PHP ≥ 8.2 |
| Framework | Laravel 11.x |
| Strict Types | Enabled (`declare(strict_types=1);` in every file) |
| Package Manager | Composer |
| Code Styling | PSR-12 / PER Coding Style 2.0 |

---

## 2. Naming Conventions

### Files & Directories

| Element | Convention | Example |
|---------|-----------|---------|
| Controller class | `StudlyCapsController.php` | `ProductController.php` |
| Service class | `StudlyCapsService.php` | `ProductService.php` |
| Request validator | `StudlyCapsRequest.php` | `CreateProductRequest.php` |
| Resource serializer | `StudlyCapsResource.php` | `ProductResource.php` |
| Eloquent model | `StudlyCaps` singular | `Product.php` |
| Migration file | `yyyy_mm_dd_hhmmss_snake_case.php` | `2026_07_16_000000_create_products_table.php` |
| Seeder class | `StudlyCapsSeeder.php` | `ProductSeeder.php` |
| Model Factory | `StudlyCapsFactory.php` | `ProductFactory.php` |

### Code Identifiers

| Element | Convention | Example |
|---------|-----------|---------|
| Class | `PascalCase` (StudlyCaps) | `ProductService` |
| Method | `camelCase` | `findProductById` |
| Constant | `SCREAMING_SNAKE_CASE` | `STATUS_ACTIVE` |
| Property / Variable | `camelCase` (or `snake_case` in models) | `$productId` |
| DB Column | `snake_case` | `role_id` |
| Route path | `kebab-case` plural | `/user-roles` |
| Route name | `snake_case` dot notation | `users.show` |
| Env variable | `SCREAMING_SNAKE_CASE` | `DB_DATABASE` |

---

## 3. Import Order (use statements)

Imports must be ordered alphabetically and grouped as follows:

```php
<?php

declare(strict_types=1);

namespace App\Services;

// 1. PHP Core / Built-ins (optional grouping)
use Exception;

// 2. Third-party packages / Laravel Framework classes
use Illuminate\Support\Facades\DB;
use Spatie\Permission\Models\Role;

// 3. Internal Application namespaces
use App\Models\User;
use App\Models\AuditLog;
```

---

## 4. Coding & Namespace Rules

- **Strict Types**: Always write `declare(strict_types=1);` directly under the open PHP tag.
- **Short Arrays**: Always use `[]` instead of `array()`.
- **Visibility Modifiers**: Explicitly define `public`, `protected`, or `private` on all methods and properties.
- **Type Hinting**: Always specify parameter type hints and return type hints on functions/methods. Use `void` if nothing is returned. Use nullable types (e.g., `?string`) where appropriate.

---

## 5. Function Rules

- Max length: **40 lines** (excluding comments/PHPDoc).
- Max parameters: **3** — use a DTO or array options object beyond that.
- Document complex logic with PHPDoc tags (`@param`, `@return`, `@throws`).
- Prefer short closures (`fn() => ...`) for simple transformations.

---

## 6. Layer Responsibilities

```
Layer         │ Allowed Dependencies              │ Forbidden
──────────────┼───────────────────────────────────┼───────────────────────────
Route(web.php)│ Controller, Middleware            │ Service, Model, DB
Form Request  │ Model (for authorization check)   │ Service, Controller
Controller    │ Service, Resource, Form Request   │ Direct Database/SQL
Service       │ Model, other Services, DB         │ HTTP Request, Response
Model         │ Database relations, query scopes  │ HTTP Controllers/Requests
```

---

## 7. Error Handling

- **Never** return raw errors in HTTP responses — throw custom exceptions or allow built-in ones to cascade to the handler.
- Always catch database-level issues (like double entry keys) in the Service or Controller layer to handle gracefully or map them.
- Follow the taxonomy in `_error_handling.md`.

---

## 8. Git Conventions

### Commits (Conventional Commits)

```
<type>(<scope>): <short description>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `ci`

---

## 9. Approved Dependencies

| Package | Purpose |
|---------|---------|
| `inertiajs/inertia-laravel` | Inertia.js Laravel adapter |
| `spatie/laravel-permission` | Roles and permissions (RBAC) |
| `pestphp/pest` | Testing Framework (Modern alternative to PHPUnit) |
| `fakerphp/faker` | Seeding / test data generation |
| `laravel/pint` | PHP code style tool |

### Forbidden Practices

- ❌ **Calling `env()` directly**: Outside config files. Always load env variables into a config file (e.g. `config/services.php`) and retrieve via `config('services.name')`.
- ❌ **Raw SQL interpolation**: Never execute raw queries with string concatenation — always bind parameters.
- ❌ **God Controllers**: Keep controllers thin. All business logic must live in Services/Actions.
- ❌ **Shared Mutable State in Tests**: Always isolate test databases with `RefreshDatabase`.

---

## 10. Code Quality (Laravel Pint)

All code must compile cleanly and pass Laravel Pint formatting checks. The Pint configuration (`pint.json`) targets the PSR-12 standard:

```json
{
  "preset": "laravel"
}
```

Run Pint to auto-format:
```bash
./vendor/bin/pint
```
