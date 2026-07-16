# ❌ Exception & Error Handling

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Exception Mapping Strategy

In a Laravel API backend, all errors and exceptions are intercepted globally and rendered into the standard API response envelope. Rather than utilizing JavaScript error classes, we map PHP's native and framework-level exceptions to standard API error codes:

| Framework Exception | HTTP Status | API Error Code | Description |
|---------------------|-------------|----------------|-------------|
| `ValidationException` | `400` / `422` | `VALIDATION_ERROR` | Request input validation failed |
| `AuthenticationException` | `401` | `UNAUTHORIZED` | User is not logged in / token invalid |
| `AccessDeniedHttpException` | `403` | `FORBIDDEN` | Authenticated user lacks permission |
| `ModelNotFoundException` \| `NotFoundHttpException` | `404` | `NOT_FOUND` | Database row or route not found |
| `QueryException` (MySQL Duplicate `1062`) | `409` | `CONFLICT` | Unique key violation / duplicate record |
| `ThrottleRequestsException` | `429` | `RATE_LIMIT_EXCEEDED` | Exceeded rate limiting threshold |
| General `Throwable` | `500` | `INTERNAL_ERROR` | Unexpected server exception |

---

## 2. Custom Base Exception

Custom exceptions should inherit from standard PHP exception models and optionally include custom HTTP codes:

```php
// app/Exceptions/AppException.php
namespace App\Exceptions;

use Exception;

abstract class AppException extends Exception
{
    abstract public function getStatusCode(): int;
    abstract public function getErrorCode(): string;
    
    public function getDetails(): ?array
    {
        return null;
    }
}
```

Example of a subclass:

```php
// app/Exceptions/ConflictException.php
namespace App\Exceptions;

class ConflictException extends AppException
{
    protected string $errorCode = 'CONFLICT';

    public function getStatusCode(): int
    {
        return 409;
    }

    public function getErrorCode(): string
    {
        return $this->errorCode;
    }
}
```

---

## 3. Global Exception Handler Registration

In Laravel 11, global exception formatting is defined inside `bootstrap/app.php` using the `withExceptions` configuration hook:

```php
// bootstrap/app.php
use Illuminate\Foundation\Application;
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;
use Illuminate\Validation\ValidationException;
use Illuminate\Auth\AuthenticationException;
use Symfony\Component\HttpKernel\Exception\AccessDeniedHttpException;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Illuminate\Database\QueryException;
use Illuminate\Http\Exceptions\ThrottleRequestsException;
use App\Exceptions\AppException;

return Application::configure(basename(__DIR__))
    // ... routes and middleware config
    ->withExceptions(function (Exceptions $exceptions) {
        $exceptions->render(function (Throwable $e, Request $request) {
            if ($request->is('api/*')) {
                return formatApiException($e, $request);
            }
        });
    })->create();

/** Helper function to format exceptions for API */
function formatApiException(Throwable $e, Request $request): Response
{
    $statusCode = 500;
    $errorCode = 'INTERNAL_ERROR';
    $message = config('app.debug') ? $e->getMessage() : 'An unexpected error occurred';
    $details = null;

    if ($e instanceof AppException) {
        $statusCode = $e->getStatusCode();
        $errorCode = $e->getErrorCode();
        $message = $e->getMessage();
        $details = $e->getDetails();
    } elseif ($e instanceof ValidationException) {
        $statusCode = 400; // Force 400 bad request for schema validation consistency
        $errorCode = 'VALIDATION_ERROR';
        $message = 'Validation failed';
        $details = ['errors' => $e->errors()];
    } elseif ($e instanceof AuthenticationException) {
        $statusCode = 401;
        $errorCode = 'UNAUTHORIZED';
        $message = 'Authentication required';
    } elseif ($e instanceof AccessDeniedHttpException) {
        $statusCode = 403;
        $errorCode = 'FORBIDDEN';
        $message = 'Missing required permissions';
    } elseif ($e instanceof ModelNotFoundException || $e instanceof NotFoundHttpException) {
        $statusCode = 404;
        $errorCode = 'NOT_FOUND';
        $message = 'Resource or route not found';
    } elseif ($e instanceof ThrottleRequestsException) {
        $statusCode = 429;
        $errorCode = 'RATE_LIMIT_EXCEEDED';
        $message = 'Too many requests, please try again later';
    } elseif ($e instanceof QueryException) {
        // Inspect MySQL duplicate entry error code (1062)
        if ($e->errorInfo[1] === 1062) {
            $statusCode = 409;
            $errorCode = 'CONFLICT';
            $message = 'Resource already exists';
        }
    }

    $response = [
        'success' => false,
        'error' => [
            'code' => $errorCode,
            'message' => $message,
            'details' => $details,
        ],
        'meta' => [
            'requestId' => $request->header('X-Request-Id'),
            'timestamp' => now()->toIso8601String(),
        ],
    ];

    if (config('app.debug') && $statusCode === 500) {
        $response['error']['stack'] = $e->getTraceAsString();
    }

    return response()->json($response, $statusCode);
}
```

---

## 4. Rules

1. **Never** leak sensitive environment values, database schemas, or query outputs inside API exception responses.
2. In production environments (`app.debug = false`), stack traces must be stripped entirely.
3. Catch low-level database constraints inside Services and translate them to explicit domain exceptions (like `ConflictException`) rather than letting raw database exceptions bubble up directly where possible.
4. Exception codes must match the naming standard (uppercase with underscores, e.g., `VALIDATION_ERROR`).
