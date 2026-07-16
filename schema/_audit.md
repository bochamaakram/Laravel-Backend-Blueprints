# 📝 Audit Trail System

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Purpose

Every **create**, **update**, and **delete** operation on a domain entity is automatically captured and logged to the `audit_logs` database table. In Laravel, this is handled transparently using Eloquent model lifecycle events or a reusable **HasAuditTrail** trait, ensuring that no manual calls are needed in the controller or service layer.

---

## 2. Database Model

Refer to [`_database.md`](./_database.md) for the migration structure. The corresponding model is defined as:

```php
// app/Models/AuditLog.php
namespace App\Models;

use Illuminate\Database\Eloquent\Concerns\HasUuids;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class AuditLog extends Model
{
    use HasUuids;

    protected $fillable = [
        'action',
        'resource',
        'resource_id',
        'actor_id',
        'old_data',
        'new_data',
        'ip',
        'user_agent',
    ];

    protected $casts = [
        'old_data' => 'array',
        'new_data' => 'array',
    ];

    public function actor(): BelongsTo
    {
        return $this->belongsTo(User::class, 'actor_id');
    }
}
```

---

## 3. HasAuditTrail Trait Implementation

By appending this trait to any Eloquent model, all changes will be recorded in the database automatically:

```php
// app/Models/Traits/HasAuditTrail.php
namespace App\Models\Traits;

use App\Models\AuditLog;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\Auth;

trait HasAuditTrail
{
    public static function bootHasAuditTrail(): void
    {
        static::created(function (Model $model) {
            self::logAudit('create', $model, null, $model->getAttributes());
        });

        static::updated(function (Model $model) {
            $old = array_intersect_key($model->getRawOriginal(), $model->getDirty());
            $new = $model->getDirty();
            self::logAudit('update', $model, $old, $new);
        });

        static::deleted(function (Model $model) {
            self::logAudit('delete', $model, $model->getAttributes(), null);
        });
    }

    protected static function logAudit(string $action, Model $model, ?array $old, ?array $new): void
    {
        // Suppress auditing during console commands if no authenticated user exists (optional)
        $actorId = Auth::check() ? Auth::id() : null;

        AuditLog::create([
            'action' => $action,
            'resource' => strtolower(class_basename($model)),
            'resource_id' => $model->getKey(),
            'actor_id' => $actorId,
            'old_data' => $old ? self::sanitizeAuditData($old) : null,
            'new_data' => $new ? self::sanitizeAuditData($new) : null,
            'ip' => request()->ip(),
            'user_agent' => request()->userAgent(),
        ]);
    }

    protected static function sanitizeAuditData(array $data): array
    {
        $sensitiveFields = ['password', 'remember_token', 'token', 'access_token', 'secret'];
        
        foreach ($sensitiveFields as $field) {
            if (array_key_exists($field, $data)) {
                $data[$field] = '[REDACTED]';
            }
        }

        return $data;
    }
}
```

---

## 4. Usage in Models

Simply declare the trait on any model requiring audit trails:

```php
// app/Models/Product.php
namespace App\Models;

use App\Models\Traits\HasAuditTrail;
use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    use HasAuditTrail; // Audits changes automatically
    
    // ...
}
```

---

## 5. Audit Query Endpoint

| Method | Path | Auth | Permission |
|--------|------|------|------------|
| `GET` | `/api/v1/audit-logs` | Bearer | `audit:read` |

The endpoint returns dynamic lists of logs, filtering by `resource`, `resource_id`, `actor_id`, and `action`.

---

## 6. Rules

1. Audit logging runs automatically inside the model layer utilizing model traits/events. **Never** write direct log creation statements in Controllers or Services unless creating specific system logs.
2. All input arrays must be processed by `sanitizeAuditData` before db write to prevent password or secrets exposure.
3. Audit records are **append-only**. Update and delete database access to `audit_logs` must be blocked at database privileges levels.
4. Reading access to `audit_logs` is restricted to `SuperAdmin` and `Admin` roles.
