# 🔐 Environment Variables & Configuration

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Configuration Strategy

- All application parameters are loaded from environment variables in `.env` into files in the `config/` directory.
- **Access Constraint**: **Never access `env()` directly outside config files**. Laravel clears direct environment readings when configs are compiled (`php artisan config:cache`). Always fetch settings using the `config('file.key')` syntax.
- Required variables are verified during the boot process of `AppServiceProvider.php` to crash the application early if misconfigured in production (e.g. on o2switch).

---

## 2. Variable Registry

### 2.1 Core Application (`config/app.php`)

| Variable | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `APP_ENV` | `string` | ✅ | `production` | `local` \| `testing` \| `production` |
| `APP_DEBUG` | `boolean` | ✅ | `false` | Enable/Disable detailed debug prints |
| `APP_KEY` | `string` | ✅ | — | 32-char encryption key |
| `APP_URL` | `string` | ✅ | — | App URL (e.g., `https://domain.com`) |

### 2.2 MySQL Database (`config/database.php`)

| Variable | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `DB_CONNECTION` | `string` | ✅ | `mysql` | Set connection driver to `mysql` |
| `DB_HOST` | `string` | ✅ | `127.0.0.1` | MySQL server host |
| `DB_PORT` | `integer` | ✅ | `3306` | MySQL port |
| `DB_DATABASE` | `string` | ✅ | — | DB database schema name |
| `DB_USERNAME` | `string` | ✅ | — | Database connection username |
| `DB_PASSWORD` | `string` | ✅ | — | Database connection password |

### 2.3 CORS (`config/cors.php`)

| Variable | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `CORS_ALLOWED_ORIGINS` | `string` | ❌ | `*` | Comma-separated allowed client origins |

### 2.4 Cache & Rate Limiting (`config/cache.php`)

| Variable | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `CACHE_STORE` | `string` | ❌ | `file` | Cache driver (use `file` or `database` on o2switch) |

---

## 3. Configuration Boot Validation

Verify configuration integrity during Laravel's bootstrap phase:

```php
// app/Providers/AppServiceProvider.php
namespace App\Providers;

use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        $this->validateEnvironment();
    }

    protected function validateEnvironment(): void
    {
        // Enforce required settings
        $requiredConfigs = [
            'app.key' => 'APP_KEY is missing. Generate using php artisan key:generate',
            'app.url' => 'APP_URL is not set.',
            'database.connections.mysql.database' => 'DB_DATABASE is not configured.',
        ];

        foreach ($requiredConfigs as $configKey => $errorMessage) {
            if (empty(config($configKey))) {
                throw new \RuntimeException("❌ Environment configuration error: {$errorMessage}");
            }
        }
    }
}
```

---

## 4. `.env.example`

```bash
# Application Configuration
APP_NAME=LaravelBackOffice
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost

LOG_CHANNEL=daily
LOG_LEVEL=debug

# MySQL Configuration
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=backoffice
DB_USERNAME=root
DB_PASSWORD=secret

# Cache / Sessions
CACHE_STORE=file
QUEUE_CONNECTION=sync
SESSION_DRIVER=file

# CORS Settings
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3001
```

---

## 5. Rules

1. **Never** commit the `.env` file to git repositories. Maintain the latest configuration keys in `.env.example`.
2. **Never** use `env()` inside controllers, services, or models. Retrieve configurations strictly using the `config('key')` helper.
3. Every new configuration key **must** be written in `.env.example` and its corresponding default value loaded in the matching file inside `config/`.
4. Validate crucial variables in `AppServiceProvider.php` to prevent runtime failures in o2switch production setups.
