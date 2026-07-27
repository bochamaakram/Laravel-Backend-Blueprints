# 📄 Pagination

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-27

---

## 1. Strategy

| Aspect | Decision |
|--------|----------|
| Default Method | **Offset-based** (page + limit) using Laravel's `$query->paginate()` for low-volume collections |
| Large Datasets | **Cursor-based** using Laravel's `$query->cursorPaginate()` to prevent database performance degradation |
| Max Page Size | `100` items |
| Default Page Size | `20` items |

---

## 2. Response Prop Structure

In an Inertia monolithic architecture, controllers pass the paginator instance directly as a prop (optionally wrapping it in an API Resource Collection). 

The React page component receives the pagination metadata natively:

```json
{
  "products": {
    "data": [
      { "id": "uuid-1", "name": "Product A" }
    ],
    "links": [
      { "url": null, "label": "&laquo; Previous", "active": false },
      { "url": "http://localhost/products?page=1", "label": "1", "active": true },
      { "url": "http://localhost/products?page=2", "label": "2", "active": false },
      { "url": "http://localhost/products?page=2", "label": "Next &raquo;", "active": false }
    ],
    "current_page": 1,
    "last_page": 2,
    "per_page": 20,
    "total": 35
  }
}
```

*Note: For cursor-based pagination, the `total` and `last_page` fields are omitted, and `next_page_url` / `prev_page_url` are utilized to navigate.*

---

## 3. Query Implementation

Eloquent automatically executes count queries alongside data queries inside the Service layer:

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

## 4. Frontend React Pagination Component

To ensure smooth, single-page transitions without full page reloads, the React frontend must render pagination links using Inertia's dynamic `<Link>` component:

```jsx
// resources/js/Components/Pagination.jsx
import React from 'react';
import { Link } from '@inertiajs/react';

export default function Pagination({ links }) {
    if (links.length <= 3) return null; // Hide pagination if only "Prev" and "Next" exist

    return (
        <div className="flex flex-wrap items-center gap-1 mt-4">
            {links.map((link, index) => (
                <Link
                    key={index}
                    href={link.url || '#'}
                    className={`px-3 py-1 text-sm border rounded transition-colors duration-150
                        ${link.active ? 'bg-blue-600 border-blue-600 text-white' : 'bg-white hover:bg-gray-100 text-gray-700'}
                        ${!link.url ? 'text-gray-300 pointer-events-none' : ''}
                    `}
                    dangerouslySetInnerHTML={{ __html: link.label }}
                />
            ))}
        </div>
    );
}
```

---

## 5. Rules

1. Capping limit size: **never** let a client fetch more than 100 entries per request. Always validate `limit` parameters inside the Form Request class.
2. Default sort priority is `created_at desc` (newest first).
3. **Inertia Links Only**: Frontend navigation elements must utilize `@inertiajs/react` `<Link>` components to maintain SPA state behavior.
4. Use cursor-based pagination for tables containing more than 100k rows (e.g. audit logs) to prevent MySQL scan locks on shared hosting environments.
