# Deployr

A self-hosted static site deployment platform (Vercel/Netlify-style) built with TypeScript, Fastify, BullMQ, Redis, PostgreSQL, and MinIO (S3-compatible).

Paste a public GitHub repository URL, watch live build logs stream in real time, and get immutable preview URLs plus zero-downtime production releases and instant rollbacks.

<!-- Demo GIF Placeholder: record your own GIF using docs/DEMO.md, save to docs/assets/demo.gif, and uncomment below -->
<!-- ![Deployr Demo](docs/assets/demo.gif) -->

---

## How It Works

```mermaid
flowchart LR
    Dev["Developer (UI / CLI)"] -->|"1. Submit GitHub URL"| API["API (:3000)"]
    API -->|"2. Validate & Enqueue"| Queue[("Redis / BullMQ")]
    Queue -->|"3. Dequeue Job"| Worker["Worker"]
    Worker -->|"4. Run Isolated Build"| Sandbox["Docker Sandbox (non-root, 512MB)"]
    Sandbox -.->|"Live Logs (SSE)"| Queue
    Worker -->|"5. Upload Build Assets"| S3[("MinIO S3")]
    Worker -->|"6. Update Release Pointer"| DB[("PostgreSQL")]
    Visitor["Visitor Browser"] -->|"Preview or Production URL"| Router["Edge Router (:8080)"]
    Router -->|"Lookup Release"| DB
    Router -->|"Serve Files"| S3
```

1. **Submit a GitHub Repo** — Trigger a build via the web dashboard or `POST /deployments` (protected by `API_KEY` and strict SSRF validation).
2. **Isolated Sandbox Build** — A BullMQ worker spawns an ephemeral, non-root Docker container with a read-only root filesystem, 512 MB RAM cap, 1 vCPU limit, 100 PID limit, and dropped Linux capabilities (`CapDrop: ALL`). See [SECURITY.md](SECURITY.md) for the full threat model.
3. **Live Log Streaming** — Container `stdout`/`stderr` is redacted for common secret patterns and streamed over Server-Sent Events (`SSE`) via Redis Streams with `Last-Event-ID` reconnection support.
4. **Edge Serving & Instant Rollback** — Built static files (`Vite`, `CRA`, or plain `HTML`) are uploaded to MinIO S3 storage. Every successful build gets:
   - **Preview URL**: `http://<deploymentId>.localhost:8080` (immutable per build)
   - **Production URL**: `http://<projectId>.localhost:8080` (atomic pointer switch with instant rollback)

---

## Services & Packages

| Package                              | Port   | Responsibility                                                                                                                            |
| ------------------------------------ | ------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| [`apps/web`](apps/web)               | `5173` | React 18 + Tailwind dashboard for deploying repos, streaming logs, cancelling builds, rolling back releases, and deleting old deployments |
| [`apps/api`](apps/api)               | `3000` | Fastify REST API with constant-time `x-api-key` auth, rate limiting, BullMQ job producer, and SSE log streaming                           |
| [`apps/worker`](apps/worker)         | —      | BullMQ consumer orchestrating isolated Docker builds, tar extraction, S3 uploads, crash recovery, and cancellation                        |
| [`apps/router`](apps/router)         | `8080` | Wildcard subdomain proxy serving static assets from MinIO with LRU caching, SPA fallback, and path traversal checks                       |
| [`packages/shared`](packages/shared) | —      | Shared config, Zod schemas, state machine (`assertTransition`), Drizzle ORM migrations, Redis/S3 clients, and validation                  |

For system diagrams and internal workflows, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## Quickstart

### Prerequisites

- **Docker & Docker Compose**
- **Node.js 20+** and **pnpm 9+**
- **`openssl`** CLI (for generating the API key)

### Fresh Clone Setup

```bash
# 1. Clone the repository
git clone https://github.com/prajexec/Deployr.git && cd Deployr

# 2. Create your .env file
cp .env.example .env

# 3. Generate and save a required API key
export API_KEY=$(openssl rand -hex 32)
sed -i '' "s|^API_KEY=.*|API_KEY=${API_KEY}|" .env   # macOS / BSD
# sed -i "s|^API_KEY=.*|API_KEY=${API_KEY}|" .env    # Linux

# 4. Install workspace dependencies
pnpm install

# 5. Build and start all services
docker compose up -d --build
```

`docker compose up -d --build` builds all services and the sandbox builder image (`deployr-builder:latest`). On startup, the worker automatically creates the isolated bridge network (`deployr-build-net`) before running any builds.

> [!TIP]
> **Dashboard Login**: Open [`http://localhost:5173`](http://localhost:5173), paste your `API_KEY` into the top-right **API Key** input (saved automatically in browser local storage), and click **Refresh**. You can print your current key anytime with `grep API_KEY .env`.

---

## Usage

### Option 1: Web Dashboard (`http://localhost:5173`)

1. Enter your `API_KEY` in the top bar.
2. Paste a public GitHub repository URL (for example, `https://github.com/octocat/Spoon-Knife`) and click **Deploy**.
3. Watch live logs stream in the build console until the status turns **Deployed**.
4. Open **Preview URL ↗** for that specific build or **Production Release ↗** for the project's live URL.
5. Use **Cancel**, **Rollback**, or **Delete** directly from the deployments list or detail page.

### Option 2: REST API (`http://localhost:3000`)

```bash
# 1. Trigger a deployment
curl -s -X POST http://localhost:3000/deployments \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{"repoUrl": "https://github.com/octocat/Spoon-Knife"}'
# -> {"id":"d-...","status":"queued","projectId":"prj_...","repoUrl":"..."}

# 2. Stream live build logs (SSE)
curl -N http://localhost:3000/deployments/<deploymentId>/logs

# 3. Visit the deployed site via the edge router
curl -H "Host: <deploymentId>.localhost:8080" http://127.0.0.1:8080/index.html   # Preview
curl -H "Host: <projectId>.localhost:8080" http://127.0.0.1:8080/index.html      # Production

# 4. Instant rollback to an earlier deployment
curl -s -X POST http://localhost:3000/projects/<projectId>/rollback \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{"targetDeploymentId": "<earlierDeploymentId>"}'

# 5. Cancel an in-progress build
curl -s -X POST http://localhost:3000/deployments/<deploymentId>/cancel \
  -H "x-api-key: $API_KEY"

# 6. Permanently delete a finished deployment (S3 assets, Redis logs, and DB record)
curl -s -X DELETE http://localhost:3000/deployments/<deploymentId> \
  -H "x-api-key: $API_KEY"
```

---

## Running Tests

All published ports in `docker-compose.yml` (`3000`, `8080`, `5173`) and `docker-compose.dev.yml` (`5432`, `6379`, `9000/9001`) bind exclusively to `127.0.0.1` so local services are never exposed to your LAN.

```bash
# Unit tests (no Docker dependencies required)
pnpm test

# Integration tests (uses dev overlay to expose Postgres, Redis, and MinIO to localhost)
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
pnpm test:integration
```

---

## Documentation

| Document                                     | Description                                                                        |
| -------------------------------------------- | ---------------------------------------------------------------------------------- |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System diagrams, service breakdown, and end-to-end request lifecycles              |
| [SECURITY.md](SECURITY.md)                   | Sandbox constraints, network isolation, SSRF defense, and honest known limitations |
| [docs/DECISIONS.md](docs/DECISIONS.md)       | Architectural Decision Records (ADRs) explaining key engineering choices           |
| [docs/INTERVIEW.md](docs/INTERVIEW.md)       | Deep-dive walkthrough, trade-offs, bug post-mortems, and Q&A                       |
| [docs/DEMO.md](docs/DEMO.md)                 | DIY recording script (with timestamps) to capture your own demo GIF                |
