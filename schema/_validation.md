# Request Validation

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Strategy

| Aspect | Decision |
|--------|----------|
| Library | Laravel Form Request Classes |
| Validation Target | `body` parameters, `query` string parameters, and `route` route params |
| Location | Prior to Controller (intercepted automatically by HTTP kernel) |
| Error Output | Custom mapped validation error envelope (`VALIDATION_ERROR`) |

---

## 2. Form Request Validator Pattern

In Laravel, validation is handled by dedicating a class extending `Illuminate\Foundation\Http\FormRequest`. When a route invokes a controller mapping a Form Request, the validation runs before the controller method executes.

```php
// app/Http/Requests/CreateUserRequest.php
namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class CreateUserRequest extends FormRequest
{
    /**
     * Determine if the user is authorized to make this request.
     */
    public function authorize(): bool
    {
        // Permission checking is generally handled in middleware,
        // but can also be verified here.
        return true;
    }

    /**
     * Get the validation rules that apply to the request.
     */
    public function rules(): array
    {
        return [
            'email' => 'required|email|max:255|unique:users,email',
            'password' => [
                'required',
                'string',
                'min:8',
                'max:128',
                'regex:/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])/' // Uppercase, lowercase, digit, special char
            ],
            'first_name' => 'required|string|min:1|max:100',
            'last_name' => 'required|string|min:1|max:100',
            'role_id' => 'required|exists:roles,id',
        ];
    }

    /**
     * Get custom messages for validator errors.
     */
    public function messages(): array
    {
        return [
            'password.regex' => 'Password must contain at least one uppercase letter, one lowercase letter, one digit, and one special character.',
        ];
    }
}
```

---

## 3. Core Form Requests

### 3.1 Update User Request
Handles updating user parameters, resolving resource uniqueness excluding the current user:

```php
// app/Http/Requests/UpdateUserRequest.php
namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class UpdateUserRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        // Retrieve route parameter ID (e.g. users/{user})
        $userId = $this->route('user');

        return [
            'email' => 'nullable|email|max:255|unique:users,email,' . $userId,
            'first_name' => 'nullable|string|min:1|max:100',
            'last_name' => 'nullable|string|min:1|max:100',
            'is_active' => 'nullable|boolean',
            'role_id' => 'nullable|exists:roles,id',
        ];
    }
}
```

### 3.2 List Users Query Request
Handles query validations for filtering, pagination, and sorting:

```php
// app/Http/Requests/ListUsersRequest.php
namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class ListUsersRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'page' => 'nullable|integer|min:1',
            'limit' => 'nullable|integer|min:1|max:100',
            'sort_by' => 'nullable|string|in:created_at,email,first_name',
            'sort_order' => 'nullable|string|in:asc,desc',
            'search' => 'nullable|string|max:100',
            'is_active' => 'nullable|boolean',
            'role_id' => 'nullable|integer',
        ];
    }

    protected function prepareForValidation(): void
    {
        // Enforce default values before running rules
        $this->merge([
            'page' => $this->query('page', 1),
            'limit' => $this->query('limit', 20),
            'sort_by' => $this->query('sort_by', 'created_at'),
            'sort_order' => $this->query('sort_order', 'desc'),
        ]);
    }
}
```

---

## 4. Usage in Controller

Form Requests are injected directly into controller methods:

```php
// app/Http/Controllers/UserController.php
namespace App\Http\Controllers;

use App\Http\Requests\CreateUserRequest;
use App\Http\Requests\ListUsersRequest;
use App\Http\Requests\UpdateUserRequest;
use Illuminate\Http\JsonResponse;

class UserController extends Controller
{
    public function store(CreateUserRequest $request): JsonResponse
    {
        // Validated data is accessed via $request->validated()
        $data = $request->validated();
        
        // Controller business logic ...
    }

    public function index(ListUsersRequest $request): JsonResponse
    {
        $filters = $request->validated();
        
        // Query lists ...
    }
}
```

---

## 5. Error Response Format

When validation fails, the global exception handler catches `ValidationException` and returns the standard envelope:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": {
      "errors": {
        "email": [
          "The email field is required."
        ],
        "password": [
          "The password field must be at least 8 characters."
        ]
      }
    }
  },
  "meta": {
    "requestId": "abc-123",
    "timestamp": "2026-07-16T22:45:00+01:00"
  }
}
```

---

## 6. Rules

1. **Every** controller method executing database operations on user-supplied inputs must map an explicit Form Request class.
2. Validation parsing must occur **after** Sanctum authentication resolves the user token.
3. String inputs should be trimmed and sanitized using Laravel's core `TrimStrings` middleware (enabled globally).
4. **Never** run validation rules inside services or controllers directly. Use Form Request wrappers to ensure clean separation of concerns.
