# 🔒 Security

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Security Headers

Security headers are set using a custom global middleware (e.g., `SecureHeadersMiddleware`) or configured at the web server level (Apache `.htaccess` on o2switch):

| Header | Value | Purpose |
|--------|-------|---------|
| `X-Content-Type-Options` | `nosniff` | Prevent MIME-sniffing |
| `X-Frame-Options` | `DENY` | Prevent clickjacking attacks |
| `X-XSS-Protection` | `0` | Disables legacy XSS filters (rely on CSP) |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Force HTTPS connections |
| `Content-Security-Policy` | Restrictive directives | Prevent XSS and code injections |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Manage referrer headers |

---

## 2. CORS Configuration

CORS policies are defined inside `config/cors.php` and managed natively in the HTTP routing kernel:

```php
// config/cors.php
return [
    'paths' => ['api/*', 'sanctum/csrf-cookie'],
    'allowed_methods' => ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
    'allowed_origins' => explode(',', env('CORS_ALLOWED_ORIGINS', 'http://localhost:3000')),
    'allowed_origins_patterns' => [],
    'allowed_headers' => ['Content-Type', 'X-Requested-With', 'Authorization', 'X-Request-Id'],
    'exposed_headers' => ['X-Request-Id', 'X-RateLimit-Limit', 'X-RateLimit-Remaining'],
    'max_age' => 86400, // 24-hour preflight cache
    'supports_credentials' => true,
];
```

---

## 3. Input Sanitization & SQL Injection Prevention

### 3.1 SQL Injection
- Laravel's **Eloquent ORM** and **Query Builder** utilize PDO parameter binding for all queries automatically.
- **Never** inject unescaped parameters directly into raw SQL expressions (e.g., `whereRaw`). Always use bindings:
  ```php
  // ❌ FORBIDDEN (Vulnerable to SQL Injection)
  User::whereRaw("first_name = '{$request->name}'")->get();

  // ✅ APPROVED (Safe parameterized bindings)
  User::whereRaw("first_name = ?", [$request->name])->get();
  ```

### 3.2 XSS Protection
- Validate all incoming string payloads using Form Requests.
- For rich-text fields, pass inputs through a HTML Purifier library (e.g., `mews/purifier`) before saving to database.

---

## 4. Authentication Security

- Use Laravel's **Hash** facade (Bcrypt / Argon2) to hash passwords on registration and checks on login:
  ```php
  $hashedPassword = Hash::make($plainPassword);
  ```
- **Never** write plain-text passwords to the database.
- Configure token expirations in `config/sanctum.php`.
- Force HTTPS connection limits for auth routing in shared hosting.

---

## 5. Server-Side Request Forgery (SSRF) Prevention

Before making outgoing HTTP requests (via Laravel's `Http` client or `Guzzle`), validate that URLs do not point to internal or private IP address allocations (e.g. `127.0.0.1`, local loops, or metadata URLs `169.254.169.254`):

```php
// app/Helpers/UrlSecurity.php
namespace App\Helpers;

use App\Exceptions\AppException;

class UrlSecurity
{
    public static function validateOutboundUrl(string $url): string
    {
        $parsed = parse_url($url);
        if (!$parsed || !isset($parsed['host'])) {
            throw new \InvalidArgumentException("Invalid URL structure");
        }

        $ip = gethostbyname($parsed['host']);
        
        // Private IP filter range matches
        $isPrivate = filter_var(
            $ip,
            FILTER_VALIDATE_IP,
            FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE
        ) === false;

        if ($isPrivate || $ip === '127.0.0.1' || $ip === '0.0.0.0') {
            throw new \Exception("Access to local/private IP ranges is prohibited.");
        }

        return $url;
    }
}
```

---

## 6. Dependency Security (Composer Audit)

Ensure dependency checks run as part of the integration pipeline:

```bash
# Audits installed php packages against known vulnerabilities
composer audit
```

---

## 7. Rules

1. **Never** disable CORS or set `allowed_origins => ['*']` in production configurations.
2. Disable SQL errors printing in production (set `APP_DEBUG=false` in o2switch `.env`).
3. Hash passwords using `Hash::make()` — do not write custom hashing algorithms.
4. Outgoing requests to unknown external URLs must pass through `UrlSecurity::validateOutboundUrl()`.
5. Run `composer audit` checks in CI/CD before launching updates.
