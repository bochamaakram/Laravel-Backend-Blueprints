# 🔑 Authentication (Laravel Sanctum)

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Strategy

| Aspect | Decision |
|--------|----------|
| Provider | **Laravel Sanctum** — lightweight API token authentication |
| Method | Sanctum-issued API Token (Bearer token) |
| Token Verification | `auth:sanctum` native middleware |
| Token Storage | DB table `personal_access_tokens` (hashed) |
| Password Hashing | `bcrypt` / `argon2` via Laravel's `Hash` facade |
| Session Management | Stateless API-based (tokens carry specific expirations) |

> **Why Laravel Sanctum?** Sanctum provides a featherweight authentication system for SPAs, mobile applications, and simple APIs. It issues simple token pairs stored securely on the client and verified against a hashed record in the database, requiring zero external server calls.

---

## 2. How It Works

```
┌──────────────────────────────────────┐
│  Client (Frontend / Postman)         │
│  Sends email/password to login       │
└──────────────────┬───────────────────┘
                   │  POST /api/v1/auth/login
                   ▼
┌──────────────────────────────────────┐
│  Laravel API                         │
│  ┌────────────────────────────────┐  │
│  │  AuthController@login          │  │──── Verifies credentials via Hash::check()
│  └───────────────┬────────────────┘  │
│  ┌───────────────▼────────────────┐  │
│  │  $user->createToken('api')     │  │──── Generates plainTextToken
│  └───────────────┬────────────────┘  │
│  ┌───────────────▼────────────────┐  │
│  │  Return JSON response          │  │──── Returns token to Client
│  └────────────────────────────────┘  │
└──────────────────────────────────────┘
                   │
                   │  Subsequent Request with header:
                   │  Authorization: Bearer <plainTextToken>
                   ▼
┌──────────────────────────────────────┐
│  Laravel API (Protected Route)       │
│  ┌────────────────────────────────┐  │
│  │  auth:sanctum Middleware       │  │──── Hashes token and checks database
│  └───────────────┬────────────────┘  │
│  ┌───────────────▼────────────────┐  │
│  │  Injects User into Request      │  │──── $request->user() populated
│  └───────────────┬────────────────┘  │
│  │  Controller / Service          │  │
│  └────────────────────────────────┘  │
└──────────────────────────────────────┘
```

---

## 3. SDK & Installation

Sanctum is built into Laravel. For configuration validation, ensure api capabilities are active:

```bash
# Enable API routing and Sanctum in Laravel 11
php artisan install:api
```

This command creates the `routes/api.php` file, runs required database migrations (creating `personal_access_tokens` table), and injects Sanctum's configuration into the app bootstrap configuration.

---

## 4. Auth Controller Implementation

```php
// app/Http/Controllers/AuthController.php
namespace App\Http\Controllers;

use App\Http\Requests\LoginRequest;
use App\Http\Requests\RegisterRequest;
use App\Http\Resources\UserResource;
use App\Models\User;
use App\Models\Role;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\ValidationException;

class AuthController extends Controller
{
    use Traits\ApiResponses;

    public function register(RegisterRequest $request): JsonResponse
    {
        $defaultRole = Role::where('name', 'Viewer')->first();

        $user = User::create([
            'first_name' => $request->first_name,
            'last_name' => $request->last_name,
            'email' => $request->email,
            'password' => Hash::make($request->password), // Secure hashing
            'role_id' => $defaultRole->id,
            'is_active' => true,
        ]);

        $token = $user->createToken('auth_token')->plainTextToken;

        return $this->success([
            'user' => new UserResource($user),
            'access_token' => $token,
            'token_type' => 'Bearer',
        ], 201);
    }

    public function login(LoginRequest $request): JsonResponse
    {
        $user = User::where('email', $request->email)->first();

        if (! $user || ! Hash::check($request->password, $user->password)) {
            throw ValidationException::withMessages([
                'email' => ['Invalid credentials provided.'],
            ]);
        }

        if (! $user->is_active) {
            throw ValidationException::withMessages([
                'email' => ['This user account is suspended.'],
            ]);
        }

        // Update last login timestamp
        $user->update(['last_login_at' => now()]);

        // Revoke existing tokens for single-device session behavior (optional)
        $user->tokens()->delete();

        $token = $user->createToken('auth_token')->plainTextToken;

        return $this->success([
            'user' => new UserResource($user),
            'access_token' => $token,
            'token_type' => 'Bearer',
        ]);
    }

    public function logout(Request $request): JsonResponse
    {
        // Delete current token in use
        $request->user()->currentAccessToken()->delete();

        return $this->noContent();
    }

    public function me(Request $request): JsonResponse
    {
        return $this->success(new UserResource($request->user()));
    }
}
```

---

## 5. Auth Routes Setup

```php
// routes/api.php
use App\Http\Controllers\AuthController;
use Illuminate\Support\Facades\Route;

// Public authentication routes
Route::prefix('auth')->group(function () {
    Route::post('/register', [AuthController::class, 'register']);
    Route::post('/login', [AuthController::class, 'login']);
});

// Protected authentication routes
Route::middleware('auth:sanctum')->prefix('auth')->group(function () {
    Route::get('/me', [AuthController::class, 'me']);
    Route::post('/logout', [AuthController::class, 'logout']);
});
```

---

## 6. Security Rules

1. **Never** log plain text authentication tokens.
2. **Never** bypass request validation rules for password and email inputs.
3. **Always** check `is_active` parameter during credential validations.
4. **Always** revoke tokens during logout requests to clear the database.
5. In production environments, set API token expiration inside `config/sanctum.php` (e.g., `expiration => 60` for 1 hour token duration).
6. Force HTTPS on auth endpoints to prevent token sniffing over open connections on shared hosting environments.
