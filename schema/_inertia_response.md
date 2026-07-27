# 📦 Inertia Response Contract

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-27

---

## 1. Response Contract

Inertia.js serves as the glue between the Laravel backend and the React frontend. Instead of returning JSON envelopes or Blade HTML templates, all controllers return an Inertia response containing the React Page component name and its properties (props).

### Page Render Response (GET)
```php
use Inertia\Inertia;
use Inertia\Response;

public function show(string $id): Response
{
    $product = $this->service->findById($id);

    return Inertia::render('Product/Show', [
        'product' => new ProductResource($product),
    ]);
}
```

### Response JSON Payload (Under the Hood)
When navigating or fetching pages, Inertia dynamically requests JSON. The backend responds with this structure:
```json
{
  "component": "Product/Show",
  "props": {
    "product": {
      "id": "uuid-value",
      "name": "Example Item",
      "price": 99.99
    },
    "auth": {
      "user": {
        "id": 1,
        "name": "Akram Bochama"
      }
    },
    "flash": {
      "success": null,
      "error": null
    }
  },
  "url": "/products/uuid-value",
  "version": "computed-assets-hash"
}
```

---

## 2. Mutation & Redirect Contract (POST/PUT/PATCH/DELETE)

For state-mutating requests, controllers must redirect the user back to a specific route or the previous page. To pass feedback (success or failure messages), controllers use Laravel Session Flash data.

### Redirect with Success Flash
```php
use Illuminate\Http\RedirectResponse;

public function store(CreateProductRequest $request): RedirectResponse
{
    $product = $this->service->create($request->validated());

    return redirect()->route('products.index')
        ->with('success', 'Product created successfully.');
}
```

### Redirect Back on Delete
```php
public function destroy(string $id): RedirectResponse
{
    $this->service->delete($id);

    return redirect()->back()
        ->with('success', 'Product deleted successfully.');
}
```

---

## 3. Flash Messages & Shared Props

Flash messages are stored in the Laravel session and automatically mapped to Inertia props globally inside the `HandleInertiaRequests` middleware (see [`_middleware.md`](./_middleware.md)).

The standard global props structure must support:
- `auth.user`: The currently authenticated user object (or `null`).
- `flash.success`: Success messages displayed via toast notifications.
- `flash.error`: Global action error messages.

---

## 4. Rules

1. **Every** controller method rendering a page must return `Inertia::render()`. Returning raw JSON envelopes or Blade HTML is prohibited unless it's a file download/export.
2. **Never** return a direct HTML redirect response for an external URL from inside an Inertia request. Use `Inertia::location($url)` if redirecting to an external site.
3. **CamelCase Keys**: Props passed to React components should use camelCase format inside resources to align with Javascript coding standards (e.g., `createdAt` instead of `created_at`).
4. **Thin Props**: Only pass variables that the page component requires. Do not dump large database records or entire relationships unless they are explicitly utilized by the view.
