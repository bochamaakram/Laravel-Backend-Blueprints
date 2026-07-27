# Laravel & Inertia.js (React) Backend Blueprints

**Standardized Architecture Blueprints for Modern Monolith Web Applications.**

This repository contains 22 production-tested architectural specifications for Laravel 11 and Inertia.js (React). It serves as an immutable **Source of Truth** to ensure clean coding patterns, session authentication, CSRF-safe mutations, and structured frontend-backend interactions. 

Syncing these blueprints into your project helps maintain consistency across teams and guides AI coding assistants (Gemini, Claude, Cursor, Copilot) to generate code that strictly conforms to your established standards.

---

## Key Features

- **Modern Monolith Stack**: Laravel 11 (PHP), Eloquent ORM, MySQL, and Inertia.js with React.
- **Inertia Response Contracts**: Clear definitions for page renderings, lazy properties, and redirects via session flash data.
- **Session Authentication**: Native stateful cookie authentication (Web guard) replacing Bearer tokens.
- **CSRF Protection**: Stateful request verification on all mutations (Axios + XSRF cookies).
- **Validation Propagation**: Automated form redirect-back validation rules mapped directly to React props.
- **AI-Agent Ready**: Integrated instructions formatted for prompt injection into AI code builders.

---

## Quick Start for Developers

Run the installer inside your unified Laravel project directory to sync blueprints:

```bash
curl -sSL https://raw.githubusercontent.com/bochamaakram/Laravel-Backend-Blueprints/main/install.sh | bash
```

Alternatively, initialize through `npx`:

```bash
npx laravel-backend-blueprints init
```

### Feeding Blueprints to AI Agents

Once installed, include this system prompt in your AI agent context to enforce consistency:

```text
Before generating or modifying code, read `.laravel-blueprints/schema/_overview.md` and adhere to all 
architectural boundaries, controller/view standards, security constraints, and naming conventions defined 
in `.laravel-blueprints/schema/`.
```
