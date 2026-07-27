# 🔒 Security

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-27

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

## 2. CORS (Cross-Origin Resource Sharing)

In an Inertia monolith application, CORS is largely irrelevant because the React frontend assets and backend controller endpoints are hosted on the **same origin** (same domain and port). Consequently, cross-origin restrictions do not block navigation or data synchronization.

If auxiliary API routes are introduced, CORS policies should be explicitly configured inside `config/cors.php` following tight origin mappings (never use wildcards `*` in production environments).

---

## 3. CSRF (Cross-Site Request Forgery) Protection

Since the frontend is stateful (session cookies authenticate users), CSRF protection is **mandatory** for every state-mutating request (POST, PUT, PATCH, DELETE).

### CSRF Protocol Flow:
1. When the initial Inertia page template loads, Laravel writes an encrypted CSRF token to an encrypted cookie (`XSRF-TOKEN`).
2. Inertia's underlying network client (Axios) automatically reads this cookie and appends it as the `X-XSRF-TOKEN` header on all mutative requests.
3. Laravel's `VerifyCsrfToken` middleware checks the request header against the active session token. If they do not match, an HTTP 419 Page Expired response is returned.

---

## 4. Input Sanitization & SQL Injection Prevention

### 4.1 SQL Injection
- Laravel's **Eloquent ORM** and **Query Builder** utilize PDO parameter binding for all queries automatically.
- **Never** inject unescaped parameters directly into raw SQL expressions (e.g., `whereRaw`). Always use bindings:
  ```php
  // ❌ FORBIDDEN (Vulnerable to SQL Injection)
  User::whereRaw("first_name = '{$request->name}'")->get();

  // ✅ APPROVED (Safe parameterized bindings)
  User::whereRaw("first_name = ?", [$request->name])->get();
  ```

### 4.2 XSS Protection
- Validate all incoming string payloads using Form Requests.
- For rich-text fields, pass inputs through a HTML Purifier library (e.g., `mews/purifier`) before saving to the database.

---

## 5. Server-Side Request Forgery (SSRF) Prevention

Before making outgoing HTTP requests (via Laravel's `Http` client or `Guzzle`), validate that URLs do not point to internal or private IP address allocations (e.g. `127.0.0.1`, local loops, or metadata URLs `169.254.169.254`):

```php
// app/Helpers/UrlSecurity.php
namespace App\Helpers;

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

## 6. Dependency Security (Composer & NPM Audit)

Ensure dependency checks run as part of the integration pipeline:

```bash
# Audit installed php packages against known vulnerabilities
composer audit

# Audit frontend packages
npm audit
```

---

## 7. Rules

1. **Never** disable CSRF protection middleware (`VerifyCsrfToken` / `ValidateCsrfToken`) for mutative routes.
2. Disable SQL errors printing in production (set `APP_DEBUG=false` in o2switch `.env`).
3. Hash passwords using `Hash::make()` — do not write custom hashing algorithms.
4. Outgoing requests to unknown external URLs must pass through `UrlSecurity::validateOutboundUrl()`.
5. Run both `composer audit` and `npm audit` checks in CI/CD before launching updates.
