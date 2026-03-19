# Architecture

HealthWeave is built with a modern, scalable architecture designed for HIPAA compliance and clinical accuracy.

> **Architecture direction note:** HealthWeave has two documented architectures. The **cloud-hosted model** (AWS Bedrock, S3, DynamoDB, LocalStack) is the current working backend and the reference implementation for development. The **local-first model** (HealthKit, direct Anthropic API, on-device storage) is the strategic direction for the iOS implementation and future privacy-first deployments. When reading this page, the primary architecture described is the cloud-hosted model. See [HealthWeave Local-First Architecture](HealthWeave-Local-First-Architecture) for the iOS/local-first path.

## Visual Architecture Diagram

![HealthWeave Architecture](healthweave-medical-synthesis-architecture.png)

## System Overview

```bash
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (Next.js)                       │
│                                                             │
│  • File Upload Interface                                    │
│  • Analysis Results Display                                 │
│  • PDF Report Download                                      │
│  • Patient Context Input                                    │
└─────────────────────┬───────────────────────────────────────┘
                      │ HTTP/REST API
┌─────────────────────▼───────────────────────────────────────┐
│              Backend API (Node.js + Express)                │
│                                                             │
│  • Document Upload Handler                                  │
│  • Analysis Orchestration                                   │
│  • Report Generation                                        │
│  • Audit Logging                                            │
└──────┬────────┬────────┬────────┬────────┬──────────────────┘
       │        │        │        │        │
       ▼        ▼        ▼        ▼        ▼
    ┌──────┐┌────────┐┌────────┐┌────────┐┌──────┐
    │  S3  ││Bedrock ││DynamoDB││Cognito ││ Logs │
    │      ││(Claude)││        ││        ││      │
    └──────┘└────────┘└────────┘└────────┘└──────┘
```

## Component Architecture

### Frontend Layer

**Technology Stack:**

- Next.js 16 (App Router)
- React 19
- TypeScript
- Tailwind CSS

**Key Components:**

- `FileUpload` - Drag-and-drop file upload with validation
- `AnalysisResults` - Displays AI-generated insights
- `Logo` - HealthWeave branding
- `api.ts` - Backend API client with error handling

**Responsibilities:**

- User interface and interaction
- File upload and validation
- Results visualization
- PDF download initiation

### Backend Layer

**Technology Stack:**

- Node.js + Express
- TypeScript
- AWS SDK v3
- Winston (Logging)

**Key Services:**

#### 1. Analysis Handler (`handlers/analysis.ts`)

- Receives document uploads
- Orchestrates analysis workflow
- Returns structured results

#### 2. Bedrock Service (`services/bedrock.ts`)

- AWS Bedrock integration
- Claude model invocation
- Fallback to Anthropic API or Ollama
- System prompt management

#### 3. Storage Service (`services/storage.ts`)

- S3 file operations
- PDF text extraction (pdfjs-dist)
- Document content extraction
- File upload/download

#### 4. Report Service (`services/report.ts`)

- Report persistence (DynamoDB)
- PDF generation (PDFKit)
- Report retrieval and listing

#### 5. Audit Service (`services/audit.ts`)

- HIPAA audit logging
- Event tracking
- Compliance reporting

## Data Flow

### Document Analysis Flow

1. **Upload Phase**

   ```bash
   User → Frontend → Backend API → S3 Storage
   ```

2. **Extraction Phase**

   ```bash
   S3 → Storage Service → Text Extraction → Document Contents Map
   ```

3. **Analysis Phase**

   ```bash
   Document Contents + Patient Context → Bedrock Service → Claude AI → Analysis Text
   ```

4. **Report Generation Phase**

   ```bash
   Analysis Text → Report Service → Structured Report → DynamoDB
   ```

5. **Response Phase**

   ```bash
   Structured Report → Backend API → Frontend → User Display
   ```

## AWS Services Integration

### Amazon S3

- **Purpose**: Secure document storage
- **Encryption**: AES256 (dev) / KMS (production)
- **Structure**: `users/{userId}/documents/{fileId}/{fileName}`
- **Features**: Server-side encryption, metadata tracking

### AWS Bedrock

- **Purpose**: AI-powered clinical analysis
- **Model**: Claude 3.5 Sonnet (production) / Mistral (dev)
- **Features**: HIPAA-compliant with BAA, zero data retention
- **Fallbacks**: Anthropic API, Ollama (local)

### Amazon DynamoDB

- **Purpose**: Report and audit log storage
- **Tables**:
  - `healthweave-reports` - Analysis reports
  - `healthweave-audit-logs` - Compliance audit trail
- **Indexes**: UserIdIndex for efficient queries

### Amazon Cognito (Production)

- **Purpose**: User authentication and authorization
- **Features**: JWT tokens, user management
- **Status**: Planned for production deployment

## Security Architecture

### Encryption

- **In Transit**: TLS/HTTPS for all communications
- **At Rest**: S3 server-side encryption (AES256/KMS)
- **Data**: End-to-end encryption for sensitive health data

### Access Control

- **API**: CORS configuration for frontend access
- **Storage**: User-scoped S3 keys (`users/{userId}/`)
- **Database**: User-based query filtering

### Audit Logging

- **Comprehensive**: All document operations logged
- **HIPAA Compliant**: Tracks user, action, resource, timestamp
- **Immutable**: DynamoDB audit log table

### Compliance

- **HIPAA**: Architecture designed for HIPAA compliance
- **BAA**: AWS Bedrock Business Associate Agreement required
- **Data Retention**: Configurable retention policies

## Local Development Architecture

### LocalStack Integration

- **Purpose**: Local AWS service emulation
- **Services**: S3, DynamoDB, Bedrock (via Ollama)
- **Benefits**: Free, offline development
- **Limitations**: Not HIPAA compliant, different AI model

### Development Workflow

1. LocalStack starts on port 4566
2. Backend connects to LocalStack endpoint
3. Services auto-create (buckets, tables)
4. Ollama provides local LLM fallback

## Scalability Considerations

### Horizontal Scaling

- **Backend**: Stateless API, can scale horizontally
- **Frontend**: Next.js static generation + API routes
- **Storage**: S3 scales automatically
- **Database**: DynamoDB on-demand capacity

### Performance Optimization

- **Caching**: Report caching in DynamoDB
- **Async Processing**: Non-blocking document analysis
- **CDN**: Frontend assets via CloudFront (production)

## Technology Decisions

### Why Next.js?

- Server-side rendering for SEO
- API routes for backend integration
- Excellent developer experience
- Production-ready performance

### Why Express?

- Lightweight and fast
- Extensive middleware ecosystem
- Easy AWS SDK integration
- TypeScript support

### Why AWS Bedrock?

- HIPAA-compliant AI service
- Claude 3.5 Sonnet for clinical accuracy
- Zero data retention policy
- Enterprise-grade security

### Why DynamoDB?

- Serverless scalability
- Fast queries with GSI
- Built-in encryption
- Cost-effective for audit logs

## Future Architecture Enhancements

1. **Microservices**: Split services into separate Lambda functions
2. **Event-Driven**: SQS/SNS for async processing
3. **Caching Layer**: Redis for frequently accessed reports
4. **CDN**: CloudFront for global content delivery
5. **Monitoring**: CloudWatch, X-Ray for observability

## Local-First Architecture Pivot

In addition to the original AWS-hosted design documented above, HealthWeave is evolving toward a **local-first, client-sovereign architecture** where the user’s device is the authoritative data store and AI models act as a stateless reasoning layer.

For details on this direction, including HIPAA implications, competitive positioning, and the iOS implementation path, see:

- **[HealthWeave Local-First Architecture](HealthWeave-Local-First-Architecture)**

## Visual Architecture Diagrams

For detailed visual representations of the HealthWeave architecture:

- **[Architecture Diagram (Mermaid)](architecture-diagram-mermaid)** - Interactive Mermaid diagram showing the medical synthesis architecture with specialized prompts and cross-specialty analysis
- **[Architecture Diagram (All Versions)](architecture-diagram-all-versions)** - Multiple diagram formats including ASCII, presentation slides, and print-friendly versions for different audiences

## Related Documentation

- [Runtime Architecture (Ports & Services)](Runtime-Architecture) – Port 3000 vs 4000, Docker Compose, and sidecar Ollama
- [Configuration Guide](Configuration)
- [AWS Integration](AWS-Integration)
- [Bedrock Integration](Bedrock-Integration)
- [Operations Guide](Operations)
