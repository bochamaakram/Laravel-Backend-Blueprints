# ❌ Exception & Error Handling

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-27

---

## 1. Exception Mapping Strategy

In an Inertia monolith application, exceptions are managed globally and returned to the client in an Inertia-compatible format. Rather than returning custom structured JSON error blocks, exceptions map to redirects or Inertia Error view components:

| Framework Exception | Target Behavior | User Experience |
|---------------------|-----------------|-----------------|
| `ValidationException` | Redirect back (302/303) | Validation error messages highlighted on form fields |
| `AuthenticationException` | Redirect to route `'login'` (302) | User is redirected to Login page |
| `AccessDeniedHttpException` | Render Inertia Page `'Error'` with prop `status: 403` | Screen displaying "Access Denied / Forbidden" |
| `ModelNotFoundException` | Render Inertia Page `'Error'` with prop `status: 404` | Screen displaying "Page or Resource Not Found" |
| `ThrottleRequestsException` | Redirect back with error flash | Screen showing rate limit notification |
| General `Throwable` | Render Inertia Page `'Error'` with prop `status: 500` | Screen displaying "Internal Server Error" |

---

## 2. Global Exception Handler Registration

In Laravel 11, global exception routing is configured inside `bootstrap/app.php` using the `withExceptions` configuration hook. We intercept failure codes and return an Inertia rendering response for production environments, while preserving debug screen functionality for local development:

```php
// bootstrap/app.php
use Illuminate\Foundation\Application;
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;
use Inertia\Inertia;

return Application::configure(basename(__DIR__))
    // ... routes and middleware config
    ->withExceptions(function (Exceptions $exceptions) {
        $exceptions->respond(function (Response $response, Throwable $e, Request $request) {
            // Keep default detail pages during local development
            if (app()->environment('local')) {
                return $response;
            }

            $statusCode = $response->getStatusCode();

            // Intercept standard HTTP errors and return Inertia screen components
            if (in_array($statusCode, [403, 404, 500, 503])) {
                return Inertia::render('Error', [
                    'status' => $statusCode,
                ])
                ->toResponse($request)
                ->setStatusCode($statusCode);
            }

            return $response;
        });
    })->create();
```

---

## 3. React Error Component Consumer

The frontend app includes a general `'Error'` page mapped to handle these status variables:

```jsx
// resources/js/Pages/Error.jsx
import React from 'react';

export default function Error({ status }) {
    const title = {
        503: '503: Service Unavailable',
        500: '500: Server Error',
        404: '404: Page Not Found',
        403: '403: Forbidden',
    }[status] ?? 'An Error Occurred';

    const description = {
        503: 'Sorry, we are doing some maintenance. Please check back soon.',
        500: 'Whoops, something went wrong on our servers.',
        404: 'Sorry, the page you are looking for could not be found.',
        403: 'Sorry, you are forbidden from accessing this page.',
    }[status] ?? 'An unexpected error occurred.';

    return (
        <div className="flex flex-col items-center justify-center min-h-screen bg-gray-100 text-gray-800">
            <h1 className="text-4xl font-bold mb-2">{title}</h1>
            <p className="text-lg text-gray-600">{description}</p>
            <a href="/" className="mt-4 px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700">
                Go Home
            </a>
        </div>
    );
}
```

---

## 4. Rules

1. **Never** leak sensitive system details, stack traces, or MySQL query exceptions inside Inertia props.
2. Ensure the HTTP response status code is correctly set on the final Inertia response container (e.g. `$response->setStatusCode(404)`) to enable correct client-side and crawler tracking.
3. Catch low-level database constraints inside Services and translate them to explicit redirect actions or user-facing validations rather than letting raw exception screens show.
