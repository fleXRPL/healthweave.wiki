# Getting Started

HealthWeave synthesizes the whole patient — correlating findings across specialties, identifying connections that fall through the cracks of fragmented care, and generating doctor-ready reports in minutes instead of hours.

This guide gets you running locally so you can see that synthesis in action against your own documents.

> **Architecture note:** The development environment uses the cloud-hosted path (LocalStack + Ollama). If you're building the iOS local-first implementation, see [HealthWeave Local-First Architecture](HealthWeave-Local-First-Architecture) for that path.

---

## Prerequisites

Before you start, you'll need:

- **Node.js 18+** — [Download](https://nodejs.org/)
- **Docker Desktop** — [Download](https://www.docker.com/products/docker-desktop) — runs LocalStack, which emulates AWS services locally at no cost
- **Ollama** — [Download](https://ollama.ai) — runs the local AI model (your documents never leave your machine in development)
- **Git**

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/fleXRPL/healthweave.git
cd healthweave

# 2. Start LocalStack (AWS emulation — S3, DynamoDB)
docker compose up -d

# 3. Install dependencies
cd backend && npm install
cd ../frontend && npm install

# 4. Pull the local AI model (~2GB, one-time download)
ollama pull llama3.2

# 5. Start the backend (Terminal 1)
cd backend && npm run dev

# 6. Start the frontend (Terminal 2)
cd frontend && npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and upload a medical document to see the synthesis engine in action.

---

## Step-by-Step Setup

### 1. Clone the Repository

```bash
git clone https://github.com/fleXRPL/healthweave.git
cd healthweave
```

### 2. Start LocalStack

LocalStack emulates S3 and DynamoDB locally so you can develop without AWS credentials or costs. Documents you upload in development stay entirely on your machine.

```bash
docker compose up -d
```

The first start may take a minute. Verify it's running:

```bash
docker compose ps
# localstack should show "running"
```

### 3. Install Dependencies

HealthWeave has two independent packages — backend and frontend. Install each separately from its directory.

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 4. Install and Configure Ollama

In development, HealthWeave uses Ollama to run a local AI model. This means clinical documents you upload during development never leave your machine — which is exactly the point.

```bash
# Install Ollama (macOS/Linux)
curl -fsSL https://ollama.ai/install.sh | sh

# Or download from https://ollama.ai

# Pull the required model (~2GB)
ollama pull llama3.2

# Verify it downloaded
ollama list  # Should show llama3.2
```

> **Note on model quality:** The local Llama 3.2 model is suitable for development and testing. Production deployments use Claude via AWS Bedrock — a material step up in clinical reasoning quality. See the [AI Model Selection Guide](Local-LLM-Selection-Guide) for a detailed comparison.

**Alternative:** If you have an Anthropic API key, you can skip Ollama entirely and use the Anthropic API as the development fallback:

```bash
# Add to backend/.env.development
ANTHROPIC_API_KEY=sk-ant-...
```

When set, the fallback chain becomes: Bedrock (unavailable in LocalStack) → Anthropic API → Ollama.

### 5. Start Development Servers

Open two terminal windows:

**Terminal 1 — Backend** (Express API on port 4000):

```bash
cd backend
npm run dev
```

You should see: `Server running on http://localhost:4000`

**Terminal 2 — Frontend** (Next.js on port 3000):

```bash
cd frontend
npm run dev
```

You should see: `Ready on http://localhost:3000`

### 6. Test the Application

1. Open [http://localhost:3000](http://localhost:3000)
2. Upload one or more medical documents (PDF, image, or text — lab results, clinical notes, imaging reports)
3. Optionally add patient context in the text field (e.g., "Patient is a 53-year-old with CLL and liver disease")
4. Click **Analyze Documents**
5. Review the AI-generated synthesis — key findings, clinical correlations, and evidence-based recommendations
6. Download the PDF report

The synthesis is where HealthWeave's value lives: not just reading each document in isolation, but identifying the relationships between them.

---

## Development vs. Production

### Development (LocalStack + Ollama)

| | Detail |
|---|---|
| AI model | Ollama / Llama 3.2 (local) |
| Storage | LocalStack (local S3 + DynamoDB emulation) |
| Cost | Free |
| HIPAA | Not compliant — for development only |
| Data | Stays on your machine |

The backend tries Bedrock first (via LocalStack), finds it unavailable, and falls back to Ollama. This is the expected development path.

### Production (AWS)

| | Detail |
|---|---|
| AI model | Claude 3.5 Sonnet via AWS Bedrock |
| Storage | Real S3 (encrypted) + DynamoDB |
| HIPAA | Compliant with AWS BAA in place |
| Auth | AWS Cognito (Planned) |

Production requires an AWS account with Bedrock model access approved and a Bedrock Business Associate Agreement (BAA) for HIPAA. See the [Deployment Guide](Deployment) for the full production setup.

---

## Troubleshooting

### LocalStack won't start

```bash
# Confirm Docker is running
docker ps

# Restart LocalStack
docker compose down
docker compose up -d

# Tail logs
docker compose logs -f localstack
```

### Backend can't connect

- Verify LocalStack is running: `docker compose ps`
- Check that `AWS_ENDPOINT=http://localhost:4566` is set in `backend/.env.development`
- Confirm port 4000 is free: `lsof -i :4000`

### Frontend API errors

- Confirm the backend is running: `curl http://localhost:4000/health`
- Check that `NEXT_PUBLIC_API_URL=http://localhost:4000` is set in `frontend/.env.local`
- Check the browser console for CORS errors — verify `CORS_ORIGIN=http://localhost:3000` in the backend env

### Ollama not running

```bash
# Check if Ollama is installed
ollama list

# Pull the model if missing
ollama pull llama3.2

# Start Ollama manually if needed
ollama serve
```

If Ollama errors persist, set `ANTHROPIC_API_KEY` in `backend/.env.development` to use the Anthropic API as the dev fallback instead.

---

## Next Steps

- **[User Interface](User-Interface)** — What the analysis results look like and how to read them
- **[Architecture](Architecture)** — How the synthesis pipeline works end to end
- **[Configuration](Configuration)** — All environment variables and local LLM options
- **[API Reference](API-Reference)** — REST endpoints for integrating or extending the platform
- **[Local-First Architecture](HealthWeave-Local-First-Architecture)** — The iOS/on-device implementation path
