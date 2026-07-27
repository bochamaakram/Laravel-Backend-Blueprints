# ⚙️ Middleware Stack

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-27

---

## 1. Middleware Execution Order

In Laravel 11, middleware is registered and structured inside `bootstrap/app.php`. Since Inertia.js uses standard session-based communication, requests run through the **Global**, **Web Group**, and **Route-specific** middleware layers in this sequence:

```
┌──────────────────────────────────────┐
│ 1. Global Middleware (Laravel core)  │
│    - TrustProxies                    │  ← Resolves trusted proxy headers
│    - ValidatePostSize                │  ← Checks file size boundaries
│    - TrimStrings / ConvertEmptyStrings│  ← Sanitizes incoming string inputs
│ 2. Custom Global Middleware          │
│    - RequestIdMiddleware             │  ← Injects unique correlation UUID
│ 3. Web Group Middleware              │
│    - StartSession / ShareErrors      │  ← Starts session storage & binds validation errors
│    - VerifyCsrfToken                 │  ← Authenticates CSRF state mutations (XSRF cookies)
│    - HandleInertiaRequests           │  ← Configures core Inertia props (auth, flash data)
│    - RequestLoggerMiddleware         │  ← Structured logs for every page visit/mutation
│ 4. Route-specific Guard Middleware   │
│    - auth                            │  ← Verifies standard session authorization
│    - can:permission                  │  ← Validates authorization RBAC scopes
└──────────────────────────────────────┘
```

---

## 2. Custom Middlewares

### 2.1 Request ID Middleware
Generates a unique transaction identifier if not already provided by the web server:

```php
// app/Http/Middleware/RequestIdMiddleware.php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class RequestIdMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        $requestId = $request->header('X-Request-Id') ?: (string) Str::uuid();
        
        $request->headers->set('X-Request-Id', $requestId);

        $response = $next($request);

        $response->headers->set('X-Request-Id', $requestId);

        return $response;
    }
}
```

### 2.2 Handle Inertia Requests Middleware
This middleware is the pipeline between Laravel session states and the React UI. It populates global props shared on every frontend render (such as session flash messages and authenticated user properties):

```php
// app/Http/Middleware/HandleInertiaRequests.php
namespace App\Http\Middleware;

use Illuminate\Http\Request;
use Inertia\Middleware;

class HandleInertiaRequests extends Middleware
{
    /**
     * The root template that's loaded on the first page visit.
     */
    protected string $rootView = 'app';

    /**
     * Determines the current asset version.
     */
    public function version(Request $request): ?string
    {
        return parent::version($request);
    }

    /**
     * Defines the props that are shared by default.
     */
    public function share(Request $request): array
    {
        return array_merge(parent::share($request), [
            // Share the authenticated user profile
            'auth' => [
                'user' => $request->user() ? [
                    'id' => $request->user()->id,
                    'firstName' => $request->user()->first_name,
                    'lastName' => $request->user()->last_name,
                    'email' => $request->user()->email,
                    'role' => $request->user()->role ? $request->user()->role->name : null,
                ] : null,
            ],
            // Share flash session responses for toasts
            'flash' => [
                'success' => fn () => $request->session()->get('success'),
                'error' => fn () => $request->session()->get('error'),
            ],
        ]);
    }
}
```

### 2.3 Request Logger Middleware
Monitors request duration and logs standard attributes:

```php
// app/Http/Middleware/RequestLoggerMiddleware.php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;
use Symfony\Component\HttpFoundation\Response;

class RequestLoggerMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        $startTime = microtime(true);

        $response = $next($request);

        $duration = round((microtime(true) - $startTime) * 1000);

        Log::info('request completed', [
            'requestId' => $request->header('X-Request-Id'),
            'method' => $request->method(),
            'path' => $request->getPathInfo(),
            'statusCode' => $response->getStatusCode(),
            'duration' => "{$duration}ms",
            'ip' => $request->ip(),
            'userAgent' => $request->userAgent(),
        ]);

        return $response;
    }
}
```

---

## 3. Application Registration

Middleware bindings are registered via the application bootstrap configurations in `bootstrap/app.php`:

```php
// bootstrap/app.php
use App\Http\Middleware\RequestIdMiddleware;
use App\Http\Middleware\RequestLoggerMiddleware;
use App\Http\Middleware\HandleInertiaRequests;
use Illuminate\Foundation\Application;
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Foundation\Configuration\Middleware;
use Illuminate\Http\Middleware\AddLinkHeadersForPreloadedAssets;

return Application::configure(basename(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        commands: __DIR__.'/../routes/console.php',
        health: '/up',
    )
    ->withMiddleware(function (Middleware $middleware) {
        // 1. Append custom global middleware
        $middleware->append(RequestIdMiddleware::class);

        // 2. Add middleware specific to the web route group
        $middleware->web(append: [
            HandleInertiaRequests::class,
            AddLinkHeadersForPreloadedAssets::class,
            RequestLoggerMiddleware::class,
        ]);
    })
    ->withExceptions(function (Exceptions $exceptions) {
        // Exception handler configuration (see _error_handling.md)
    })->create();
```

---

## 4. Rules

1. **Never** disable CSRF protection (`VerifyCsrfToken`) globally. Inertia mutations rely strictly on CSRF verification.
2. **Never** share sensitive information (like user passwords, API tokens, or raw database configs) inside the `share` method of `HandleInertiaRequests`.
3. Flash messages mapped inside `HandleInertiaRequests` must always evaluate lazily (using closures `fn () => ...`) to avoid unnecessary CPU cycles when serving static props.
