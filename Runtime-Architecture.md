# Runtime Architecture: Ports and Services

This document describes how HealthWeave’s frontend, backend, and supporting services are wired at runtime: which ports they use, how they talk to each other, and how local vs. Docker setups differ.

## Ports and Roles

| Port  | Service        | Role                                                                 |
|-------|----------------|----------------------------------------------------------------------|
| **3000** | Frontend (Next.js) | The HealthWeave **web UI**: upload form, “Analyze Documents,” results, PDF download. You open this in the browser. |
| **4000** | Backend (Express)  | The **API server** only. No HTML UI; it exposes REST endpoints (e.g. `/api/analyze`, `/api/reports`, `/health`). The frontend calls this port; you do not “browse” the app here. |

**In short:** You use the app at **http://localhost:3000**. The backend at **http://localhost:4000** is used by the frontend when you click “Analyze Documents” or load reports; visiting port 4000 in the browser shows the raw API (e.g. `GET /` returns “Endpoint not found,” which is expected).

## Request Flow

1. **User** opens **http://localhost:3000** in the browser → **Frontend** (Next.js) serves the HealthWeave UI.
2. **User** uploads documents and clicks **Analyze Documents** → **Frontend** sends `POST /api/analyze` to the **Backend** at `http://localhost:4000` (or whatever `NEXT_PUBLIC_API_URL` is set to).
3. **Backend** stores files (e.g. S3/LocalStack), runs AI analysis (Bedrock or Ollama), writes the report (e.g. DynamoDB), and returns the result to the frontend.
4. **Frontend** shows the analysis and offers PDF download (which again calls the backend on port 4000).

So: **3000 = UI**, **4000 = API**; the frontend is the only thing you “see,” and it uses the backend under the hood.

## Local Development (No Docker)

- **Frontend:** Run from the repo (e.g. `cd frontend && npm run dev`). Listens on **3000**.
- **Backend:** Run from the repo (e.g. `cd backend && npm run dev`). Listens on **4000**.
- **Ollama (optional):** Run on the host (`ollama serve`). Backend uses `http://localhost:11434` for local-only analysis.
- **LocalStack (optional):** If you use AWS emulation, run it separately (e.g. Docker) and set `AWS_ENDPOINT` so the backend points to it.

The frontend must be configured to call the backend: typically `NEXT_PUBLIC_API_URL=http://localhost:4000` so that API requests go to your local backend.

## Docker Compose (LocalStack + Backend)

The repo provides:

- **docker-compose.yml** – Defines **LocalStack** (S3, DynamoDB, etc.) for local AWS emulation.
- **docker-compose.override.yml** – Adds a **backend** service that runs the HealthWeave API inside a container and points to Ollama on the host (sidecar pattern).

When you run `docker-compose up -d` (or `docker-compose up`):

- **LocalStack** runs in a container (e.g. port 4566 for the gateway).
- **Backend** runs in a container with port **4000:4000** mapped to the host. It uses:
  - **AWS_ENDPOINT=http://localstack:4566** for S3/DynamoDB (inside the Docker network).
  - **OLLAMA_BASE_URL=http://host.docker.internal:11434** so the container talks to **Ollama on your Mac** (GPU-accelerated); the container does not run the model itself.

The **frontend is not in Docker** in this setup. You still run it on the host (`npm run dev` in `frontend/`). It talks to the backend at **http://localhost:4000**, which is the backend container’s published port.

## Sidecar Pattern (Ollama on Host)

- **Ollama** runs on the **host** (e.g. `ollama serve`). It uses the machine’s GPU (e.g. Metal on Mac).
- **Backend** runs in **Docker**. It sends inference requests to the host via **http://host.docker.internal:11434**.
- Docker on macOS does not pass the GPU into containers, so running Ollama on the host is the supported way to get GPU-accelerated local inference while the API runs in a container.

See [Configuration – AI Mode and Local LLM](Configuration#ai-mode-and-local-llm) for `OLLAMA_BASE_URL` and sidecar deployment details.

## Summary Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│  Browser                                                         │
│  http://localhost:3000  →  Frontend (Next.js) [port 3000]       │
│       │                         │                                │
│       │                         │ HTTP (e.g. POST /api/analyze)  │
│       │                         ▼                                │
│       │                  Backend (Express) [port 4000]           │
│       │                         │                                │
│       │         ┌───────────────┼───────────────┐                │
│       │         ▼               ▼               ▼                │
│       │    LocalStack       Ollama (host)   DynamoDB/S3          │
│       │    (optional)       :11434           (LocalStack or AWS)  │
└─────────────────────────────────────────────────────────────────┘
```

## Related Documentation

- [Architecture](Architecture) – High-level system and component design
- [Configuration](Configuration) – Env vars, AI mode, and local LLM
- [Local-First Architecture](HealthWeave-Local-First-Architecture) – Strategic direction for client-sovereign and local inference
