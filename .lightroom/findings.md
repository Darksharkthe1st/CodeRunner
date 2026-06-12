# Findings: Darksharkthe1st/CodeRunner

## Overview

CodeRunner is a full-stack, browser-based IDE for writing, compiling, and executing code in Java, Python, and C. Users submit code through a React frontend; a Spring Boot backend runs it inside isolated Docker containers and returns stdout/stderr via an asynchronous UUID-based polling API. A LangChain4j-powered AI assistant ("Code_Helper") uses Google Gemini 2.5 Flash to debug user code and can autonomously invoke execution tools to test fixes.

The project is live at [https://code-runner-eta.vercel.app/](https://code-runner-eta.vercel.app/) (frontend on Vercel) with backend deployment on Fly.io and Oracle Cloud (per `metrics/benchmark.py` and `CaddyDeployment/`). It targets developers and learners who want LeetCode/HackerRank-style remote code execution without leaving the browser.

**Note on authorship:** All 116 commits on `main` share the email `kitturfarhan@gmail.com`, authored as either `Farhan Kittur` (104 commits) or `DarksharkThe1st` (12 commits). This is effectively a solo project by @Darksharkthe1st.

## Stack

- **Java 21** — `pom.xml` (`<java.version>21</java.version>`)
- **Spring Boot 4.0.1** — `pom.xml` (parent `spring-boot-starter-parent`)
- **Spring Web MVC (REST API)** — `src/main/java/com/cr/coderunner/controller/`
- **Spring Boot Actuator** — `pom.xml` (`spring-boot-starter-actuator`)
- **Micrometer + Prometheus** — `pom.xml` (`micrometer-registry-prometheus`), `configs/prometheus.yml`, `@Timed` in `IDEController.java`
- **LangChain4j 1.11.x** — `pom.xml`, `service/CodeHelperAssistant.java`, `service/CodeExecutionTools.java`, `service/LLMConfig.java`
- **Google Gemini 2.5 Flash** — `service/LLMConfig.java` (`modelName("gemini-2.5-flash")`)
- **Maven** — `pom.xml`, `mvnw`, `.mvn/wrapper/`
- **React 19** — `cr-frontend/package.json`
- **Vite 7** — `cr-frontend/vite.config.js`, `cr-frontend/package.json`
- **Tailwind CSS 3** — `cr-frontend/tailwind.config.js`, `cr-frontend/postcss.config.js`
- **Monaco Editor** — `cr-frontend/package.json` (`@monaco-editor/react`)
- **react-markdown + remark-gfm** — `cr-frontend/package.json`, `cr-frontend/src/components/ChatInterface.jsx`
- **Docker / Docker-in-Docker** — `Dockerfile` (`docker:24-dind`), `docker-entrypoint.sh`, `docker/Dockerfile.gcc`, `CaddyDeployment/docker-compose.yml`
- **Fly.io** — `fly.toml`, `.github/workflows/fly-deploy.yml`
- **Caddy reverse proxy** — `CaddyDeployment/Caddyfile`, `CaddyDeployment/docker-compose.yml`
- **Vercel (frontend hosting)** — `src/main/java/com/cr/coderunner/service/WebConfig.java` (CORS for `code-runner-eta.vercel.app`)
- **Jenkins** — `Jenkinsfile` (basic Maven pipeline stub)
- **Python (benchmark tooling only)** — `metrics/benchmark.py`
- **MongoDB (dependency only, not implemented)** — `pom.xml` (`spring-boot-starter-data-mongodb`); no Mongo usage in `src/`

## Architecture

```
┌─────────────────────┐     POST /submit, /check      ┌──────────────────────────────┐
│  React Frontend     │ ────────────────────────────▶ │  Spring Boot Backend         │
│  (Vite + Tailwind)  │     POST /llm/message         │  IDEController, LLMController│
│  cr-frontend/       │ ◀──────────────────────────── │  CodeExecutionService        │
└─────────────────────┘     UUID polling (500ms)      └──────────────┬───────────────┘
                                                                     │
                     ┌───────────────────────────────────────────────┤
                     │                                               │
                     ▼                                               ▼
          ┌─────────────────────┐                    ┌─────────────────────────┐
          │ 10-worker Executor  │                    │ LangChain4j Agent       │
          │ ConcurrentHashMap   │                    │ CodeHelperAssistant     │
          │ @Scheduled cleanup  │                    │ CodeExecutionTools @Tool│
          └──────────┬──────────┘                    └──────────┬──────────────┘
                     │                                            │
                     ▼                                            │ (reuses same queue)
          ┌─────────────────────┐                                 │
          │ Docker containers   │◀────────────────────────────────┘
          │ python:3.12-alpine  │
          │ eclipse-temurin:21  │
          │ coderunner-gcc      │
          └─────────────────────┘
```

**Execution flow:** Frontend submits code → `CodeExecutionService` assigns a UUID and enqueues work on a 10-thread `ExecutorService` → `CodeSubmission` writes temp files and runs `docker run` with volume mounts → frontend polls `POST /check` until status is `FINISHED` → stale executions cleaned every 30s.

**AI flow:** `ChatInterface.jsx` sends chat + code context to `POST /llm/message` → `GeminiService` delegates to `CodeHelperAssistant` (@AiService) → agent may call `CodeExecutionTools.executeCode()` (@Tool) to test code in the same execution queue → markdown response rendered via react-markdown.

**Deployment:** Production uses Docker-in-Docker (`Dockerfile`, `docker-entrypoint.sh`), with optional Caddy TLS termination (`CaddyDeployment/`) and GitHub Actions deploy to Fly.io (`.github/workflows/fly-deploy.yml`).

## User contributions (@Darksharkthe1st)

@Darksharkthe1st is the sole contributor (116 commits, one email). Commit themes span the full stack:

### Core backend & remote code execution (foundational ownership)
- Built the Spring Boot app from initial commit (`d449d0b`) through REST API, `CodeSubmission`, and Docker-based execution (`e5ab497`, `767e93a`, `bcd54c7`)
- Implemented threaded stdout/stderr readers, time limits, and container lifecycle management (`96e434d`, `42ac490`, `4c82b76`, `e712156`)
- Designed async execution queue: `CodeExecutionService` with 10-worker pool, UUID polling, `ConcurrentHashMap`, and scheduled cleanup (`0a3c494`, `62d57db`, `046281d`, `d5d9e62`)
- Merged feature branches `metering` (PR #1) and `queueing` (PR #2) for observability and queue architecture (`032e425`, `a11e664`)

### Frontend IDE (substantial UI ownership)
- Created React/Vite/Tailwind frontend (`c504728`, `5a9f3b4`, `eff2b6c`)
- Integrated Monaco editor, hacker terminal theme, execution animations, alerts (`67bd570`, `90110a5`, `f80101f`)
- Built polling client, stdin input box, draggable I/O panels (`14761e7`, `d8b934d`, `efbb127`)
- Added `ChatInterface.jsx` with multi-message chat, code/error/result context, react-markdown rendering (`c11e136`, `0dca1ef`, `a44e5f9`, `3535502`)

### AI / LLM integration (recent major feature)
- Integrated Google Gemini API (`dfee98a`, `a14c259`)
- Migrated to LangChain4j agent framework with `@AiService` and `@Tool` for autonomous code testing (`3d4fbc6`)
- Added output truncation and LLM context limits for safety (`e712156`, `3d4fbc6`)

### DevOps, deployment & observability
- Docker-in-Docker production setup (`2432e04`, `09f68bb`, `Dockerfile`, `docker-entrypoint.sh`)
- Caddy reverse-proxy deployment (`b2e2ac2`, `CaddyDeployment/`)
- Fly.io config and GitHub Actions CD (`.github/workflows/fly-deploy.yml`, `fly.toml`, `ba54064`)
- Micrometer/Prometheus metrics (`0f798cf`, `5b7d3c0`, `9b4c65f`, `configs/prometheus.yml`)
- Performance benchmark suite (`metrics/benchmark.py`, `2093e8e`)
- CORS and cross-origin config for Vercel frontend (`WebConfig.java`, `410129f`, `52cf0e2`)

### Testing
- Spring Boot integration tests for REST endpoints and code execution (`8448be8`, `8409b72`, `src/test/java/com/cr/coderunner/`)

**Most-touched files (by commit count):** `CodeSubmission.java` (29), `App.jsx` (25), `IDEController.java` (15), `ChatInterface.jsx` (10), `CodeExecutionService.java` (5), `Dockerfile` (7).

## Recruiter signals

| Signal | Confidence | Evidence paths | Triage verdict |
|--------|------------|----------------|----------------|
| React | 0.95 | `cr-frontend/package.json`, `cr-frontend/src/App.jsx`, `cr-frontend/src/components/*.jsx` | **Confirmed** |
| Spring Boot | 0.95 | `pom.xml`, `src/main/java/com/cr/coderunner/CodeRunnerApplication.java` | **Confirmed** |
| Docker / containerization | 0.95 | `Dockerfile`, `docker-entrypoint.sh`, `docker/Dockerfile.gcc`, `model/CodeSubmission.java` | **Confirmed** |
| Java | 0.95 | `pom.xml`, `src/main/java/**/*.java` (20+ files) | **Confirmed** |
| AI / LLM (LangChain4j + Gemini) | 0.90 | `service/CodeHelperAssistant.java`, `service/CodeExecutionTools.java`, `service/LLMConfig.java`, `controller/LLMController.java`, `cr-frontend/src/components/ChatInterface.jsx` | **Confirmed** |
| API design (REST) | 0.85 | `controller/IDEController.java`, `controller/LLMController.java`, `controller/ProblemController.java`, `controller/HealthController.java` | **Confirmed** |
| Observability (Prometheus/Micrometer) | 0.80 | `pom.xml`, `configs/prometheus.yml`, `IDEController.java` (`@Timed`), `CodeRunnerApplication.java` (`TimedAspect`) | **Confirmed** |
| CI/CD | 0.75 | `.github/workflows/fly-deploy.yml`, `Jenkinsfile`, `fly.toml` | **Confirmed** |
| Testing | 0.70 | `src/test/java/com/cr/coderunner/IDERequestTest.java`, `ProblemControllerTest.java`, `ProblemRequestTest.java` | **Confirmed** |
| Python (as dev language) | 0.40 | `metrics/benchmark.py` only; Python is primarily an execution target via Docker | **Rejected** (as dev stack); execution-target only |
| Concurrent / async system design | 0.90 | `service/CodeExecutionService.java`, `model/CodeExecution.java`, `cr-frontend/src/App.jsx` (polling) | **Additional** |
| Vite + Tailwind + Monaco | 0.90 | `cr-frontend/vite.config.js`, `tailwind.config.js`, `package.json` | **Additional** |
| Remote code execution (RCE) | 0.95 | `model/CodeSubmission.java`, `service/CodeExecutionTools.java`, `README.md` | **Additional** |
| Fly.io / cloud deployment | 0.80 | `fly.toml`, `.github/workflows/fly-deploy.yml`, `CaddyDeployment/` | **Additional** |
| Security (sandboxing, limits) | 0.85 | `CodeSubmission.java` (timeouts, 1MB output cap), Docker isolation, read-only AI agent design | **Additional** |
| MongoDB | 0.15 | `pom.xml` dependency only; no repository/model usage | **Rejected** (planned, not built) |

## Notes

- **Solo full-stack project** with end-to-end ownership from initial commit through production deployment — strong signal for new-grad / intern SWE roles.
- **System design highlight:** Async job queue with UUID polling is a textbook pattern (similar to LeetCode/Judge0) with concrete implementation in `CodeExecutionService.java`.
- **AI agent with tool use:** LangChain4j `@Tool` integration that reuses the production execution queue is a differentiated resume talking point (`CodeExecutionTools.java`).
- **Live production deployment:** Frontend on Vercel, backend on Fly.io/Oracle Cloud with Caddy TLS — demonstrates DevOps beyond localhost development.
- **Benchmark suite** (`metrics/benchmark.py`) measures latency, concurrency throughput, and timeout enforcement against live deployment — shows performance-minded engineering.
- **MongoDB** is listed in dependencies and README roadmap but not implemented; data is in-memory (`model/UserData.java`).
- **Commit message quality** is informal but volume (116 commits) and breadth (backend, frontend, AI, infra) demonstrate sustained iteration.
