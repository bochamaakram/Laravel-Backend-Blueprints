# 📁 Application File Structure

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-27

---

## 1. Project Root Layout

Every full-stack application following this blueprint **MUST** adhere to the following top-level directory structure. This ensures consistency across development environments, CI/CD pipelines, and shared hosting configurations like **o2switch**.

```
app_name/
├── .laravel-blueprints/     # Cloned architectural specifications (Source of Truth)
│   └── schema/              # This directory
├── app/                     # Laravel application core
│   ├── Http/                # Controllers, Request Validation, Resources
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   └── Requests/
│   ├── Models/              # Eloquent models
│   ├── Providers/           # Service providers
│   └── Services/            # Business logic services
├── bootstrap/               # Application bootstrapping (app.php configuration)
├── config/                  # Application configurations
├── database/                # Migrations, seeders, factories
├── public/                  # Compiled assets & index.php
├── resources/               # Frontend source & views
│   ├── js/                  # React source code
│   │   ├── Components/      # Shared React components
│   │   ├── Layouts/         # Page layouts
│   │   ├── Pages/           # React page routes (e.g., Product/Index.jsx)
│   │   └── app.jsx          # Inertia JS entrypoint
│   └── views/
│       └── app.blade.php    # Root HTML layout for Inertia
├── routes/                  # web.php, console.php (no api.php needed)
├── tests/                   # Pest/PHPUnit tests
├── package.json             # Frontend packages & Vite build commands
├── vite.config.js           # Vite config linking Laravel & React
├── composer.json            # PHP packages
└── artisan                  # Laravel CLI
```

---

## 2. Key Directories & Shared Hosting Mapping

### 📍 `.laravel-blueprints/schema`
Contains the immutable architectural rules for the project. The AI agent **must** read these before making any changes to the code.

### 📍 `resources/js/`
Contains the React frontend application using Inertia.js. Pages are mapped dynamically by controllers.

### 📍 `public/` & `o2switch` (cPanel) Deployment
In standard environments, `public/` serves as the entry point. On **o2switch** (cPanel shared hosting), the application root is typically stored in the user home directory (e.g., `/home/username/app_name`), and its `public/` directory is mapped/symlinked to the public directory of the domain (e.g., `/home/username/public_html` or `/home/username/subdomain.domain.com`).

Standard mapping configuration:
1. Upload the entire project directory to `/home/username/app_name`.
2. Delete the default `public_html` folder or make it a symlink:
   ```bash
   ln -s /home/username/app_name/public /home/username/public_html
   ```
3. Or, if symlinking is disabled, copy `public/*` into `public_html` and update `public_html/index.php` to point to `/home/username/app_name/bootstrap/app.php`.

---

## 3. Agent Instructions

1. **Verify Context**: Before starting any task, verify that you are working within the root folder, and distinguish between frontend React pages in `resources/js/` and Laravel backend elements.
2. **Absolute Paths**: When referencing architectural rules, always look in `.laravel-blueprints/schema/`.
3. **o2switch Checks**: Do not hardcode directory path assumptions. Always retrieve the public path dynamically using Laravel's `public_path()` helper.
4. **Consistency**: Do not create top-level directories other than those specified above without explicit user approval.

