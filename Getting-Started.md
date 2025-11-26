# Getting Started

Welcome to HealthWeave! This guide will help you get up and running quickly.

## Quick Start

The fastest way to get HealthWeave running locally:

```bash
# 1. Start LocalStack (AWS emulation)
docker-compose up -d

# 2. Install dependencies
cd backend && npm install
cd ../frontend && npm install

# 3. Start backend (Terminal 1)
cd backend && npm run dev

# 4. Start frontend (Terminal 2)
cd frontend && npm run dev
```

Access the application:

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:4000
- **LocalStack**: http://localhost:4566

## Prerequisites

- **Node.js 18+** - [Download](https://nodejs.org/)
- **Docker Desktop** - [Download](https://www.docker.com/products/docker-desktop)
- **Ollama** - [Download](https://ollama.ai) - For local AI model
- **Git** - For cloning the repository

## First Steps

1. **Clone the Repository**

   ```bash
   git clone <repository-url>
   cd healthweave
   ```

2. **Install Ollama**

   Ollama provides the local AI model (Llama 3.2) used for document analysis in development.

   ```bash
   # macOS/Linux - Install Ollama
   curl -fsSL https://ollama.ai/install.sh | sh

   # Or download installer from https://ollama.ai

   # Pull the required model
   ollama pull llama3.2
   ```

   The first model download may take a few minutes (~2GB). Verify installation:

   ```bash
   ollama list  # Should show llama3.2
   ```

3. **Start LocalStack**

   ```bash
   docker-compose up -d
   ```

   This starts LocalStack which emulates AWS services locally. The first time may take a few minutes.

4. **Install Dependencies**

   ```bash
   # Backend
   cd backend
   npm install

   # Frontend
   cd ../frontend
   npm install
   ```

5. **Start Development Servers**

   ```bash
   # Terminal 1 - Backend
   cd backend
   npm run dev

   # Terminal 2 - Frontend
   cd frontend
   npm run dev
   ```

6. **Test the Application**
   - Open http://localhost:3000
   - Upload a test medical document (PDF, image, or text file)
   - Add optional patient context
   - Click "Analyze Documents"
   - View the AI-generated analysis
   - Download the PDF report

## Development vs Production

### Development (LocalStack)

**Advantages:**

- ✅ Free - No AWS costs
- ✅ Fast - Everything runs locally
- ✅ Offline - Works without internet
- ✅ Safe - No risk of accidental AWS charges

**Limitations:**

- ⚠️ Uses Ollama/Llama 3.2 model (not Claude)
- ⚠️ Not HIPAA compliant (for development only)
- ⚠️ Limited AWS service emulation

**AI Model Flow:**

1. Tries AWS Bedrock (via LocalStack) - usually unavailable
2. Falls back to Anthropic API (if `ANTHROPIC_API_KEY` set)
3. Falls back to Ollama (local Llama 3.2) - **This is what you'll use**

**Configuration:**

```env
AWS_ENDPOINT=http://localhost:4566
BEDROCK_MODEL_ID=mistral
NODE_ENV=development
```

### Production (AWS)

**Advantages:**

- ✅ Claude 3.5 Sonnet - Production-grade AI
- ✅ HIPAA Compliant - With AWS BAA
- ✅ Scalable - Auto-scaling infrastructure
- ✅ Full AWS Services - Real S3, DynamoDB, Bedrock

**Requirements:**

- ⚠️ AWS Account with Bedrock access
- ⚠️ AWS Bedrock BAA (Business Associate Agreement)
- ⚠️ Production environment configuration

**Configuration:**

```env
AWS_ENDPOINT=  # Leave empty for real AWS
BEDROCK_MODEL_ID=anthropic.claude-3-5-sonnet-20241022-v2:0
NODE_ENV=production
# Plus: Real Cognito, credentials, etc.
```

## Troubleshooting

### LocalStack won't start

```bash
# Check Docker is running
docker ps

# Restart LocalStack
docker-compose down
docker-compose up -d

# View logs
docker-compose logs -f localstack
```

### Backend connection errors

- Verify LocalStack is running: `docker-compose ps`
- Check `AWS_ENDPOINT` in backend `.env.development`
- Ensure port 4000 is not in use

### Frontend API errors

- Verify backend is running: `curl http://localhost:4000/health`
- Check `NEXT_PUBLIC_API_URL` in frontend `.env.local`
- Check browser console for CORS errors

### Ollama not available

If you see "Ollama is not running" errors:

**Install Ollama:**

```bash
# macOS/Linux
curl -fsSL https://ollama.ai/install.sh | sh

# Or download from https://ollama.ai
```

**Pull the model:**

```bash
ollama pull llama3.2
```

**Verify it's working:**

```bash
# Check Ollama is running
ollama list

# Test the model
ollama run llama3.2 "Hello, can you analyze medical documents?"

# Check Ollama service status
# On macOS: Check Activity Monitor for "ollama" process
# On Linux: systemctl status ollama (if installed as service)
```

**Alternative:** Set `ANTHROPIC_API_KEY` environment variable to use Anthropic API instead of Ollama.

## Next Steps

1. **Explore the User Interface** - See what HealthWeave looks like in action
2. **Read the Architecture Guide** - Understand how HealthWeave works
3. **Review Configuration** - Customize for your needs
4. **Explore the Code** - See how components interact
5. **Check Operations Guide** - Learn about monitoring and maintenance

## Additional Resources

- [User Interface](User-Interface)
- [Architecture Overview](Architecture)
- [Configuration Guide](Configuration)
- [Development Guide](../docs/DEVELOPMENT.md)
- [Quick Start Guide](../QUICKSTART.md)
