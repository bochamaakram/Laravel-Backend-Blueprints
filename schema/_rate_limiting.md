# 🚦 Rate Limiting

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-27

---

## 1. Strategy

| Aspect | Decision |
|--------|----------|
| Engine | **Laravel RateLimiter Facade** (Monitors request counts) |
| Cache Store (dev) | File cache or Array cache |
| Cache Store (o2switch) | **File Cache** or **Database Cache** (Or Redis if activated in cPanel) |
| Identifier | Client IP address (`$request->ip()`) or User ID (`$request->user()?->id`) |

---

## 2. Rate Limit Tiers

We define explicit rate limiting tiers matching core transaction vulnerabilities:

| Tier Name | Time Window | Max Requests | Applied To |
|-----------|-------------|--------------|------------|
| `global` | 15 minutes | 100 requests | Every route endpoint globally |
| `auth` | 15 minutes | 10 requests | `/login`, `/register` mutations |
| `password-reset` | 1 hour | 3 requests | `/forgot-password` |
| `web` | 1 minute | 60 requests | Logged-in authenticated sessions |

---

## 3. Implementation

In Laravel 11, rate limiters are configured inside the boot process of `AppServiceProvider.php`:

```php
// app/Providers/AppServiceProvider.php
namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

class AppServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        // 1. Global limit (Unauthenticated edge limits)
        RateLimiter::for('global', function (Request $request) {
            return Limit::perMinutes(15, 100)->by($request->ip());
        });

        // 2. Authentication attempts limit
        RateLimiter::for('auth', function (Request $request) {
            return Limit::perMinutes(15, 10)->by($request->ip());
        });

        // 3. Password reset limits
        RateLimiter::for('password-reset', function (Request $request) {
            return Limit::perHour(3)->by($request->ip());
        });

        // 4. Standard authenticated user web limits
        RateLimiter::for('web', function (Request $request) {
            return Limit::perMinute(60)->by($request->user()?->id ?: $request->ip());
        });
    }
}
```

### 3.1 Applying Limiting to Routes
Assign limits using the standard `throttle` route middleware:

```php
// routes/web.php
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\AuthController;
use App\Http\Controllers\UserController;

// Global throttling applied at group level
Route::middleware(['throttle:global'])->group(function () {
    
    // Auth route throttling
    Route::post('/login', [AuthController::class, 'login'])->middleware('throttle:auth');
    
    // Logged-in throttling
    Route::middleware(['auth', 'throttle:web'])->group(function () {
        Route::get('/users', [UserController::class, 'index']);
    });
});
```

---

## 4. Response Headers

When rate limit check runs, the HTTP response includes headers automatically:

| Header | Description |
|--------|-------------|
| `X-RateLimit-Limit` | Max requests allowed in current window |
| `X-RateLimit-Remaining` | Remaining request balance |
| `X-RateLimit-Reset` | Timestamp when throttle bucket resets |
| `Retry-After` | Total seconds client must wait (returned during 429) |

---

## 5. Rules

1. **Always** apply the `global` rate limiter to the top level web route group.
2. Throttling triggers must throw `ThrottleRequestsException` resulting in a **429** HTTP code rendering the standard error page (handled in `_error_handling.md`).
3. For **o2switch**, configure cache driver (`CACHE_STORE=file` or `CACHE_STORE=database`) inside `.env` to ensure requests states are stored persistently. Do not use `array` cache in production.
4. React frontend forms must capture 429 status exceptions gracefully and inform the user of the lockout window length.
