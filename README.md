# Knowledge Base IA — Engineering Showcase

> [!NOTE]
> **Private Source · Non-Commercial Portfolio Project** — Developed independently in personal time on personal hardware. To protect the codebase, the full source repository is kept **private**. This public showcase summarizes the architecture, engineering trade-offs, security model, and automated testing strategy. A live demo and technical code walkthrough are available on request during interviews.

A self-hosted, on-premise Retrieval-Augmented Generation (RAG) knowledge base platform built around local LLM inference, fail-closed access control, zero external runtime dependencies, and strict CI quality gates.

## At a Glance

| Dimension | Details |
|---|---|
| **Architecture** | Self-hosted, on-premise RAG platform (`kb-api` control plane + `kb-frontend` SPA + sibling RAG engine) |
| **Backend** | Python 3.12 · FastAPI · async SQLAlchemy 2 · PostgreSQL 16 · MinIO · Flyway (`V1`–`V19`) |
| **Frontend** | Vanilla JavaScript ES modules (zero build step, zero CDN) · Strict `script-src 'self'` CSP |
| **Backend Testing** | **642+ pytest tests** across SQLite and PostgreSQL 16 (**90.2% coverage gate on PostgreSQL**) |
| **Frontend Testing** | **701 Vitest tests** on `jsdom` (**99.9% lines · 95.2% branches · 99.4% functions**) |
| **Security** | JWT + `bcrypt` · TOTP MFA + recovery codes · RBAC + restricted categories · 90-day audit retention |
| **Observability** | Optional Prometheus + Grafana profile bound strictly to `127.0.0.1` |

## System Architecture

```mermaid
flowchart LR
    Browser["Browser (Vanilla JS SPA)"] --> Caddy["Caddy (TLS, CSP, Static Assets)"]
    Caddy --> KBAPI["kb-api (FastAPI: Auth, RBAC, MFA, Versioning)"]
    KBAPI --> ChatbotAPI["chatbot-api (RAG & Ingestion Service)"]
    ChatbotAPI --> Ollama["Ollama (Local LLMs)"]
    ChatbotAPI --> ChromaDB["ChromaDB (Vectors)"]
    KBAPI --> Postgres["PostgreSQL 16 (2 DBs)"]
    ChatbotAPI --> Postgres
    KBAPI --> MinIO["MinIO (Document Versions)"]
    Monitoring["Prometheus & Grafana (127.0.0.1 only)"] -.-> KBAPI
```

| Service | Responsibility |
|---|---|
| **Caddy** | Reverse proxy, automatic TLS, strict CSP headers, and static asset serving |
| **kb-api** | Authentication, TOTP MFA, active sessions, users, categories, RBAC, document versioning, audit trail, notifications, and SSE proxy |
| **kb-frontend** | Bilingual (IT/EN) zero-build SPA with dark/light theme, setup wizard, streaming chat UI, and admin panels |
| **chatbot-api** | Separate multi-tenant RAG microservice (see [chatbot-showcase](https://github.com/antocasts/chatbot-showcase)) |
| **Ollama / ChromaDB / PostgreSQL 16 / MinIO** | Fully local inference, vector search, relational persistence, and S3-compatible version archival |

## Key Engineering Design Decisions

### 1. Fail-Closed Restricted Categories
The platform implements `Admin`, `Editor`, and `Viewer` roles alongside **restricted categories** with explicit per-user access grants. A single access rule is enforced across every surface:
- **Restriction wins**: a document assigned to both an open and a restricted category remains hidden from users who only hold the open category.
- **Pre-retrieval exclusion**: restricted documents are filtered out *before* vector retrieval, so the LLM never reads or summarizes unauthorized content.
- **Defense in depth**: sources are re-filtered on SSE streaming outputs, the notification feed, and weekly email digests so document filenames never leak.
- **Enumeration prevention**: denied document and category lookups return **404 instead of 403** so callers cannot probe whether an ID exists.

### 2. Append-Only Document Versioning
Re-uploading a file with the same name replaces the active document while preserving full auditability:
- Outgoing revisions are archived to **MinIO** before replacement.
- **Restore** appends the selected revision as a new version rather than rewriting history, keeping intermediate states auditable.
- Concurrent uploads of the same filename are rejected with a conflict error instead of creating duplicates.
- In-place re-indexing preserves document IDs so categories and historical conversation citations remain valid.

### 3. TOTP MFA with Replay Protection & Lockout Safety
- Built on `pyotp` with pure-SVG QR code generation (avoiding heavy imaging dependencies such as Pillow).
- Generates **8 hashed single-use recovery codes** displayed only once at enrollment.
- Stores the last accepted TOTP time step per user to prevent code replay attacks.
- Enabling mandatory MFA for Admins/Editors guides unenrolled users through setup at sign-in rather than locking them out, and the platform blocks deleting or demoting the **last active Admin**.

### 4. Zero-Build, Zero-CDN Frontend & Automated CSP Gate
- The SPA runs directly as static files with no bundler and no external runtime network calls (fonts, `marked`, and `DOMPurify` are vendored locally).
- Enforces `script-src 'self'` without `'unsafe-inline'`.
- CI runs automated static checks for JS syntax (`node --check`), forbids inline event handlers (`on*`), and rejects external `http(s)://` resources in `index.html`.

### 5. Dual-Engine CI Testing (SQLite + PostgreSQL 16)
- Because SQLite and PostgreSQL differ on foreign keys, `CHECK` constraints, and partial indexes, the backend suite runs against **both engines** in CI.
- Coverage is measured with `concurrency = greenlet` and gated at **90% strictly on PostgreSQL 16**, alongside pinned `ruff` linting and strict `npm ci` + Vitest coverage gates for the frontend.

## Security & Privacy Boundaries

- **Offline-by-default runtime**: AI inference, vector retrieval, and browser assets stay inside the local network.
- **Network isolation**: Only Caddy exposes external ports; databases, vector store, object storage, and inference services remain on internal Docker networks. Monitoring (`Grafana` / `Prometheus`) binds strictly to `127.0.0.1`.
- **Outgoing mail transparency**: When SMTP notifications are enabled, document names and conversation titles pass through the configured relay; the UI explicitly warns when a public mail provider is detected.
- **GDPR boundary**: Self-hosting eliminates third-party AI data transfers, while data-subject export, erasure workflows, and consent management remain organizational responsibilities.

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.12, FastAPI, SQLAlchemy 2 (async), asyncpg, Pydantic Settings, httpx, bcrypt, python-jose, pyotp, qrcode, aiosmtplib, minio, prometheus-client |
| **Frontend** | Vanilla JavaScript (ES modules), CSS custom properties, locally vendored DOMPurify & Marked |
| **Data & Infra** | PostgreSQL 16, Flyway, ChromaDB, MinIO, Ollama, Caddy 2, Docker Compose, GitLab CI/CD |
| **Observability** | Prometheus, Grafana |
| **Testing & Quality** | pytest, pytest-asyncio, pytest-cov, aiosqlite, ruff, Vitest, jsdom (`@vitest/coverage-v8`) |

## Screenshots & Demo

Screenshots and a short walkthrough GIF can be added under [`docs/screenshots/`](docs/screenshots/README.md).

## Companion Showcase

- **[chatbot-showcase](https://github.com/antocasts/chatbot-showcase)** — The underlying multi-tenant RAG microservice, admin panel, and embeddable chat widget.

## Code Walkthrough & License

The full source code is intentionally kept **private**. If you are evaluating this project for a technical role or engineering collaboration, feel free to reach out via GitHub for a live demo and code walkthrough.

Documentation, diagrams, and media in this showcase repository are protected under **All Rights Reserved** — see [LICENSE](LICENSE).

---

Author: **Antonio Castaldo**
