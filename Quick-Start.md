# Quick Start

Get HealthWeave running in under 5 minutes!

## Prerequisites

- Node.js 18+ ([Download](https://nodejs.org/))
- Docker Desktop ([Download](https://www.docker.com/products/docker-desktop))
- Ollama ([Download](https://ollama.ai)) - For local AI model

## Step 0: Install Ollama

Ollama provides the local AI model used for document analysis in development.

**Install Ollama:**

```bash
# macOS/Linux
curl -fsSL https://ollama.ai/install.sh | sh

# Or download from https://ollama.ai
```

**Pull the required model:**

```bash
ollama pull llama3.2
```

This downloads the Llama 3.2 model (~2GB). The first pull may take a few minutes.

## Step 1: Start LocalStack

```bash
docker-compose up -d
```

This starts LocalStack which emulates AWS services locally. First run may take a few minutes.

## Step 2: Install Dependencies

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

## Step 3: Start Servers

**Terminal 1 - Backend:**

```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend:**

```bash
cd frontend
npm run dev
```

## Step 4: Access Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:4000

## Step 5: Test It Out

1. Go to http://localhost:3000
2. Upload a medical document (PDF, image, or text)
3. Add optional patient context
4. Click "Analyze Documents"
5. View the AI-generated analysis
6. Download the PDF report

## Troubleshooting

**LocalStack not starting?**

```bash
docker-compose down
docker-compose up -d
docker-compose logs -f localstack
```

**Backend errors?**

- Check LocalStack is running: `docker-compose ps`
- Verify port 4000 is available
- Check Ollama is running: `ollama list`

**Frontend errors?**

- Check backend is running: `curl http://localhost:4000/health`
- Check browser console for errors

**Ollama not working?**

- Verify Ollama is installed: `ollama --version`
- Check Ollama service is running: `ollama list`
- Ensure llama3.2 model is pulled: `ollama pull llama3.2`
- Test Ollama: `ollama run llama3.2 "test"`

## Next Steps

- Read [Getting Started](Getting-Started) for detailed setup
- Explore [Architecture](Architecture) to understand the system
- Check [Configuration](Configuration) for customization

---

**Ready to go!** Start analyzing health documents with AI.
