# Hands-On Walkthrough

This guide walks through Deployr's core features end to end: deploying a repository, watching live sandbox logs, visiting preview and production URLs, performing instant rollbacks, cancelling builds, and deleting deployments.

---

## Prerequisites

1. Start all services and confirm they are healthy:
   ```bash
   docker compose up -d
   ```
2. Copy your `API_KEY` from `.env`:
   ```bash
   grep API_KEY .env | cut -d '=' -f2 | pbcopy
   ```
3. Open [`http://localhost:5173`](http://localhost:5173) in your browser.

---

## Step 1: Authenticate & Submit a Deployment

1. Paste your `API_KEY` into the **API Key** input in the top-right bar and click **Refresh**.
2. In **Deploy New Repository**, enter:
   ```text
   https://github.com/octocat/Spoon-Knife
   ```
3. Click **Deploy**.

---

## Step 2: Watch Real-Time Sandbox Logs

The dashboard opens the **Build Console** view and streams Server-Sent Events (SSE) directly from Redis Streams as the isolated build container executes:

```text
[builder] Deployr Container Sandbox Entrypoint started.
[builder] Cloning repository: https://github.com/octocat/Spoon-Knife
[builder] Cloned commit: d0dd1f61b33d64e29d8bc1372a94ef6a2fee76a9
[builder] Detected framework: static (output: .)
[builder] Build completed successfully. Staged artifacts in /build/output.
```

Once uploaded to MinIO and recorded in PostgreSQL, the status badge transitions from `BUILDING` to `DEPLOYED`.

---

## Step 3: Open Preview & Production Releases

- Click **Preview URL ↗** to open `http://<deploymentId>.localhost:8080`, which is permanently pinned to that build.
- Click **Production Release ↗** to open `http://<projectId>.localhost:8080`, which tracks the project's active deployment pointer.

---

## Step 4: Instant Zero-Downtime Rollback

1. Click **← Back to All Deployments** to return to the deployments table.
2. Click **Rollback** next to an earlier successful deployment for the same project.
3. The confirmation banner (`Project prj_... rolled back to deployment d-...`) appears immediately. Switching `projects.current_deployment_id` in PostgreSQL takes milliseconds with no rebuild required.

---

## Step 5: Cancel & Delete Deployments

- **Cancel an active build**: Submit a larger repository (for example, `https://github.com/facebook/react`) and click **Cancel**. The worker terminates the build container immediately (`docker kill`), marks the deployment `CANCELLED`, and logs exit code `130`.
- **Delete a finished deployment**: Click **Delete** on any completed, failed, or cancelled deployment to remove its S3 assets, Redis log stream, and database row (if it was the active production release, the project automatically points to the previous successful release or clears gracefully).
