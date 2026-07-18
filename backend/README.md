# Brand Fidelity AI — API

Production-grade **Node.js + TypeScript** REST API.

---

## Tech stack

| Tool              | Role                                  |
| ----------------- | ------------------------------------- |
| Node.js (LTS)     | Runtime (`25.1.0` via `.nvmrc`)       |
| Express           | HTTP framework                        |
| TypeScript        | Type safety                           |
| Zod               | Runtime validation + typed env config |
| Pino              | Structured JSON logging               |
| Jest + ts-jest    | Unit and integration tests            |
| tsup              | Fast TypeScript build (esbuild)       |
| ESLint + Prettier | Linting and formatting                |
| Docker            | Multi-stage container image           |

---

## Folder layout

```
brand-fidelity-ai/
├── src/
│   ├── server.ts                       # Entrypoint — starts HTTP server
│   ├── app.ts                          # Express app factory
│   ├── config/                         # Typed env config (Zod, BFI_* prefix)
│   ├── api/
│   │   ├── controllers/
│   │   │   ├── home.controller.ts      # GET /api/v1/
│   │   │   └── health.controller.ts    # GET /api/v1/health
│   │   ├── middleware/
│   │   │   ├── error.middleware.ts     # Global error handler
│   │   │   ├── not-found.middleware.ts # 404 catch-all
│   │   │   ├── request-logger.middleware.ts
│   │   │   └── validate.middleware.ts  # Zod request validation
│   │   └── routes/
│   │       ├── index.ts                # Mounts all routers under /api/v1
│   │       ├── home.routes.ts
│   │       └── health.routes.ts
│   ├── services/                       # Business logic layer
│   ├── domain/                         # Core domain types and interfaces
│   ├── infra/
│   │   └── db/                         # Database / queue layer
│   ├── types/                          # Shared TypeScript types
│   └── utils/
│       ├── http-error.ts               # Typed HTTP error class
│       └── logger.ts                   # Pino logger instance
├── tests/
│   ├── unit/                           # Pure unit tests
│   ├── integration/                    # Supertest against Express app
│   └── e2e/                            # Live server / staging tests
├── dist/                               # Compiled output (gitignored)
├── .env.example                        # Environment variable template
├── .nvmrc                              # Node LTS pin (lts/*)
├── .eslintrc.json
├── .prettierrc
├── Dockerfile                          # Multi-stage build (deps/builder/runtime)
├── docker-compose.yaml
├── jest.config.js
├── Makefile
├── package.json
├── tsconfig.json
├── tsconfig.test.json
└── tsup.config.ts
```

---

## Quick start

**Prerequisites:** [nvm](https://github.com/nvm-sh/nvm), Node.js LTS, npm

```bash
# 1. Use the correct Node version
nvm install   # installs lts/* if not present
nvm use

# 2. Install dependencies
npm install

# 3. Configure environment
cp .env.example .env

# 4. Start dev server (hot reload)
npm run dev
```

API available at `http://localhost:3000`

---

## Endpoints

| Method | Path             | Description                         |
| ------ | ---------------- | ----------------------------------- |
| `GET`  | `/api/v1/`       | API info (name, version, docs link) |
| `GET`  | `/api/v1/health` | Health check                        |

---

## Environment variables

All variables use the `BFI_` prefix. Copy `.env.example` to `.env`:

| Variable        | Default       | Description                           |
| --------------- | ------------- | ------------------------------------- |
| `BFI_NODE_ENV`  | `development` | `development` / `test` / `production` |
| `BFI_PORT`      | `3000`        | HTTP port                             |
| `BFI_HOST`      | `0.0.0.0`     | Bind address                          |
| `BFI_LOG_LEVEL` | `info`        | Pino log level                        |

---

## Commands

```bash
make dev           # Start dev server with hot reload (tsx watch)
make build         # Compile TypeScript → dist/
make start         # Run compiled dist/server.js
make test          # Run Jest test suites
make lint          # ESLint + Prettier check
make type-check    # tsc --noEmit (no output files)
make docker-build  # Build Docker image locally
make docker-up     # Start stack via Docker Compose
make docker-down   # Stop Docker Compose stack
```

Or use npm scripts directly:

```bash
npm run dev
npm test
npm run test:coverage
npm run build
```

---

## Docker

Build and run the container:

```bash
# Build image
docker build -t brand-fidelity-api:local .

# Run container
docker run -p 3000:3000 --env-file .env brand-fidelity-api:local

# Or via Compose
docker compose up --build
```

---

## Contributing

1. Branch from `main`
2. Run `npm run type-check && npm run lint && npm test` before pushing
3. CI (GitHub Actions) runs the same checks on every PR
