# Laravel Backend Blueprints — Architecture Blueprint

**Single Source of Truth for Laravel Back Office API Architectures.**

Laravel Backend Blueprints is an industry-grade, schema-driven blueprint repository designed to define, structure, and document Back Office Laravel APIs. It provides a set of standardized project instructions that can be synced to your local machine for use with AI coding assistants.

---

## Features at a Glance

- **Standardized Blueprints**: 22 production-tested backend architecture specifications designed specifically for Laravel 11.
- **Local Sync Engine**: Easily install or update blueprints with the interactive installer.
- **AI-Agent Ready**: Immutable guidelines structured for AI-assisted development tools (Gemini, Claude, Cursor, Copilot, etc.).
- **Docker scaffolding**: Automatically generate ready-to-use Dockerfiles, Nginx configs, and Supervisor configurations optimized for Laravel.

---

## Quick Start for Developers

Run this inside your Laravel project folder:

```bash
curl -sSL https://raw.githubusercontent.com/bochamaakram/Laravel-Backend-Blueprints/main/install.sh | bash
```

Alternatively, you can run the interactive CLI tool using `npx`:

```bash
npx laravel-backend-blueprints init
```

### Installation Steps

The installer runs an interactive wizard:

**Backend Blueprints** (pick one):
- `1` All Blueprints — Complete 22-specification suite *(recommended)*
- `2` Category-based — Choose by category (Meta, Auth, Data, Core API, DevOps, SEO/GEO)
- `3` Custom — Select individual blueprints one by one

---

## Post-Installation Usage

After installation, copy the following system prompt and send it to your AI agent (Gemini, Claude, GPT, Cursor, etc.):

```text
Before starting, read `.laravel-blueprints/schema/_overview.md` and adhere to all
architectural boundaries, code conventions, schemas, and API response rules defined
in `.laravel-blueprints/schema/`.
```

---

## What Gets Installed

```text
.laravel-blueprints/
└── schema/                        ← Laravel architecture blueprints
    ├── _overview.md
    ├── _authentication.md
    └── ... (up to 22 files)
```

---

## Generating Docker files

To generate Laravel Docker setups (Dockerfile, Docker Compose, Nginx, and Supervisord), run:

```bash
npx laravel-backend-blueprints docker
```
