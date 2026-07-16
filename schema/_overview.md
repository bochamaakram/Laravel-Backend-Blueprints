# 📐 Back Office — Architecture Overview

> **Status:** Source of Truth  
> **Stack:** Laravel (PHP) · Eloquent ORM · MySQL · Laravel Sanctum  
> **Last Updated:** 2026-07-16

---

## 1. Purpose

This directory (`/schema/`) is the **single, authoritative blueprint** for every layer of the Back Office API. Any code-generation agent, developer, or CI pipeline **MUST** treat these files as immutable specifications unless a human maintainer explicitly revises them.

---

## 2. Design Principles

| # | Principle | Rationale |
|---|-----------|-----------|
| 1 | **Schema-First** | Database models, request validations, and resources are derived from these docs — never ad-hoc. |
| 2 | **Separation of Concerns** | Routes → Form Requests → Controllers → Services → Eloquent Models. No layer may skip another. |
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
| [`_authentication.md`](./_authentication.md) | Auth | Laravel Sanctum integration, token generation, API route protection |
| [`_authorization.md`](./_authorization.md) | Auth | RBAC model, permissions matrix, Gates/Policies implementation (Spatie Permission) |
| [`_middleware.md`](./_middleware.md) | Core | Global & route-level middleware stack (`bootstrap/app.php` registration) |
| [`_error_handling.md`](./_error_handling.md) | Core | Exception rendering, exception mapping, standard response envelope |
| [`_database.md`](./_database.md) | Data | Laravel migrations, Eloquent schema models, seeding strategy |
| [`_validation.md`](./_validation.md) | Core | Request validation with Laravel Form Request classes |
| [`_api_response.md`](./_api_response.md) | Core | Standardized API response envelope (Controller Traits & API Resources) |
| [`_logging.md`](./_logging.md) | Ops | Monolog structured logging, request context tracing (`requestId`) |
| [`_testing.md`](./_testing.md) | QA | Testing strategy (Pest/PHPUnit), factories, database resetting |
| [`_deployment.md`](./_deployment.md) | Ops | Docker local setup, o2switch cPanel Shared Hosting deployment, optimizations |
| [`_modules.md`](./_modules.md) | Feature | Module generation pattern & CRUD scaffold (Controllers, Services, Models) |
| [`_audit.md`](./_audit.md) | Core | Audit trail system & change-tracking via Eloquent observers |
| [`_pagination.md`](./_pagination.md) | Core | Offset & cursor pagination response contract in Laravel |
| [`_file_upload.md`](./_file_upload.md) | Feature | Storage facade upload handling, disk layout, & magic-bytes MIME validation |
| [`_rate_limiting.md`](./_rate_limiting.md) | Security | Cache-backed Rate Limiting & throttle middleware configuration |
| [`_security.md`](./_security.md) | Security | CORS config, CSRF exemptions, SQL injection prevention, SSRF protection |

---

## 4. High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│              CLIENT (SPA / Mobile / Postman)            │
│           Uses Sanctum token in Authorization header    │
└──────────────────────┬──────────────────────────────────┘
                       │  HTTPS (Authorization: Bearer <sanctum-token>)
┌──────────────────────▼──────────────────────────────────┐
│             Web Server (Apache/Nginx on o2switch)        │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│                   Laravel Application                   │
│  ┌───────────────────────────────────────────────────┐  │
│  │  Global Middleware Stack (bootstrap/app.php)      │  │
│  │  ┌─────────┐ ┌────────┐ ┌─────────────┐ ┌──────┐  │  │
│  │  │Cors     │ │Trust   │ │Trim/Convert │ │ReqId │  │  │
│  │  │         │ │Proxies │ │EmptyStrings │ │      │  │  │
│  │  └─────────┘ └────────┘ └─────────────┘ └──────┘  │  │
│  └───────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────┐  │
│  │  Router Layer (routes/api.php)                    │  │
│  │  /api/v1/users     → UserController               │  │
│  │  /api/v1/roles     → RoleController               │  │
│  │  /api/v1/...       → ModuleController             │  │
│  └──────────────────────┬────────────────────────────┘  │
│  ┌──────────────────────▼────────────────────────────┐  │
│  │  Form Request (Validation & Authorization check)  │  │
│  └──────────────────────┬────────────────────────────┘  │
│  ┌──────────────────────▼────────────────────────────┐  │
│  │  Controller Layer (thin — delegates to service)   │  │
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
  ├─ 1. Global Middleware (TrustProxies, HandleCors, PreventRequestsDuringMaintenance, ValidatePostSize, TrimStrings, ConvertEmptyStringsToNull)
  ├─ 2. Request ID Injection (custom middleware — injects unique correlation ID)
  ├─ 3. Global Rate Limiter (throttle:api)
  ├─ 4. Request Logger (correlation ID injected into log context)
  ├─ 5. Route Matching
  ├─ 6. Auth Guard (auth:sanctum — rejects unauthenticated)
  ├─ 7. Permission Guard (RBAC check via Spatie middleware/policies)
  ├─ 8. Form Request Validation (automatically validates input, throws ValidationException on failure)
  ├─ 9. Controller (resolves dependency → call service method)
  ├─ 10. Service (executes business rules → interacts with Eloquent Models)
  ├─ 11. Eloquent Models (interact with MySQL database)
  ├─ 12. Audit Logger (Eloquent observers detect created/updated/deleted events and log changes)
  ├─ 13. API Response Builder (Controller trait or JsonResource formats output to standard envelope)
  │
  └─▶ Response
```

---

## 6. Agent Instructions

> **IMPORTANT — Read Before Generating Code**

1. **Always read the relevant schema file** before writing or modifying any code in the corresponding domain.
2. **Never deviate** from the patterns specified here unless the user explicitly overrides them.
3. When creating a new module, follow the exact MVC/Service scaffold defined in [`_modules.md`](./_modules.md).
4. When registering middleware, place it in the order defined in [`_middleware.md`](./_middleware.md).
5. All controller JSON responses **must** use the formatting trait defined in [`_api_response.md`](./_api_response.md).
6. All database schema alterations **must** be expressed as standard Laravel migration files. Raw database adjustments are strictly prohibited.
7. Environment variables **must** be defined in `config/` files before use, as detailed in [`_environment.md`](./_environment.md). **Never** call `env()` directly outside of configuration files.
8. Every route **must** have validation (Form Requests), auth (Sanctum), and permission guards unless annotated `@public`.
9. **Authentication is handled by Laravel Sanctum** — never implement custom JWT handling logic.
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
