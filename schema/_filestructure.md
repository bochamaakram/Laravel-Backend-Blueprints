# 📁 Application File Structure

> **Status:** Source of Truth  
> **Last Updated:** 2026-07-16

---

## 1. Project Root Layout

Every full-stack application following this blueprint **MUST** adhere to the following top-level directory structure. This ensures consistency across development environments, CI/CD pipelines, and shared hosting configurations like **o2switch**.

```
app_name/
├── .backend-blueprints/     # Cloned architectural specifications (Source of Truth)
│   └── schema/              # This directory
├── backend/                 # Laravel 11 API (PHP)
│   ├── app/                 # Application Core
│   │   ├── Http/            # Controllers, Request Validation, Resources
│   │   ├── Models/          # Eloquent models
│   │   ├── Providers/       # Service providers
│   │   └── Services/        # Business logic services
│   ├── bootstrap/           # Bootstrapping (app.php configuration)
│   ├── config/              # Application configurations
│   ├── database/            # Migrations, seeders, factories
│   ├── public/              # Document root (symlinked/copied to public_html on o2switch)
│   ├── routes/              # api.php, web.php
│   ├── tests/               # Pest/PHPUnit tests
│   ├── composer.json
│   └── artisan
├── frontend/                # React / Next.js / Mobile Application
└── docker-compose.yml       # Orchestrates local development
```

---

## 2. Key Directories & Shared Hosting Mapping

### 📍 `.backend-blueprints/schema`
Contains the immutable architectural rules for the project. The AI agent **must** read these before making any changes to the code.

### 📍 `backend/`
The core API. All logic within this directory must follow the patterns defined in `_modules.md`, `_error_handling.md`, and other schema files.

### 📍 `backend/public/` & `o2switch` (cPanel) Deployment
In standard environments, `public/` serves as the entry point. On **o2switch** (cPanel shared hosting), the application root is typically stored in the user home directory (e.g., `/home/username/app_name/backend`), and its `public/` directory is mapped/symlinked to the public directory of the domain (e.g., `/home/username/public_html` or `/home/username/subdomain.domain.com`).

Standard mapping configuration:
1. Upload the entire `backend` directory to `/home/username/backend`.
2. Delete the default `public_html` folder or make it a symlink:
   ```bash
   ln -s /home/username/backend/public /home/username/public_html
   ```
3. Or, if symlinking is disabled, copy `backend/public/*` into `public_html` and update `public_html/index.php` to point to `/home/username/backend/bootstrap/app.php`.

---

## 3. Agent Instructions

1. **Verify Context**: Before starting any task, verify that you are working within the correct sub-directory (`backend` or `frontend`).
2. **Absolute Paths**: When referencing architectural rules, always look in `.backend-blueprints/schema/`.
3. **o2switch Checks**: Do not hardcode directory path assumptions. Always retrieve the public path dynamically using Laravel's `public_path()` helper.
4. **Consistency**: Do not create top-level directories other than those specified above without explicit user approval.
