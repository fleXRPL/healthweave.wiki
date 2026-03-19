# Local LLM Deployment

HealthWeave can run entirely without cloud services — no AWS account, no API keys, no data leaving your machine. This guide covers everything needed to deploy the backend using Docker with Ollama running locally as the AI inference engine.

> **This is not the same as the [Local-First Architecture](HealthWeave-Local-First-Architecture)** (the iOS/on-device strategic direction). This page covers running the existing Node.js/Express backend stack locally using Docker and Ollama in place of AWS Bedrock.

---

## How It Works: The Sidecar Pattern

The local deployment uses a **sidecar pattern**: Ollama runs directly on your host machine (using the host GPU/Metal), while the HealthWeave backend runs inside a Docker container. The container reaches Ollama over the Docker-to-host bridge.

```
┌─────────────────────────────────────────────────────┐
│  Host Machine                                        │
│                                                      │
│  ┌──────────────────────────────────────────────┐   │
│  │  Docker                                       │   │
│  │  ┌─────────────┐    ┌────────────────────┐   │   │
│  │  │  LocalStack │    │  Backend (Express)  │   │   │
│  │  │  :4566      │◄───│  :4000              │   │   │
│  │  └─────────────┘    └────────┬───────────┘   │   │
│  └────────────────────────────── │ ──────────────┘   │
│                                  │ http://host.docker.internal:11434
│  ┌───────────────────────────────▼────────────────┐  │
│  │  Ollama (host) :11434                           │  │
│  │  GPU: Apple Metal / NVIDIA CUDA                 │  │
│  └────────────────────────────────────────────────┘  │
│                                                      │
│  Frontend (npm run dev) :3000                        │
└─────────────────────────────────────────────────────┘
```

**Why run Ollama on the host, not in Docker?**
Docker on macOS does not pass through the GPU to containers. Running Ollama on the host lets it use Apple Metal (M1/M2/M3) or NVIDIA CUDA for accelerated inference. The container only sends HTTP requests — all the heavy compute stays on the host.

---

## Prerequisites

- **Docker Desktop** running
- **Ollama** installed and serving (`ollama serve`)
- A local model pulled (see [model recommendations](#model-recommendations) below)
- Node.js 18+ (for the frontend, which still runs on the host)

---

## Docker Compose Setup

The repo ships two Compose files that work together:

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Defines **LocalStack** (S3, DynamoDB emulation on port 4566) |
| `docker-compose.override.yml` | Adds the **backend service** and wires it to host Ollama |

`docker-compose.override.yml` is applied automatically when you run `docker compose up` — Docker Compose merges it with the base file.

### Key backend settings in the override

```yaml
services:
  backend:
    build: ./backend
    ports:
      - "4000:4000"
    environment:
      - AWS_ENDPOINT=http://localstack:4566        # Internal Docker network
      - OLLAMA_BASE_URL=http://host.docker.internal:11434  # Host Ollama
      - AI_MODE=cloud                              # Override to 'local' to skip Bedrock entirely
    depends_on:
      - localstack
```

`host.docker.internal` is Docker's built-in DNS name for the host machine. This is what allows the containerized backend to reach Ollama running on your Mac.

---

## Starting the Full Local Stack

```bash
# 1. Start Ollama on the host (if not already running)
ollama serve

# 2. Start LocalStack + Backend in Docker
docker compose up -d

# 3. Start the frontend on the host
cd frontend && npm run dev
```

Verify everything is up:

```bash
docker compose ps          # LocalStack and backend should be "running"
curl http://localhost:4000/health  # Should return {"status":"healthy",...}
curl http://localhost:4566         # LocalStack should respond
```

---

## AI_MODE: Controlling Where Analysis Runs

The `AI_MODE` environment variable controls which AI providers the backend will attempt to use.

| Value | Behavior |
|-------|----------|
| `cloud` (default) | Tries Bedrock → Anthropic API fallback → Ollama fallback. In local dev, Bedrock fails (LocalStack 501) and falls through to Ollama automatically. |
| `local` | Skips Bedrock and Anthropic entirely. All analysis uses Ollama only. |
| `auto` | Reserved for future per-request routing. Currently behaves like `cloud`. |

**For fully air-gapped local development**, set `AI_MODE=local` in `backend/.env.development` or your Docker environment. This makes the fallback chain deterministic — no attempted Bedrock calls, no API key needed.

```env
AI_MODE=local
OLLAMA_BASE_URL=http://host.docker.internal:11434
OLLAMA_MODEL=mistral:latest
```

---

## Capability Tiers

When the backend starts in local mode, it **automatically detects the host's available RAM and CPU** and selects a capability tier. This tier sets default limits for document count, aggregate file size, and context window to prevent OOM crashes.

| Tier | RAM Profile | Default Model | Max Documents | Max Total Size | Context |
|------|-------------|---------------|---------------|----------------|---------|
| `low` | < 16 GB | `mistral:latest` | 5 docs | 10 MB | 8,192 tokens |
| `medium` | 16–32 GB | `mistral:latest` | 10 docs | 25 MB | 32,768 tokens |
| `high` | > 32 GB | `mistral:latest` | 25 docs | 50 MB | 65,536 tokens |

> **M1 Max 32GB maps to `medium`** — the tier the backend was developed and tested on.

The active tier and its limits are logged at startup. Check the backend logs to confirm:

```bash
docker compose logs backend | grep -i "tier\|local\|llm"
```

### Overriding the auto-detected tier

If auto-detection picks the wrong tier (e.g., other processes are consuming RAM), force it manually:

```env
LOCAL_LLM_TIER_OVERRIDE=medium   # low | medium | high
```

---

## Ollama Environment Variables

These env vars control how the backend talks to Ollama. Set them in `backend/.env.development` or the Docker environment.

| Variable | Default | Description |
|----------|---------|-------------|
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama API base URL. Use `http://host.docker.internal:11434` when running the backend in Docker. |
| `OLLAMA_MODEL` | Tier default (`mistral:latest`) | Override the model. E.g. `qwen2.5:32b`, `meditron:latest`. |
| `OLLAMA_NUM_CTX` | Tier default | Context window in tokens. Lower values reduce memory pressure. E.g. `8192` for safer operation on 32 GB. |
| `LOCAL_LLM_TIER_OVERRIDE` | Auto-detected | Force a tier: `low`, `medium`, or `high`. |

### macOS memory tip

If you're seeing hard freezes or kernel panics when running large models, this sysctl can reduce iGPU memory pressure (use at your own risk, resets on reboot):

```bash
sudo sysctl iogpu.wired_limit_mb=28672
```

---

## Resource Guardrails

To protect against OOM crashes and unresponsive analysis, the backend enforces per-request limits when running in local mode. These are enforced based on the active capability tier.

| Condition | HTTP Response |
|-----------|---------------|
| File count exceeds tier max | `400 Bad Request` |
| Total file size exceeds tier max | `400 Bad Request` |
| A local analysis is already in progress (single-flight queue) | `429 Too Many Requests` |

**Why single-flight?** Running two large Ollama inferences simultaneously on a 32 GB machine will exhaust unified memory and crash the system. The backend queues local requests to run one at a time.

If you hit a `429`, wait for the current analysis to complete and retry.

---

## Model Recommendations

See the [Local LLM Selection Guide](Local-LLM-Selection-Guide) and [Local Model Testing Journey](Local-Model-Testing-Journey) for full testing results. The short version:

| Use Case | Recommended Model | Why |
|----------|------------------|-----|
| **Stable daily development** | `mistral:latest` (4.4 GB) | Best quality-to-stability ratio on M1 Max; ~27 GB headroom |
| **Best synthesis quality** | `qwen2.5:32b` (19 GB) | Superior multi-document reasoning; requires careful memory management |
| **Medical terminology focus** | `meditron:latest` (3.8 GB) | Strong domain vocabulary; note: struggles with complex multi-step synthesis |
| **Production / demos** | Claude 3.5 Sonnet (Bedrock/API) | No memory constraints, best-in-class clinical reasoning |

Pull a model before starting:

```bash
ollama pull mistral:latest
ollama list   # confirm it's available
```

To switch models at runtime without rebuilding the container, update `OLLAMA_MODEL` in your env and restart the backend:

```bash
docker compose restart backend
```

---

## Troubleshooting

### Backend can't reach Ollama

```
Error: connect ECONNREFUSED 192.168.65.2:11434
```

**Cause:** Ollama is not running on the host, or `OLLAMA_BASE_URL` is set to `localhost` inside the container (which resolves to the container itself, not the host).

**Fix:**
```bash
# Confirm Ollama is running on the host
ollama list

# Confirm the env var in the container
docker compose exec backend env | grep OLLAMA
# Should show: OLLAMA_BASE_URL=http://host.docker.internal:11434
```

### Analysis times out with large model

Reduce the context window and/or switch to a smaller model:

```env
OLLAMA_MODEL=mistral:latest
OLLAMA_NUM_CTX=8192
```

Then restart the backend: `docker compose restart backend`

### 429 on every request

A previous analysis may have hung without releasing the queue lock. Restart the backend to reset state:

```bash
docker compose restart backend
```

### LocalStack tables not created

The backend auto-creates S3 buckets and DynamoDB tables on first startup. If they're missing:

```bash
docker compose down
docker compose up -d
# Wait ~10 seconds for LocalStack to initialise, then restart the backend
docker compose restart backend
```

---

## Running Without Docker (Host-Only)

If you prefer to run everything on the host without Docker:

```bash
# Terminal 1 — Ollama
ollama serve

# Terminal 2 — Backend (uses localhost:11434 by default)
cd backend
AI_MODE=local npm run dev

# Terminal 3 — Frontend
cd frontend
npm run dev
```

In this mode, LocalStack is not running, so S3 and DynamoDB are unavailable. Reports will not be persisted, but analysis still works — results are returned in the API response and can be downloaded as PDF immediately.

---

## Related Documentation

- [Runtime Architecture](Runtime-Architecture) — Port map, Docker Compose topology, sidecar diagram
- [Configuration](Configuration) — Full env var reference including all `OLLAMA_*` and `AI_MODE` options
- [Local LLM Selection Guide](Local-LLM-Selection-Guide) — Model comparison for M1 Max 32 GB
- [Local Model Testing Journey](Local-Model-Testing-Journey) — What we tested, what crashed, what works
- [Getting Started](Getting-Started) — First-run setup including Ollama installation
- [Local-First Architecture](HealthWeave-Local-First-Architecture) — The iOS/on-device strategic direction (separate from this guide)
