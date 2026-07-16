# 📋 Structured Logging

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Strategy

| Aspect | Decision |
|--------|----------|
| Engine | **Monolog** (Laravel Native integration) |
| Format (dev) | Single/Daily files, colorized/line-formatted text |
| Format (prod) | JSON format (structured for machine indexing, e.g. Kibana/Grafana) |
| Correlation | `Log::shareContext(['requestId' => $requestId])` appended to all entries |
| Sensitive Data | **Never** log sensitive variables; apply masking |

---

## 2. Logger Configuration

Laravel logging is configured in `config/logging.php`. For production, configure the `stderr` or `daily` channel to run a custom formatter for JSON outputs:

```php
// config/logging.php
'channels' => [
    'stack' => [
        'driver' => 'stack',
        'channels' => ['daily'],
        'ignore_exceptions' => false,
    ],

    'daily' => [
        'driver' => 'daily',
        'path' => storage_path('logs/laravel.log'),
        'level' => env('LOG_LEVEL', 'info'),
        'days' => 14,
        'replace_placeholders' => true,
    ],

    'json' => [
        'driver' => 'monolog',
        'handler' => Monolog\Handler\StreamHandler::class,
        'formatter' => Monolog\Formatter\JsonFormatter::class,
        'with' => [
            'stream' => 'php://stderr',
        ],
        'level' => env('LOG_LEVEL', 'info'),
    ],
],
```

---

## 3. Log Correlation in Requests

In the `RequestIdMiddleware`, we share the request ID context globally. This ensures every downstream log call (even inside deep service layers) includes the transaction UUID automatically:

```php
// app/Http/Middleware/RequestIdMiddleware.php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class RequestIdMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        $requestId = $request->header('X-Request-Id') ?: (string) Str::uuid();
        
        $request->headers->set('X-Request-Id', $requestId);

        // Share the context globally for all logs in this lifecycle
        Log::shareContext([
            'requestId' => $requestId,
        ]);

        return $next($request);
    }
}
```

---

## 4. Log Levels

We strictly follow RFC 5424 levels:

| Level | Usage |
|-------|-------|
| `error` | Database downs, third-party critical api failures, system exceptions |
| `warning` | Throttling triggers, validation failures, model constraints, deprecations |
| `info` | API requests completion status, authentication triggers, cache flushes |
| `debug` | Local database query prints, variables payload dumps |

---

## 5. Sensitive Data Masking

Mask sensitive variables prior to log outputs:

```php
// app/Helpers/LogSanitizer.php
namespace App\Helpers;

class LogSanitizer
{
    public static function maskToken(string $token): string
    {
        if (strlen($token) <= 8) {
            return '****';
        }
        return substr($token, 0, 4) . '...' . substr($token, -4);
    }

    public static function maskEmail(string $email): string
    {
        $parts = explode('@', $email);
        if (count($parts) < 2) {
            return '***';
        }
        return substr($parts[0], 0, 1) . '***@' . $parts[1];
    }
}
```

**Never log**: passwords, raw authentication tokens, credit cards, or raw payload dumps containing sensitive keys.

---

## 6. Rules

1. **Always** use the `Log` facade (e.g. `Log::info()`, `Log::error()`). Running native PHP `error_log()`, `print_r()`, or `var_dump()` is strictly prohibited in production.
2. In request contexts, the global log channel must automatically carry `requestId`.
3. Select appropriate logging severities. Do not log standard validation errors as `error`; use `warning` or `info`.
4. Sanitize parameters utilizing `LogSanitizer` before printing context.
