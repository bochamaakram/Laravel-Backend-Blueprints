# ⚙️ Middleware Stack

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Middleware Execution Order

In Laravel 11, middleware is registered and structured inside `bootstrap/app.php`. Middlewares are divided into **Global**, **Group (API)**, and **Route-specific** layers. They execute in this exact sequence:

```
┌──────────────────────────────────────┐
│ 1. Global Middleware (Laravel core)  │
│    - TrustProxies                    │  ← Resolves trusted proxy headers
│    - HandleCors                      │  ← Configures CORS policies
│    - ValidatePostSize                │  ← Checks file size boundaries
│    - TrimStrings / ConvertEmptyStrings│  ← Sanitizes incoming string inputs
│ 2. Custom Global Middleware          │
│    - RequestIdMiddleware             │  ← Injects unique correlation UUID
│ 3. API Group Middleware              │
│    - throttle:api                    │  ← Throttles rate limits for API
│    - SubstituteBindings              │  ← Performs Route-Model binding
│    - RequestLoggerMiddleware         │  ← Structured logs for every API call
│ 4. Route-specific Guard Middleware   │
│    - auth:sanctum                    │  ← Verifies API token validity
│    - can:permission                  │  ← Validates authorization scopes
└──────────────────────────────────────┘
```

---

## 2. Custom Middlewares

### 2.1 Request ID Middleware
Generates a unique transaction identifier if not already provided by the web server (e.g. Nginx or Apache on o2switch):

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
        
        // Inject into request headers so it is available downstream
        $request->headers->set('X-Request-Id', $requestId);

        $response = $next($request);

        // Append to final response headers
        $response->headers->set('X-Request-Id', $requestId);

        return $response;
    }
}
```

### 2.2 Request Logger Middleware
Monitors transaction runtimes and formats structured execution logs:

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
use Illuminate\Foundation\Application;
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Foundation\Configuration\Middleware;

return Application::configure(basename(__DIR__))
    ->withRouting(
        api: __DIR__.'/../routes/api.php',
        commands: __DIR__.'/../routes/console.php',
        health: '/up',
    )
    ->withMiddleware(function (Middleware $middleware) {
        // 1. Append custom global middleware after Laravel core structures
        $middleware->append(RequestIdMiddleware::class);

        // 2. Add middleware specific to the API route group
        $middleware->api(prepend: [
            RequestLoggerMiddleware::class,
        ]);
    })
    ->withExceptions(function (Exceptions $exceptions) {
        // Exception handler configuration (see _error_handling.md)
    })->create();
```

---

## 4. Rules

1. **Never** read `X-Request-Id` directly from client inputs inside controllers — always interact with the sanitized value injected by `RequestIdMiddleware`.
2. **Never** disable request logging for mutative routes (POST, PUT, PATCH, DELETE).
3. Custom middleware classes must be saved inside `app/Http/Middleware/` and follow standard PSR-4 naming rules.
4. Set execution thresholds appropriately: global processing filters must never block or throttle thread limits on o2switch.
