# 📦 API Response Envelope

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Response Contract

**Every** API response returned by the backend uses this standard envelope structure.

### Success Response
```json
{
  "success": true,
  "data": {
    "id": "uuid-value",
    "name": "Example Item"
  },
  "meta": {
    "requestId": "uuid",
    "timestamp": "ISO-8601"
  }
}
```

### Success Response (with Pagination)
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid-value",
      "name": "Example Item"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "totalPages": 8,
    "hasNext": true,
    "hasPrev": false
  },
  "meta": {
    "requestId": "uuid",
    "timestamp": "ISO-8601"
  }
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message",
    "details": null
  },
  "meta": {
    "requestId": "uuid",
    "timestamp": "ISO-8601"
  }
}
```

---

## 2. API Response Trait

Controllers implement standard formatting capabilities using a trait:

```php
// app/Http/Controllers/Traits/ApiResponses.php
namespace App\Http\Controllers\Traits;

use Illuminate\Http\JsonResponse;
use Illuminate\Pagination\LengthAwarePaginator;

trait ApiResponses
{
    protected function success(mixed $data, int $statusCode = 200): JsonResponse
    {
        return response()->json([
            'success' => true,
            'data' => $data,
            'meta' => [
                'requestId' => request()->header('X-Request-Id'),
                'timestamp' => now()->toIso8601String(),
            ],
        ], $statusCode);
    }

    protected function created(mixed $data): JsonResponse
    {
        return $this->success($data, 201);
    }

    protected function noContent(): JsonResponse
    {
        return response()->json(null, 204);
    }

    protected function paginated(LengthAwarePaginator $paginator, mixed $resourceClass = null): JsonResponse
    {
        $items = $resourceClass 
            ? $resourceClass::collection($paginator->items()) 
            : $paginator->items();

        return response()->json([
            'success' => true,
            'data' => $items,
            'pagination' => [
                'page' => $paginator->currentPage(),
                'limit' => $paginator->perPage(),
                'total' => $paginator->total(),
                'totalPages' => $paginator->lastPage(),
                'hasNext' => $paginator->hasMorePages(),
                'hasPrev' => $paginator->currentPage() > 1,
            ],
            'meta' => [
                'requestId' => request()->header('X-Request-Id'),
                'timestamp' => now()->toIso8601String(),
            ],
        ], 200);
    }
}
```

---

## 3. Usage in Controller

Extend the trait on the base Controller class:

```php
// app/Http/Controllers/Controller.php
namespace App\Http\Controllers;

class Controller
{
    use Traits\ApiResponses;
}
```

Then return responses cleanly in subclass methods:

```php
// app/Http/Controllers/ProductController.php
namespace App\Http\Controllers;

use App\Services\ProductService;
use App\Http\Resources\ProductResource;
use App\Http\Requests\ListProductsRequest;
use Illuminate\Http\JsonResponse;

class ProductController extends Controller
{
    protected ProductService $service;

    public function __construct(ProductService $service)
    {
        $this->service = $service;
    }

    public function show(string $id): JsonResponse
    {
        $product = $this->service->findById($id);
        return $this->success(new ProductResource($product));
    }

    public function index(ListProductsRequest $request): JsonResponse
    {
        $paginatedProducts = $this->service->findAll($request->validated());
        return $this->paginated($paginatedProducts, ProductResource::class);
    }
}
```

---

## 4. HTTP Status Code Matrix

| Status | When |
|--------|------|
| `200` | Successful GET, PUT, PATCH operations |
| `201` | Successful POST (resource creation) |
| `204` | Successful DELETE (no content returned) |
| `400` | Input validation failed |
| `401` | Unauthorized / Missing or invalid token |
| `403` | Access forbidden / Insufficient permissions |
| `404` | Resource or route not found |
| `409` | Conflict (e.g., resource duplicate keys) |
| `429` | Rate limits exceeded |
| `500` | Unexpected server Exception |

---

## 5. Rules

1. **Every** response returned from Controllers must be formatted using the `ApiResponses` trait. Raw array returns are strictly prohibited.
2. The payload structure of `meta` (specifically `requestId` and `timestamp`) must always be populated.
3. Errors are handled and formatted by the Exception Handler (`bootstrap/app.php`), and must match the structure defined here.
