# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AstronRPA is an enterprise-grade Robotic Process Automation (RPA) desktop application built with a **frontend-backend separation architecture**:

- **Frontend**: Vue 3 + TypeScript with Electron desktop app (in `frontend/`)
- **Backend**: Java Spring Boot microservices (in `backend/`) plus Python FastAPI services
- **Engine**: Python RPA core with 300+ pre-built automation components (in `engine/`)
- **Deployment**: Docker-based with nginx, MySQL, Redis, and multiple microservices

## Architecture & Key Directories

### Monorepo Structure
- **`frontend/`** — Vue 3 monorepo with pnpm workspaces
  - `packages/web-app/` — SaaS/web interface
  - `packages/electron-app/` — Desktop application (Electron)
  - `packages/components/` — Shared Vue component library
  - `packages/auth-app/` — Authentication service UI
  - `packages/cli/` — CLI tooling
  - `packages/shared/` — Shared utilities
  
- **`backend/`** — Microservices architecture
  - `robot-service/` — Core robot execution service (Java, Maven)
  - `ai-service/` — AI integration service (Python FastAPI)
  - `openapi-service/` — API gateway & documentation (Python FastAPI)
  - `resource-service/` — Resource management service (Java, Maven)
  - `rpa-auth/` — Authentication service (Java, Maven)
  
- **`engine/`** — RPA execution engine (Python)
  - `components/` — 300+ pre-built component packages (astronverse.*)
  - `servers/` — Engine servers and executors
  - `pyproject.toml` + `uv.lock` — Managed by UV package manager
  
- **`docker/`** — Docker Compose configuration for full deployment
- **`makefiles/`** — Multi-language CI/CD tools (TypeScript, Java, Python)

## Development Commands

### Setup & Installation
```bash
# Install frontend dependencies (pnpm required, Node.js >= 22)
cd frontend && pnpm install

# Install Python dependencies (UV required, Python 3.13.x)
cd engine && uv sync
cd backend/ai-service && uv sync
cd backend/openapi-service && uv sync

# Install Java/Maven dependencies (Java 8+, Maven)
cd backend/robot-service && mvn install
cd backend/resource-service && mvn install
cd backend/rpa-auth && mvn install
```

### Building

**Full build (desktop + engine)** — from project root on Windows:
```bash
./build.bat --python-exe "C:\Program Files\Python313\python.exe"
# Output: installer in frontend/packages/electron-app/dist/
```

**Frontend only:**
```bash
cd frontend
pnpm set-env          # Configure environment
pnpm build:web        # Build web app
pnpm build:desktop    # Build Electron desktop app
```

**Backend services** — each service has a Dockerfile:
```bash
cd backend/robot-service && mvn clean package
cd backend/ai-service && python run.py
cd backend/openapi-service && python run.py
```

### Local Development

**Frontend web app:**
```bash
cd frontend && pnpm dev:web
```

**Desktop app (Electron):**
```bash
cd frontend && pnpm dev:desktop
```

**Backend services** — each has `run.py` or can run via IDE/Maven:
```bash
cd backend/ai-service && python run.py
```

### Code Quality

**Format code:**
```bash
make fmt                    # Format all (TS, Java, Python)
make fmt-typescript         # Format frontend
make fmt-java              # Format Java backend
make fmt-python            # Format Python backend (ruff)
```

**Check code quality:**
```bash
make check                  # Check all
make check-typescript       # Frontend type checking + ESLint
make check-java            # Java checkstyle, SpotBugs, PMD
make check-python          # Python ruff format & lint checks
```

**Run tests:**
```bash
cd frontend && pnpm test       # Run vitest
cd frontend && pnpm test:ui    # Run vitest with UI
```

**Pre-commit hooks:**
```bash
make hooks-install          # Install pre-commit hooks
make hooks-uninstall        # Remove hooks
```

### Docker Deployment

```bash
cd docker
cp .env.example .env        # Create environment config
docker compose up -d         # Start all services
docker compose ps           # Check status
docker compose logs -f      # Stream logs
```

## Code Style & Patterns

### Frontend (TypeScript/Vue)
- Uses **pnpm workspaces** with monorepo structure
- ESLint config in root, applied across all packages
- Vue 3 single-file components (`.vue`)
- Tests use Vitest (`*.test.ts` or `.spec.ts` files)
- Environment setup via `pnpm set-env` (supports saas/enterprise modes)

### Backend (Java)
- Maven projects with **spotless** (Google Java Format) for formatting
- Code quality tools: **Checkstyle**, **SpotBugs**, **PMD**
- Spring Boot microservices pattern
- Each service runs independently or via Docker

### Backend (Python)
- Uses **UV** for dependency management (faster than pip)
- **Ruff** for formatting and linting
- FastAPI services with async support
- Component meta-configuration system (`meta_json.py`)

### Engine (Python)
- 300+ components under `astronverse.*` namespaces
- Component structure: each has `meta.py` + `meta.json` for auto-discovery
- Execution framework: actionlib, executor, scheduler, trigger

## Important Configuration Files

- **`build.bat`** — Windows build script; supports Python/7-Zip path customization, skip engine/frontend options
- **`Makefile`** + **`makefiles/*.mk`** — Multi-language CI/CD targets
- **`.pre-commit-config.yaml`** — Ruff formatting hook for Python
- **`frontend/package.json`** — Monorepo scripts (dev:web, build:desktop, lint, test, etc.)
- **`engine/pyproject.toml`** — RPA engine dependencies
- **`docker-compose.yml`** — Full deployment stack (nginx, MySQL, Redis, services)

## Common Workflows

### Adding a Frontend Feature
1. Work in `frontend/packages/web-app/` or appropriate subpackage
2. Run `pnpm dev:web` for development
3. Write tests in `*.test.ts` or `.spec.ts`
4. Run `pnpm test:run` before committing
5. Format with `make fmt-typescript`

### Modifying a Backend Service
1. Edit code in `backend/robot-service/` (or ai-service, etc.)
2. For Java: rebuild with `mvn clean package`
3. For Python: ensure UV environment synced with `uv sync`
4. Format with `make fmt-java` or `make fmt-python`
5. Test locally (each service can run standalone)

### Adding a Component to Engine
1. Create/update component in `engine/components/astronverse-*/`
2. Update `meta.py` in component directory
3. Run `python engine/meta_json.py` to merge meta configs
4. Install dependencies: `cd engine && uv sync`

### Deployment
- **Server**: Use Docker Compose (`docker/docker-compose.yml`)
- **Client**: Use `build.bat` to create installer executable
- **Configuration**: Edit `resources/conf.yaml` in client install directory to set server address

## Testing & Verification

- **Frontend tests**: `pnpm test` or `pnpm test:ui`
- **Type checking**: `tsc --noEmit` (run via `make check-typescript`)
- **Linting**: `eslint`, `ruff check`, Maven plugins
- **API docs**: OpenAPI spec at `backend/openapi-service/api.yaml`

## Key Dependencies

- **Node.js** ≥ 22, **pnpm** ≥ 9 (frontend)
- **Python** 3.13.x, **UV** ≥ 0.8 (engine + Python services)
- **Java** JDK 8+, **Maven** (Java services)
- **Docker** & **Docker Compose** (deployment)
- **7-Zip** (packaging client)
- **SWIG** (C/C++ integration)

## Security & Compliance

- **Pre-commit hooks** enforce ruff formatting on Python files
- **Code quality gates**: Checkstyle, SpotBugs, PMD for Java
- **Environment separation**: saas vs. enterprise deployment modes (via `pnpm set-env`)
- **Secret handling**: `.env` files for Docker; `resources/conf.yaml` for client config

## Useful Resources

- [User Guide](https://www.iflyrpa.com/docs/)
- [Deployment Guide](docker/QUICK_START.md)
- [Component Development](engine/README.md)
- [API Documentation](backend/openapi-service/api.yaml)
- [Build Guide](BUILD_GUIDE.md)
- [FAQ](FAQ.md)
