# Configuration

HealthWeave uses environment variables for configuration, supporting both development and production environments.

## Environment Variables

### Backend Configuration

#### Server Configuration

```env
NODE_ENV=development          # development | production
PORT=4000                      # Backend server port
HOST=localhost                 # Server host
LOG_LEVEL=info                 # debug | info | warn | error
```

#### AWS Configuration

```env
AWS_REGION=us-east-1           # AWS region
AWS_ENDPOINT=http://localhost:4566  # LocalStack endpoint (dev only)
BEDROCK_MODEL_ID=mistral       # Model ID (dev: mistral, prod: claude)
```

#### Storage Configuration

```env
S3_BUCKET_NAME=healthweave-patient-data
S3_BUCKET_REGION=us-east-1
```

#### Database Configuration

```env
DYNAMODB_TABLE_REPORTS=healthweave-reports
DYNAMODB_TABLE_AUDIT=healthweave-audit-logs
```

#### Security Configuration

```env
JWT_SECRET=your-secret-key     # Must be strong in production
ENCRYPTION_KEY=your-32-char-encryption-key-here!!
```

#### CORS Configuration

```env
CORS_ORIGIN=http://localhost:3000  # Frontend origin
```

#### Cognito Configuration (Production)

```env
COGNITO_USER_POOL_ID=us-east-1_xxxxx
COGNITO_CLIENT_ID=xxxxxxxxxxxxx
```

#### Anthropic API (Optional Fallback)

```env
ANTHROPIC_API_KEY=sk-ant-xxxxx  # For direct API fallback
```

#### AI Mode and Local LLM

- **`AI_MODE`** – Controls where analysis runs. Values:
  - `cloud` (default): Bedrock → Anthropic fallback → Ollama fallback. UI can still request local-only per run.
  - `local`: All analysis uses Ollama only; Bedrock/Anthropic are never called.
  - `auto`: Same as cloud (reserved for future per-request routing).
- **Local capability tiers:** At startup the backend detects host RAM and CPU and picks a tier (low / medium / high). Each tier has default limits and a recommended Ollama model. M1 Max 32GB maps to **medium**.
- **Env overrides for local LLM:**
  - `OLLAMA_BASE_URL` – Ollama API base (default `http://localhost:11434`). In Docker, use `http://host.docker.internal:11434` so the container talks to Ollama on the host (sidecar pattern).
  - `OLLAMA_MODEL` – Override tier default (e.g. `llama3:8b-instruct-q8_0`, `mistral:latest`).
  - `OLLAMA_NUM_CTX` – Context length in tokens (e.g. `8192`). Lower values reduce memory use and crash risk on 32GB machines.
  - `LOCAL_LLM_TIER_OVERRIDE` – Force tier: `low` | `medium` | `high` (skips auto-detection).

**Sidecar deployment (recommended for local):** Run Ollama on the host (e.g. `ollama serve`). Run the HealthWeave backend in Docker with `OLLAMA_BASE_URL=http://host.docker.internal:11434`. The host’s GPU (e.g. Metal on Mac) is used by Ollama; the container only sends HTTP requests.

**Resource limits (local mode):** Per-run limits (max documents, max total bytes, context cap) are enforced to avoid OOM/kernel panics. Limits depend on tier; see startup logs for the active profile. Optional ops tip for macOS 32GB: `sudo sysctl iogpu.wired_limit_mb=28672` can reduce hard-freeze risk when using larger models (use at your own risk).

#### Local-Only / Privacy Mode (UI)

Users can enable **Local-only analysis** in the UI. When selected, the backend uses [Ollama](https://ollama.ai) only for that run (subject to the limits above). See [User Interface](User-Interface#local-only--privacy-mode) for details.

### Frontend Configuration

```env
NEXT_PUBLIC_API_URL=http://localhost:4000  # Backend API URL
```

## Configuration Files

### Backend: `.env.development`

```env
# Server
NODE_ENV=development
PORT=4000
HOST=localhost

# AWS LocalStack
AWS_REGION=us-east-1
AWS_ENDPOINT=http://localhost:4566
BEDROCK_MODEL_ID=mistral

# Storage
S3_BUCKET_NAME=healthweave-patient-data

# Database
DYNAMODB_TABLE_REPORTS=healthweave-reports
DYNAMODB_TABLE_AUDIT=healthweave-audit-logs

# Security (Development - Change in production!)
JWT_SECRET=dev-secret-key
ENCRYPTION_KEY=dev-encryption-key-32-chars!!

# CORS
CORS_ORIGIN=http://localhost:3000

# Logging
LOG_LEVEL=debug
```

### Backend: `.env.production`

```env
# Server
NODE_ENV=production
PORT=4000
HOST=0.0.0.0

# AWS (Real AWS - no endpoint)
AWS_REGION=us-east-1
# AWS_ENDPOINT=  # Leave empty for real AWS
BEDROCK_MODEL_ID=anthropic.claude-3-5-sonnet-20241022-v2:0

# Storage
S3_BUCKET_NAME=healthweave-patient-data-prod
S3_BUCKET_REGION=us-east-1

# Database
DYNAMODB_TABLE_REPORTS=healthweave-reports-prod
DYNAMODB_TABLE_AUDIT=healthweave-audit-logs-prod

# Security (MUST be strong in production!)
JWT_SECRET=<generate-strong-secret>
ENCRYPTION_KEY=<generate-32-char-key>

# CORS
CORS_ORIGIN=https://yourdomain.com

# Cognito
COGNITO_USER_POOL_ID=us-east-1_xxxxx
COGNITO_CLIENT_ID=xxxxxxxxxxxxx

# Logging
LOG_LEVEL=info
```

### Frontend: `.env.local`

```env
NEXT_PUBLIC_API_URL=http://localhost:4000
```

### Frontend: `.env.production`

```env
NEXT_PUBLIC_API_URL=https://api.yourdomain.com
```

## Configuration Loading

The backend uses a hierarchical configuration system:

1. **Environment-specific file**: `.env.{NODE_ENV}` (e.g., `.env.development`)
2. **Fallback file**: `.env`
3. **Environment variables**: Direct process.env values
4. **Defaults**: Hardcoded defaults in `config.ts`

```typescript
// backend/src/utils/config.ts
dotenv.config({ path: `.env.${process.env.NODE_ENV || "development"}` });
dotenv.config(); // fallback to .env
```

## Production Configuration Checklist

Before deploying to production:

- [ ] Set `NODE_ENV=production`
- [ ] Remove or leave empty `AWS_ENDPOINT`
- [ ] Set production `BEDROCK_MODEL_ID` (Claude)
- [ ] Generate strong `JWT_SECRET`
- [ ] Generate 32-character `ENCRYPTION_KEY`
- [ ] Set production `CORS_ORIGIN`
- [ ] Configure `COGNITO_USER_POOL_ID` and `COGNITO_CLIENT_ID`
- [ ] Set production S3 bucket names
- [ ] Set production DynamoDB table names
- [ ] Set `LOG_LEVEL=info` (not debug)
- [ ] Verify AWS credentials are configured
- [ ] Ensure AWS Bedrock BAA is in place

## Security Best Practices

### Secrets Management

**Development:**

- Use `.env.development` (gitignored)
- Weak secrets are acceptable for local dev

**Production:**

- Use AWS Secrets Manager or Parameter Store
- Never commit secrets to git
- Rotate secrets regularly
- Use strong, randomly generated secrets

### Generating Secure Secrets

```bash
# Generate JWT Secret (32+ characters)
openssl rand -base64 32

# Generate Encryption Key (exactly 32 characters)
openssl rand -hex 16
```

## CORS Configuration

CORS is configured in `backend/src/index.ts`:

**Development:**

- Allows localhost, 127.0.0.1, and local network IPs (192.168.x.x, 10.x.x.x, 172.x.x.x)

**Production:**

- Strict origin list from `CORS_ORIGIN` environment variable
- Only specified origins allowed

## Model Configuration

### Development Models

- **Mistral** (via LocalStack/Ollama): Free, local, fast
- **Ollama llama3.2**: Free fallback if Bedrock unavailable

### Production Models

- **Claude 3.5 Sonnet**: `anthropic.claude-3-5-sonnet-20241022-v2:0`
- **Claude 3 Opus**: `anthropic.claude-3-opus-20240229-v1:0` (if available)

## File Upload Limits

Configured in `backend/src/handlers/analysis.ts`:

```typescript
const upload = multer({
  storage: multer.memoryStorage(),
  limits: {
    fileSize: 10 * 1024 * 1024, // 10MB limit
  },
  // ...
});
```

To change limits, modify the `fileSize` value.

## Logging Configuration

Winston logger levels:

- `debug`: Detailed debugging information
- `info`: General informational messages
- `warn`: Warning messages
- `error`: Error messages only

Set via `LOG_LEVEL` environment variable.

## Related Documentation

- [Architecture](Architecture)
- [AWS Integration](AWS-Integration)
- [Bedrock Integration](Bedrock-Integration)
- [Deployment](Deployment)
