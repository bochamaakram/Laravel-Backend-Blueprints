# 📐 Back Office — Architecture Overview

> **Status:** Source of Truth  
> **Stack:** Laravel (PHP) · Eloquent ORM · MySQL · Inertia.js · React  
> **Last Updated:** 2026-07-27

---

## 1. Purpose

This directory (`/schema/`) is the **single, authoritative blueprint** for every layer of the Back Office monorepo. Any code-generation agent, developer, or CI pipeline **MUST** treat these files as immutable specifications unless a human maintainer explicitly revises them.

---

## 2. Design Principles

| # | Principle | Rationale |
|---|-----------|-----------|
| 1 | **Schema-First** | Database models, request validations, and view components are derived from these docs — never ad-hoc. |
| 2 | **Separation of Concerns** | Routes → Form Requests → Controllers → Services → Eloquent Models → Inertia Props. No layer may skip another. |
| 3 | **Fail-Safe Defaults** | Every endpoint is authenticated & authorized unless explicitly marked `@public`. |
| 4 | **Idempotent Mutations** | PUT/PATCH operations produce the same result regardless of how many times they run. |
| 5 | **Auditable** | Every write operation produces an audit-trail entry automatically (via Eloquent Observers). |
| 6 | **Zero-Trust Validation** | Input is validated at the request entry-point (Form Requests) before hitting the Controller. |

---

## 3. Schema File Index

| File | Domain | Description |
|------|--------|-------------|
| [`_overview.md`](./_overview.md) | Meta | This file — architecture overview & file index |
| [`_filestructure.md`](./_filestructure.md) | Meta | Standardized high-level project file structure (Laravel 11 monorepo layout) |
| [`_conventions.md`](./_conventions.md) | Meta | Naming, coding style (PSR-12), namespace, folder conventions |
| [`_environment.md`](./_environment.md) | Config | Environment variables & configuration management (config files only) |
| [`_authentication.md`](./_authentication.md) | Auth | Laravel Session Authentication, login/logout redirects, and sharing authentication state |
| [`_authorization.md`](./_authorization.md) | Auth | RBAC model, permissions matrix, Gates/Policies implementation (Spatie Permission) |
| [`_middleware.md`](./_middleware.md) | Core | Global & route-level middleware stack (`bootstrap/app.php` registration) |
| [`_error_handling.md`](./_error_handling.md) | Core | Exception rendering, exception mapping, Inertia error views |
| [`_database.md`](./_database.md) | Data | Laravel migrations, Eloquent schema models, seeding strategy |
| [`_validation.md`](./_validation.md) | Core | Request validation with Laravel Form Request classes and Inertia error sharing |
| [`_inertia_response.md`](./_inertia_response.md) | Core | Standardized Inertia response envelope (Inertia::render, props standard, redirects, flash data) |
| [`_logging.md`](./_logging.md) | Ops | Monolog structured logging, request context tracing (`requestId`) |
| [`_testing.md`](./_testing.md) | QA | Testing strategy (Pest/PHPUnit), factories, database resetting |
| [`_deployment.md`](./_deployment.md) | Ops | Docker local setup, o2switch cPanel Shared Hosting deployment, optimizations |
| [`_modules.md`](./_modules.md) | Feature | Module generation pattern & CRUD scaffold (Controllers, Services, Models) |
| [`_audit.md`](./_audit.md) | Core | Audit trail system & change-tracking via Eloquent observers |
| [`_pagination.md`](./_pagination.md) | Core | Paginator state sharing in Inertia props |
| [`_file_upload.md`](./_file_upload.md) | Feature | Storage facade upload handling, disk layout, & magic-bytes MIME validation |
| [`_rate_limiting.md`](./_rate_limiting.md) | Security | Cache-backed Rate Limiting & throttle middleware configuration |
| [`_security.md`](./_security.md) | Security | CSRF validation, SQL injection prevention, SSRF protection |

---

## 4. High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                CLIENT (React Frontend)                  │
│        Communicates via Inertia.js (Axios/XSRF)         │
└──────────────────────┬──────────────────────────────────┘
                       │  HTTPS (Session Cookie + CSRF Header)
┌──────────────────────▼──────────────────────────────────┐
│             Web Server (Apache/Nginx on o2switch)        │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│             Laravel Application & Monolith              │
│  ┌───────────────────────────────────────────────────┐  │
│  │  Web Middleware Group (bootstrap/app.php)         │  │
│  │  ┌─────────┐ ┌────────┐ ┌─────────────┐ ┌──────┐  │  │
│  │  │Start    │ │Verify  │ │ShareInertia │ │ReqId │  │  │
│  │  │Session  │ │CSRF    │ │Data         │ │      │  │  │
│  │  └─────────┘ └────────┘ └─────────────┘ └──────┘  │  │
│  └───────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────┐  │
│  │  Router Layer (routes/web.php)                    │  │
│  │  /products         → ProductController            │  │
│  │  /users            → UserController               │  │
│  └──────────────────────┬────────────────────────────┘  │
│  ┌──────────────────────▼────────────────────────────┐  │
│  │  Form Request (Validation & Authorization check)  │  │
│  └──────────────────────┬────────────────────────────┘  │
│  │  Validation Failures redirect back with session   │  │
│  └──────────────────────┬────────────────────────────┘  │
│  ┌──────────────────────▼────────────────────────────┐  │
│  │  Controller Layer (thin — calls Service)          │  │
│  └──────────────────────┬────────────────────────────┘  │
│  ┌──────────────────────▼────────────────────────────┐  │
│  │  Service Layer (business logic, transactions)     │  │
│  └──────────────────────┬────────────────────────────┘  │
│  ┌──────────────────────▼────────────────────────────┐  │
│  │  Eloquent Models (Active Record, access database) │  │
│  └──────────────────────┬────────────────────────────┘  │
│  ┌──────────────────────▼────────────────────────────┐  │
│  │  MySQL Database                                   │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

---

## 5. Request Lifecycle

```
Request
  │
  ├─ 1. Global Middleware (TrustProxies, PreventRequestsDuringMaintenance, ValidatePostSize, TrimStrings, ConvertEmptyStringsToNull)
  ├─ 2. Request ID Injection (custom middleware — injects unique correlation ID)
  ├─ 3. Web Middleware Group:
  │    ├─ StartSession (manages user state)
  │    ├─ ShareErrorsFromSession (injects validation errors)
  │    ├─ VerifyCsrfToken (authenticates stateful mutation headers)
  │    └─ HandleInertiaRequests (shares auth user & flash props globally)
  ├─ 4. Request Logger
  ├─ 5. Route Matching (routes/web.php)
  ├─ 6. Web Auth Guard (auth middleware — redirects to /login if unauthenticated)
  ├─ 7. Permission Guard (RBAC check via Spatie middleware/policies)
  ├─ 8. Form Request Validation (intercepts input, redirects back with session errors on failure)
  ├─ 9. Controller (calls service method → receives return values)
  ├─ 10. Service (executes business rules → interacts with Eloquent Models)
  ├─ 11. Eloquent Models (interact with MySQL database)
  ├─ 12. Audit Logger (Eloquent observers detect created/updated/deleted events and log changes)
  ├─ 13. Inertia Response Renderer (Renders Inertia view with props, or redirects with session flashes)
  │
  └─▶ Response (Inertia page payload or HTML page shell)
```

---

## 6. Agent Instructions

> **IMPORTANT — Read Before Generating Code**

1. **Always read the relevant schema file** before writing or modifying any code in the corresponding domain.
2. **Never deviate** from the patterns specified here unless the user explicitly overrides them.
3. When creating a new module, follow the exact MVC/Service scaffold defined in [`_modules.md`](./_modules.md).
4. When registering middleware, place it in the order defined in [`_middleware.md`](./_middleware.md).
5. All controllers rendering pages **must** return an Inertia response, and mutations **must** redirect back or to another route, following the standards defined in [`_inertia_response.md`](./_inertia_response.md).
6. All database schema alterations **must** be expressed as standard Laravel migration files. Raw database adjustments are strictly prohibited.
7. Environment variables **must** be defined in `config/` files before use, as detailed in [`_environment.md`](./_environment.md). **Never** call `env()` directly outside of configuration files.
8. Every route **must** have validation (Form Requests), auth (Web session), and permission guards unless annotated `@public`.
9. **Authentication is handled by standard Laravel Session Auth (Web guard)** — never use stateful tokens or custom JWT handling logic.
10. **Post-Task Completion**: After finishing the requested task, the agent MUST run the test suite and verify that the configurations cache correctly for production compatibility on o2switch.

---

## 7. Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2026-05-13 | Architect | Initial schema creation |
| 1.1.0 | 2026-05-13 | Architect | Migrated auth from in-house JWT to Clerk |
| 1.2.0 | 2026-05-15 | Architect | Added mandatory Docker image creation after task completion |
| 1.3.0 | 2026-05-15 | Architect | Added _filestructure.md and updated directory references |
| 2.0.0 | 2026-07-16 | Developer | Re-architected entire suite to target Laravel / MySQL / Sanctum stack, optimized for o2switch shared hosting |
| 3.0.0 | 2026-07-27 | Antigravity | Re-architected to use Inertia.js and React monorepo stack, replacing REST APIs and Sanctum tokens |
