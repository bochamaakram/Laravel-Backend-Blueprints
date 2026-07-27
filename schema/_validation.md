# Request Validation

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-27

---

## 1. Strategy

| Aspect | Decision |
|--------|----------|
| Library | Laravel Form Request Classes |
| Validation Target | `body` parameters, `query` string parameters, and `route` route params |
| Location | Prior to Controller (intercepted automatically by HTTP kernel) |
| Error Output | Automatic redirect back with flash session errors (mapped to React `errors` props) |

---

## 2. Form Request Validator Pattern

In Laravel, validation is handled by dedicating a class extending `Illuminate\Foundation\Http\FormRequest`. When a route invokes a controller mapping a Form Request, the validation runs before the controller method executes.

```php
// app/Http/Requests/CreateUserRequest.php
namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class CreateUserRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'email' => 'required|email|max:255|unique:users,email',
            'password' => [
                'required',
                'string',
                'min:8',
                'max:128',
            ],
            'first_name' => 'required|string|min:1|max:100',
            'last_name' => 'required|string|min:1|max:100',
            'role_id' => 'required|exists:roles,id',
        ];
    }
}
```

---

## 3. Usage in Controller

Form Requests are injected directly into controller methods. If validation succeeds, execution proceeds. If it fails, an exception is thrown, which redirects the user back to the form page:

```php
// app/Http/Controllers/UserController.php
namespace App\Http\Controllers;

use App\Http\Requests\CreateUserRequest;
use App\Http\Requests\ListUsersRequest;
use Illuminate\Http\RedirectResponse;
use Inertia\Inertia;
use Inertia\Response;

class UserController extends Controller
{
    public function store(CreateUserRequest $request): RedirectResponse
    {
        // Validated data is accessed via $request->validated()
        $this->service->create($request->validated());
        
        return redirect()->route('users.index')
            ->with('success', 'User created successfully.');
    }
}
```

---

## 4. Error Propagation & React Consumer Pattern

When validation fails, Laravel throws a `ValidationException`. The framework intercepts this exception, redirects the client back to the previous page (returning an HTTP 302 or 303 response), and stores the validation errors in the session.

Inertia's frontend client detects the redirect, updates the page props, and populates the `errors` object.

### Frontend React Code Example:
```jsx
import React from 'react';
import { useForm } from '@inertiajs/react';

export default function CreateUser() {
    const { data, setData, post, errors, processing } = useForm({
        first_name: '',
        last_name: '',
        email: '',
        role_id: '',
    });

    const handleSubmit = (e) => {
        e.preventDefault();
        post('/users');
    };

    return (
        <form onSubmit={handleSubmit}>
            <div>
                <label>First Name</label>
                <input 
                    type="text" 
                    value={data.first_name} 
                    onChange={e => setData('first_name', e.target.value)} 
                />
                {errors.first_name && <p className="text-red-500">{errors.first_name}</p>}
            </div>

            <div>
                <label>Email</label>
                <input 
                    type="email" 
                    value={data.email} 
                    onChange={e => setData('email', e.target.value)} 
                />
                {errors.email && <p className="text-red-500">{errors.email}</p>}
            </div>

            <button type="submit" disabled={processing}>Save User</button>
        </form>
    );
}
```

---

## 5. Rules

1. **Every** controller method executing database mutations on user-supplied inputs must map an explicit Form Request class.
2. Validation parsing must occur **after** session authentication resolves the authenticated user.
3. String inputs should be trimmed and sanitized using Laravel's core `TrimStrings` middleware (enabled globally).
4. **Never** run validation rules inside services or controllers directly. Use Form Request wrappers to ensure clean separation of concerns.
5. All validation error keys returned to React components must match the field name keys submitted in the request payload.
