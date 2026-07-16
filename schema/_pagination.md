# 📄 Pagination

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Strategy

| Aspect | Decision |
|--------|----------|
| Default Method | **Offset-based** (page + limit) using Laravel's `$query->paginate()` for low-volume collections |
| Large Datasets | **Cursor-based** using Laravel's `$query->cursorPaginate()` to prevent database performance degradation |
| Max Page Size | `100` items |
| Default Page Size | `20` items |

---

## 2. Query Parameters

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `page` | `integer` | `1` | Current page number (1-indexed, offset-only) |
| `limit` | `integer` | `20` | Max items returned in batch (capped at 100) |
| `sort_by` | `string` | `created_at` | Database column sorting key |
| `sort_order`| `string` | `desc` | Direction (`asc` or `desc`) |
| `search` | `string` | — | Text search parameters |

---

## 3. Response Format

All paginated responses return formatted data wrapping list items inside the standard envelope:

```json
{
  "success": true,
  "data": [],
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

*Note: For cursor-based pagination, the `total` and `totalPages` are omitted, and `nextCursor` / `prevCursor` are provided in the pagination block.*

---

## 4. Query Implementation

Eloquent automatically executes count queries alongside data queries:

```php
// Inside Service layer
public function getPaginatedProducts(array $filters): LengthAwarePaginator
{
    $limit = $filters['limit'] ?? 20;
    $sortBy = $filters['sort_by'] ?? 'created_at';
    $sortOrder = $filters['sort_order'] ?? 'desc';

    return Product::query()
        ->when(!empty($filters['search']), function ($query) use ($filters) {
            $query->where('name', 'like', "%{$filters['search']}%");
        })
        ->orderBy($sortBy, $sortOrder)
        ->paginate($limit);
}
```

---

## 5. Validation Rules

Validate parameters inside the Form Request class:

```php
// app/Http/Requests/ListProductsRequest.php
public function rules(): array
{
    return [
        'page' => 'nullable|integer|min:1',
        'limit' => 'nullable|integer|min:1|max:100',
        'sort_by' => 'nullable|string|in:created_at,name,price',
        'sort_order' => 'nullable|string|in:asc,desc',
        'search' => 'nullable|string|max:100',
    ];
}
```

---

## 6. Rules

1. Capping limit size: **never** let a client fetch more than 100 entries per request. Always validate `limit` parameters inside the Form Request class.
2. Return complete pagination statistics: clients must receive `totalPages`, `hasNext`, and `hasPrev` to control UI layouts.
3. Default sort priority is `created_at desc` (newest first).
4. Use cursor-based pagination for tables containing more than 100k rows (e.g. audit logs or chat history). Deep offset queries (e.g., page 50000) scan large indexes, inducing database locks and degrading o2switch MySQL query slots.
