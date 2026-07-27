# 🔑 Authentication (Session-based Web Guard)

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-27

---

## 1. Strategy

| Aspect | Decision |
|--------|----------|
| Provider | **Laravel Web Guard** — native session-based authentication |
| Method | Stateful Session Cookies (`laravel_session` and CSRF protection) |
| Session Verification | `auth` native middleware |
| Session Storage | Redis / Database / File-backed session store |
| Password Hashing | `bcrypt` / `argon2` via Laravel's `Hash` facade |
| Session Management | Stateful, session expires based on configuration, regenerated on login/logout |

> **Why Session Auth?** Since Inertia.js shares the same origin between the React frontend and Laravel backend, stateful session authentication is the secure and standard way to authenticate users. It eliminates the overhead of issuing, managing, and storing API Bearer tokens on the client.

---

## 2. How It Works

```
┌──────────────────────────────────────┐
│  Client (Inertia React Frontend)     │
│  Visits /login page                  │
└──────────────────┬───────────────────┘
                   │  GET /login
                   ▼
┌──────────────────────────────────────┐
│  Laravel Backend                     │
│  Renders Inertia 'Auth/Login' page   │
└──────────────────┬───────────────────┘
                   │
                   │  User submits credentials
                   │  POST /login (Axios/Inertia)
                   ▼
┌──────────────────────────────────────┐
│  Laravel Backend                     │
│  ┌────────────────────────────────┐  │
│  │  AuthController@login          │  │──── Verifies credentials via Auth::attempt()
│  └───────────────┬────────────────┘  │
│  ┌───────────────▼────────────────┐  │
│  │  $request->session()->regenerate()│  │──── Regenerates session ID (prevents fixation)
│  └───────────────┬────────────────┘  │
│  │  Redirect to Intended / Dashboard│  │──── Returns Inertia-compatible redirect
│  └────────────────────────────────┘  │
└──────────────────────────────────────┘
                   │
                   │  Subsequent Requests sent with cookie cookies automatically
                   ▼
┌──────────────────────────────────────┐
│  Laravel Backend (Protected Route)   │
│  ┌────────────────────────────────┐  │
│  │  auth Middleware               │  │──── Validates session cookie
│  └───────────────┬────────────────┘  │
│  ┌───────────────▼────────────────┐  │
│  │  Injects User into Request      │  │──── $request->user() or Auth::user() populated
│  └───────────────┬────────────────┘  │
│  │  Controller / Service          │  │
│  └────────────────────────────────┘  │
└──────────────────────────────────────┘
```

---

## 3. Auth Controller Implementation

```php
// app/Http/Controllers/AuthController.php
namespace App\Http\Controllers;

use App\Http\Requests\LoginRequest;
use App\Http\Requests\RegisterRequest;
use App\Models\User;
use App\Models\Role;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\ValidationException;
use Inertia\Inertia;
use Inertia\Response;

class AuthController extends Controller
{
    public function showLogin(): Response
    {
        return Inertia::render('Auth/Login');
    }

    public function login(LoginRequest $request): RedirectResponse
    {
        $credentials = $request->only('email', 'password');
        $remember = $request->boolean('remember', false);

        $user = User::where('email', $request->email)->first();

        if ($user && !$user->is_active) {
            throw ValidationException::withMessages([
                'email' => ['This user account is suspended.'],
            ]);
        }

        if (Auth::attempt($credentials, $remember)) {
            $request->session()->regenerate(); // Prevent session fixation

            // Update last login timestamp
            $user->update(['last_login_at' => now()]);

            return redirect()->intended(route('dashboard'));
        }

        throw ValidationException::withMessages([
            'email' => ['Invalid credentials provided.'],
        ]);
    }

    public function logout(Request $request): RedirectResponse
    {
        Auth::guard('web')->logout();

        $request->session()->invalidate();
        $request->session()->regenerateToken(); // Regenerate CSRF token

        return redirect()->route('login');
    }
}
```

---

## 4. Auth Routes Setup

Routes are placed in `routes/web.php` and mapped to standard web middleware:

```php
// routes/web.php
use App\Http\Controllers\AuthController;
use Illuminate\Support\Facades\Route;

// Guest routes (redirect to dashboard if logged in)
Route::middleware('guest')->group(function () {
    Route::get('/login', [AuthController::class, 'showLogin'])->name('login');
    Route::post('/login', [AuthController::class, 'login']);
});

// Authenticated routes
Route::middleware('auth')->group(function () {
    Route::post('/logout', [AuthController::class, 'logout'])->name('logout');
});
```

---

## 5. Security Rules

1. **Always** regenerate the session ID via `$request->session()->regenerate()` upon successful authentication to block session fixation attacks.
2. **Always** run `$request->session()->invalidate()` and `$request->session()->regenerateToken()` during logout to completely clear active sessions.
3. **Always** check user `is_active` status before letting them authenticate.
4. Set secure session attributes in `config/session.php`:
   - `'secure' => true` (Enforced in production/SSL)
   - `'http_only' => true` (Blocks JS access to cookie storage)
   - `'same_site' => 'lax'` (Mitigates CSRF vulnerabilities)
5. Utilize the `guest` middleware to redirect authenticated users away from authentication pages.
