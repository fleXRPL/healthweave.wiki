# API Reference

The HealthWeave backend exposes a REST API at `http://localhost:4000` (development) or your production base URL. All endpoints accept and return JSON unless otherwise noted.

> **Auth note:** Authentication is not implemented in the current version. All requests default `userId` to `test-user`. Cognito-based auth is planned for production. See [Configuration](Configuration) for Cognito env vars.

---

## Base URL

| Environment | Base URL |
|-------------|----------|
| Development | `http://localhost:4000` |
| Production | Your deployed backend URL |

---

## Health Check

### `GET /health`

Returns the current health status of the backend service. Use this for uptime monitoring, load balancer health checks, and post-deployment verification.

**Request:** No parameters.

**Response `200 OK`:**

```json
{
  "status": "healthy",
  "timestamp": "2025-03-19T10:00:00.000Z",
  "environment": "production"
}
```

**Example:**

```bash
curl http://localhost:4000/health
```

---

## Document Analysis

### `POST /api/analyze`

Uploads one or more medical documents and returns a synthesized clinical analysis. This is the core endpoint — it orchestrates document storage (S3), text extraction, AI synthesis (Bedrock → Anthropic → Ollama), and report persistence (DynamoDB).

**Request:** `multipart/form-data`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `files` | File (multiple) | Yes | Medical documents to analyze. Accepted types: PDF, JPEG, PNG, plain text, JSON. Max 25 files, 10 MB each. |
| `patientContext` | String | No | Freeform clinical context to include in the analysis prompt (e.g., "Patient is a 53-year-old male with CLL and F3 liver fibrosis"). |
| `userId` | String | No | User identifier for report scoping. Defaults to `test-user` when absent. |

**Response `200 OK`:**

```json
{
  "reportId": "abc123",
  "summary": "Comprehensive synthesis of 3 documents spanning cardiology, hepatology, and hematology. Multiple clinically significant correlations identified...",
  "keyFindings": [
    "Liver elastography shows progression from F3 to F4 fibrosis over 6 months",
    "MTHFR C677T mutation may be affecting drug metabolism — see hepatology correlation",
    "CLL treatment protocol intersects with anticoagulation regimen; monitoring recommended"
  ],
  "recommendations": [
    "Urgent hepatology consultation within 1 week given F4 fibrosis progression",
    "Repeat liver function panel monthly; elastography at 3 months",
    "Cardiology review of anticoagulation dosing given CLL treatment interactions"
  ],
  "riskFactors": [
    "Rapid hepatic fibrosis progression",
    "Potential pharmacogenomic interaction — MTHFR and current medications"
  ],
  "followUp": [
    "Liver function panel — monthly",
    "Liver elastography — 3 months",
    "Cardiology review — next scheduled visit"
  ],
  "createdAt": 1710849600000
}
```

**Response fields:**

| Field | Type | Description |
|-------|------|-------------|
| `reportId` | String | Unique identifier for the generated report. Use with `/api/reports/:id` to retrieve or download later. |
| `summary` | String | Executive synthesis of all uploaded documents and their relationships. |
| `keyFindings` | String[] | Clinically significant findings identified across documents, including cross-document correlations. |
| `recommendations` | String[] | Evidence-based next steps, prioritized by urgency. |
| `riskFactors` | String[] | Identified risk factors given the patient's combined clinical picture. |
| `followUp` | String[] | Recommended follow-up tests, intervals, and specialist referrals. |
| `createdAt` | Number | Unix timestamp (epoch milliseconds) when the report was created. |

**Error responses:**

| Status | Meaning |
|--------|---------|
| `400 Bad Request` | No files uploaded, invalid file type, or file exceeds size limit (10 MB) |
| `500 Internal Server Error` | AI analysis failed or storage error — check backend logs |

**Example (curl):**

```bash
curl -X POST http://localhost:4000/api/analyze \
  -F "files=@lab_results.pdf" \
  -F "files=@liver_ultrasound.pdf" \
  -F "patientContext=Patient has CLL and F3 liver fibrosis. Currently on ibrutinib and warfarin."
```

**Example (JavaScript/fetch):**

```typescript
const formData = new FormData();
formData.append('files', labResultsFile);
formData.append('files', imagingFile);
formData.append('patientContext', 'Patient has CLL and F3 liver fibrosis.');

const response = await fetch('http://localhost:4000/api/analyze', {
  method: 'POST',
  body: formData,
});

const report = await response.json();
console.log(report.keyFindings);
```

---

## Report Management

### `GET /api/reports`

Returns the list of analysis reports for a user, ordered by most recent first.

**Query parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `userId` | String | No | User identifier. Defaults to `test-user`. |

**Response `200 OK`:**

```json
[
  {
    "id": "abc123",
    "userId": "test-user",
    "summary": "Synthesis of 3 documents across cardiology, hepatology, and hematology...",
    "createdAt": 1710849600000
  },
  {
    "id": "xyz789",
    "userId": "test-user",
    "summary": "Analysis of quarterly CBC and liver function panel showing improving trends...",
    "createdAt": 1708257600000
  }
]
```

**Example:**

```bash
curl "http://localhost:4000/api/reports?userId=test-user"
```

---

### `GET /api/reports/:id`

Returns the full content of a single report by ID.

**Path parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | String | Yes | The `reportId` returned from `POST /api/analyze`. |

**Query parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `userId` | String | No | User identifier for access scoping. Defaults to `test-user`. |

**Response `200 OK`:** Full report object (same schema as the `POST /api/analyze` response).

**Error responses:**

| Status | Meaning |
|--------|---------|
| `404 Not Found` | No report with this ID exists for the given userId |
| `500 Internal Server Error` | Database retrieval error |

**Example:**

```bash
curl "http://localhost:4000/api/reports/abc123?userId=test-user"
```

---

### `GET /api/reports/:id/pdf`

Generates and returns a PDF version of the report as a downloadable file. The PDF is rendered from the stored report using PDFKit with a clinical report layout.

**Path parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | String | Yes | The `reportId` to generate a PDF for. |

**Query parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `userId` | String | No | User identifier. Defaults to `test-user`. |

**Response `200 OK`:**

- Content-Type: `application/pdf`
- Content-Disposition: `attachment; filename="report-{id}.pdf"`
- Body: PDF binary

**Error responses:**

| Status | Meaning |
|--------|---------|
| `404 Not Found` | Report not found |
| `500 Internal Server Error` | PDF generation failed |

**Example:**

```bash
# Download PDF to file
curl "http://localhost:4000/api/reports/abc123/pdf?userId=test-user" \
  -o healthweave-report.pdf
```

```typescript
// Trigger browser download from frontend
const response = await fetch(`/api/reports/${reportId}/pdf`);
const blob = await response.blob();
const url = URL.createObjectURL(blob);
const a = document.createElement('a');
a.href = url;
a.download = `healthweave-report-${reportId}.pdf`;
a.click();
```

---

## File Upload Limits

| Constraint | Value |
|-----------|-------|
| Max files per request | 25 |
| Max file size | 10 MB per file |
| Accepted MIME types | `application/pdf`, `image/jpeg`, `image/png`, `text/plain`, `application/json` |

These limits are configured in `backend/src/handlers/analysis.ts` via Multer.

---

## LLM Fallback Chain

When a request hits `POST /api/analyze`, the analysis passes through this AI provider chain:

1. **AWS Bedrock** (Claude 3.5 Sonnet) — production path; requires real AWS credentials and Bedrock model access
2. **Anthropic API** — fallback if `ANTHROPIC_API_KEY` is set and Bedrock is unavailable
3. **Ollama** (`mistral:latest` at `http://localhost:11434`) — local fallback; used automatically in development when LocalStack returns a Bedrock 501

In development with LocalStack, Bedrock invocation returns an "not yet been emulated" 501, which triggers the fallback chain. The fallback only activates on this specific error — other Bedrock errors (credentials, permissions, throttling) are thrown directly without falling back.

See [Configuration](Configuration) for env vars that control model selection and Ollama settings.

---

## Audit Events

Every document operation writes an audit event to the DynamoDB audit table. Events are written best-effort — audit failures are swallowed and never propagate to the caller.

| Action | Trigger |
|--------|---------|
| `DOCUMENT_UPLOAD` | Files received by `POST /api/analyze` |
| `ANALYSIS_COMPLETE` | Successful AI synthesis |
| `ANALYSIS_FAILED` | AI or storage error during analysis |
| `REPORT_VIEW` | `GET /api/reports/:id` |
| `REPORTS_LIST` | `GET /api/reports` |
| `REPORT_DOWNLOAD` | `GET /api/reports/:id/pdf` |

Each event records `userId`, `action`, `resourceId`, and `timestamp`.

---

## Related Documentation

- [Architecture](Architecture) — Full request flow and service diagram
- [Configuration](Configuration) — Environment variables, model selection, local LLM settings
- [Getting Started](Getting-Started) — Local development setup
- [Deployment](Deployment) — Production AWS setup
- [Best Practices](Best-Practices) — Error handling, security, and HIPAA compliance patterns
