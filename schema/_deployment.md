# 🚀 Deployment & Infrastructure

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Local Development (Docker Container)

For local development or generic container environments, use a multi-stage Docker configuration:

### 1.1 Dockerfile
```dockerfile
# ── Build Stage ──
FROM composer:2.6 AS builder
WORKDIR /app
COPY composer*.json ./
RUN composer install --no-dev --no-scripts --no-autoloader --ignore-platform-reqs
COPY . .
RUN composer dump-autoload --optimize --no-dev --classmap-authoritative

# ── Production Runtime Stage ──
FROM php:8.2-fpm-alpine AS production
WORKDIR /var/www/html

# Install system dependencies
RUN apk add --no-path nginx supervisor curl libpng-dev libzip-dev zip unzip mysql-client

# Install PHP extensions
RUN docker-php-ext-install pdo_mysql gd zip bcmath opcache

# Copy application files
COPY --from=builder /app /var/www/html

# Set directory permissions
RUN chown -R www-data:www-data /var/www/html/storage /var/www/html/bootstrap/cache

# Copy server configurations
COPY docker/nginx.conf /etc/nginx/nginx.conf
COPY docker/supervisord.conf /etc/supervisord.conf

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD curl -f http://localhost/api/health || exit 1

CMD ["/usr/bin/supervisord", "-c", "/etc/supervisord.conf"]
```

---

## 2. Production Hosting: o2switch (cPanel Shared Hosting)

For production deployment on **o2switch**, we configure the environment to work with Apache, cPanel tools, and shared file permissions.

### 2.1 File Directory Layout
To secure your application, **NEVER** upload the entire project inside `public_html`. Upload files as follows:
- Place the core code (except `public/`) in a folder named `backend` in the user home directory (e.g. `/home/username/app_name/backend`).
- Place the public assets and `index.php` directly inside the primary domain folder (e.g. `/home/username/public_html`).

### 2.2 Symlink Configuration
Create a symbolic link from the public folder to `public_html` via SSH:
```bash
# Log in via SSH on o2switch
ln -s /home/username/app_name/backend/public /home/username/public_html
```

If symlinking is disabled by the hosting server:
1. Copy the contents of `/backend/public` directly into `/public_html`.
2. Open `/public_html/index.php` and modify the paths pointing to autoload and app bootstrap files:
   ```php
   require __DIR__.'/../app_name/backend/vendor/autoload.php';
   $app = require_once __DIR__.'/../app_name/backend/bootstrap/app.php';
   ```

### 2.3 Apache Configuration (`.htaccess`)
Ensure `.htaccess` handles redirection and enforces HTTPS:

```apache
<IfModule mod_rewrite.c>
    <IfModule mod_negotiation.c>
        Options -MultiViews -Indexes
    </IfModule>

    RewriteEngine On

    # Force HTTPS
    RewriteCond %{HTTPS} off
    RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

    # Handle Authorization Header in Shared Hosting Apache
    RewriteCond %{HTTP:Authorization} .
    RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]

    # Redirect Trailing Slashes If Not A Folder...
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_URI} (.+)/$
    RewriteRule ^ %1 [L,R=301]

    # Send Requests To Front Controller...
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^ index.php [L]
</IfModule>
```

### 2.4 Command Line Optimizations on o2switch (via SSH)
Every time changes are deployed on o2switch, run the following cache optimization commands:

```bash
# 1. Install dependencies without dev tools
composer install --no-dev --optimize-autoloader

# 2. Run migrations
php artisan migrate --force

# 3. Cache configurations and routes (speeds up execution by 50x)
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### 2.5 Cron Jobs (Task Scheduler)
In cPanel under "Cron Jobs", add a cron entry running every minute to execute Laravel's task scheduler:

```cron
* * * * * cd /home/username/app_name/backend && php -d register_argc_argv=On artisan schedule:run >> /dev/null 2>&1
```

### 2.6 Queue Worker in Shared Hosting
Since shared hosting doesn't support Supervisor daemon workers directly, configure a cron job to process queues incrementally or run a worker using database driver:

```cron
# Run every 5 minutes to consume pending database queue items
*/5 * * * * cd /home/username/app_name/backend && php artisan queue:work --stop-when-empty >> /dev/null 2>&1
```

---

## 3. Health Check Endpoint

Define a public, database-aware route `/api/health` that returns standard API structures:

```php
// routes/api.php
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Route;

Route::get('/health', function () {
    try {
        DB::connection()->getPdo();
        $dbStatus = 'connected';
    } catch (\Exception $e) {
        $dbStatus = 'disconnected';
    }

    return response()->json([
        'status' => 'ok',
        'database' => $dbStatus,
        'uptime' => round(microtime(true) - $_SERVER['REQUEST_TIME_FLOAT']),
        'timestamp' => now()->toIso8601String(),
    ]);
});
```

---

## 4. Rules

1. **Never** upload `.env` configuration files to shared git repositories.
2. In production hosting, always check `APP_DEBUG=false` in `.env`.
3. In o2switch, configure the PHP CLI version to match the web server version (PHP 8.2+).
4. Run caching optimizations (`config:cache`, `route:cache`) in the deploy pipelines before launching updates.
5. In shared hosting, set directory permissions to `755` for directories and `644` for files. Never use `777` permissions.
