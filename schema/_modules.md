# 🧩 Module Generation Pattern

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Module Scaffold

Every feature module inside the application follows standard Laravel conventions, decoupling request routing, validation, controller mappings, business services, Eloquent models, data serializers (Resources), and tests:

```
backend/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── ProductController.php      # Controller (thin)
│   │   ├── Requests/
│   │   │   ├── CreateProductRequest.php   # Insert request validator
│   │   │   └── UpdateProductRequest.php   # Edit request validator
│   │   └── Resources/
│   │       └── ProductResource.php        # JSON envelope serializer
│   ├── Models/
│   │   └── Product.php                    # Eloquent model (Active Record)
│   └── Services/
│       └── ProductService.php             # Domain business logic (fat service)
├── database/
│   ├── factories/
│   │   └── ProductFactory.php             # Seed data factory
│   └── migrations/
│       └── xxxx_xx_xx_xxxxxx_create_products_table.php
└── tests/
    └── Feature/
        └── ProductControllerTest.php      # Functional endpoint test
```

---

## 2. Layer Templates

### 2.1 Router
Routes are declared in `routes/api.php` under the Sanctum protection layer:

```php
// routes/api.php
use App\Http\Controllers\ProductController;
use Illuminate\Support\Facades\Route;

Route::middleware(['auth:sanctum'])->prefix('v1')->group(function () {
    Route::apiResource('products', ProductController::class);
});
```

### 2.2 Controller
Thin controllers handle HTTP parameters and invoke core services:

```php
// app/Http/Controllers/ProductController.php
namespace App\Http\Controllers;

use App\Http\Requests\CreateProductRequest;
use App\Http\Requests\UpdateProductRequest;
use App\Http\Requests\ListProductsRequest;
use App\Http\Resources\ProductResource;
use App\Services\ProductService;
use Illuminate\Http\JsonResponse;

class ProductController extends Controller
{
    protected ProductService $service;

    public function __construct(ProductService $service)
    {
        $this->service = $service;
    }

    public function index(ListProductsRequest $request): JsonResponse
    {
        $paginated = $this->service->findAll($request->validated());
        return $this->paginated($paginated, ProductResource::class);
    }

    public function store(CreateProductRequest $request): JsonResponse
    {
        $product = $this->service->create($request->validated());
        return $this->created(new ProductResource($product));
    }

    public function show(string $id): JsonResponse
    {
        $product = $this->service->findById($id);
        return $this->success(new ProductResource($product));
    }

    public function update(UpdateProductRequest $request, string $id): JsonResponse
    {
        $product = $this->service->update($id, $request->validated());
        return $this->success(new ProductResource($product));
    }

    public function destroy(string $id): JsonResponse
    {
        $this->service->delete($id);
        return $this->noContent();
    }
}
```

### 2.3 Service Layer
All business logic, security permissions checks, database queries, and auditing hooks execute in Service classes:

```php
// app/Services/ProductService.php
namespace App\Services;

use App\Models\Product;
use Illuminate\Pagination\LengthAwarePaginator;
use Illuminate\Support\Facades\Gate;

class ProductService
{
    public function findAll(array $filters): LengthAwarePaginator
    {
        Gate::authorize('content:read');

        $query = Product::query();

        if (!empty($filters['search'])) {
            $query->where('name', 'like', "%{$filters['search']}%");
        }

        $sortBy = $filters['sort_by'] ?? 'created_at';
        $sortOrder = $filters['sort_order'] ?? 'desc';
        $limit = $filters['limit'] ?? 20;

        return $query->orderBy($sortBy, $sortOrder)->paginate($limit);
    }

    public function findById(string $id): Product
    {
        Gate::authorize('content:read');
        return Product::findOrFail($id);
    }

    public function create(array $data): Product
    {
        Gate::authorize('content:create');
        return Product::create($data);
    }

    public function update(string $id, array $data): Product
    {
        Gate::authorize('content:update');
        $product = $this->findById($id);
        $product->update($data);
        return $product;
    }

    public function delete(string $id): void
    {
        Gate::authorize('content:delete');
        $product = $this->findById($id);
        $product->delete();
    }
}
```

### 2.4 Eloquent Model
Define primary keys (`HasUuids`), date attributes, and DB configuration:

```php
// app/Models/Product.php
namespace App\Models;

use Illuminate\Database\Eloquent\Concerns\HasUuids;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

class Product extends Model
{
    use HasFactory, HasUuids, SoftDeletes;

    protected $fillable = [
        'name',
        'description',
        'price',
        'stock',
    ];

    protected $casts = [
        'price' => 'decimal:2',
        'stock' => 'integer',
    ];
}
```

### 2.5 API JSON Resource
Standardizes the structure returned by API controllers:

```php
// app/Http/Resources/ProductResource.php
namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class ProductResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'description' => $this->description,
            'price' => (float) $this->price,
            'stock' => (int) $this->stock,
            'createdAt' => $this->created_at->toIso8601String(),
            'updatedAt' => $this->updated_at->toIso8601String(),
        ];
    }
}
```

---

## 3. Checklist for New Modules

- [ ] Create the database migration file: `database/migrations/xxxx_create_module_table.php`
- [ ] Create the Model class file with `HasUuids` and `SoftDeletes` traits in `app/Models/`
- [ ] Run migration command: `php artisan migrate`
- [ ] Register validation requests: `CreateRequest` and `UpdateRequest` in `app/Http/Requests/`
- [ ] Create API Resource mapper: `app/Http/Resources/`
- [ ] Create the domain service layer: `app/Services/`
- [ ] Create the controller: `app/Http/Controllers/`
- [ ] Register API routing mappings inside `routes/api.php`
- [ ] Declare new permissions in database seeder matrices and run `php artisan db:seed`
- [ ] Implement feature routing coverage tests inside `tests/Feature/`
