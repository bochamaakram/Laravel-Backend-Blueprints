# 🧩 Module Generation Pattern

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-27

---

## 1. Module Scaffold

Every feature module inside the application follows standard Laravel conventions integrated with Inertia.js views:

```
app_name/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── ProductController.php      # Controller (thin, returns Inertia views/redirects)
│   │   ├── Requests/
│   │   │   ├── CreateProductRequest.php   # Insert request validator
│   │   │   └── UpdateProductRequest.php   # Edit request validator
│   │   └── Resources/
│   │       └── ProductResource.php        # Serializer for React Page props
│   ├── Models/
│   │   └── Product.php                    # Eloquent model (Active Record)
│   └── Services/
│       └── ProductService.php             # Domain business logic (fat service)
├── database/
│   ├── factories/
│   │   └── ProductFactory.php             # Seed data factory
│   └── migrations/
│       └── xxxx_xx_xx_xxxxxx_create_products_table.php
├── resources/
│   └── js/
│       └── Pages/
│           └── Product/                   # Inertia React Page Components
│               ├── Index.jsx              # Product Listing screen
│               ├── Create.jsx             # Product Creation Form
│               ├── Edit.jsx               # Product Editing Form
│               └── Show.jsx               # Product Detail screen
└── tests/
    └── Feature/
        └── ProductControllerTest.php      # Functional controller test checking Inertia views
```

---

## 2. Layer Templates

### 2.1 Router
Routes are declared in `routes/web.php` under the standard auth session protection layer:

```php
// routes/web.php
use App\Http\Controllers\ProductController;
use Illuminate\Support\Facades\Route;

Route::middleware(['auth'])->group(function () {
    Route::resource('products', ProductController::class);
});
```

### 2.2 Controller
Thin controllers handle HTTP parameters, invoke core services, render Inertia views, or issue redirects:

```php
// app/Http/Controllers/ProductController.php
namespace App\Http\Controllers;

use App\Http\Requests\CreateProductRequest;
use App\Http\Requests\UpdateProductRequest;
use App\Http\Requests\ListProductsRequest;
use App\Http\Resources\ProductResource;
use App\Services\ProductService;
use Illuminate\Http\RedirectResponse;
use Inertia\Inertia;
use Inertia\Response;

class ProductController extends Controller
{
    protected ProductService $service;

    public function __construct(ProductService $service)
    {
        $this->service = $service;
    }

    public function index(ListProductsRequest $request): Response
    {
        $paginated = $this->service->findAll($request->validated());
        
        return Inertia::render('Product/Index', [
            'products' => ProductResource::collection($paginated),
            'filters' => $request->only('search', 'sort_by', 'sort_order'),
        ]);
    }

    public function create(): Response
    {
        return Inertia::render('Product/Create');
    }

    public function store(CreateProductRequest $request): RedirectResponse
    {
        $product = $this->service->create($request->validated());

        return redirect()->route('products.index')
            ->with('success', 'Product created successfully.');
    }

    public function show(string $id): Response
    {
        $product = $this->service->findById($id);

        return Inertia::render('Product/Show', [
            'product' => new ProductResource($product),
        ]);
    }

    public function edit(string $id): Response
    {
        $product = $this->service->findById($id);

        return Inertia::render('Product/Edit', [
            'product' => new ProductResource($product),
        ]);
    }

    public function update(UpdateProductRequest $request, string $id): RedirectResponse
    {
        $this->service->update($id, $request->validated());

        return redirect()->route('products.index')
            ->with('success', 'Product updated successfully.');
    }

    public function destroy(string $id): RedirectResponse
    {
        $this->service->delete($id);

        return redirect()->back()
            ->with('success', 'Product deleted successfully.');
    }
}
```

### 2.3 Service Layer
All business logic, permission gates, database queries, and auditing hooks execute in Service classes:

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

### 2.5 JSON Resource serializer
Serializes resources to match JavaScript naming conventions (camelCase) passed down to React:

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
- [ ] Create Serializer Resource: `app/Http/Resources/`
- [ ] Create the domain service layer: `app/Services/`
- [ ] Create the controller: `app/Http/Controllers/`
- [ ] Register routing resource mappings inside `routes/web.php`
- [ ] Declare new permissions in database seeder matrices and run `php artisan db:seed`
- [ ] Create React Page components under `resources/js/Pages/ModuleName/` (`Index.jsx`, `Create.jsx`, `Edit.jsx`, `Show.jsx`)
- [ ] Implement feature routing coverage tests inside `tests/Feature/`
