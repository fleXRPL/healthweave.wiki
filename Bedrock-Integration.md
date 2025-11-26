# Bedrock Integration

HealthWeave uses AWS Bedrock for AI-powered clinical document analysis, with intelligent fallbacks for development and reliability.

## Overview

The Bedrock service provides:

- **Primary**: AWS Bedrock with Claude models (production)
- **Fallback 1**: Anthropic API directly (if Bedrock unavailable)
- **Fallback 2**: Ollama local LLM (development/local)

## Architecture

```bash
Document Analysis Request
    │
    ├─→ AWS Bedrock (Claude) ──┐
    │                           │
    ├─→ Anthropic API ──────────┼─→ Analysis Response
    │                           │
    └─→ Ollama (Local) ─────────┘
```

## Model Selection

### Production: Claude 3.5 Sonnet

**Model ID**: `anthropic.claude-3-5-sonnet-20241022-v2:0`

**Why Claude?**

- ✅ HIPAA-compliant with AWS BAA
- ✅ Zero data retention policy
- ✅ Superior clinical reasoning
- ✅ Handles complex medical terminology
- ✅ Evidence-based recommendations

**Configuration:**

```env
BEDROCK_MODEL_ID=anthropic.claude-3-5-sonnet-20241022-v2:0
AWS_ENDPOINT=  # Leave empty for real AWS
```

### Development: Mistral (LocalStack)

**Model ID**: `mistral`

**Why Mistral for Dev?**

- ✅ Free (no AWS costs)
- ✅ Works offline
- ✅ Fast local inference
- ✅ Good enough for development

**Configuration:**

```env
BEDROCK_MODEL_ID=mistral
AWS_ENDPOINT=http://localhost:4566
```

### Fallback: Ollama

**Model**: `llama3.2`

**When Used:**

- LocalStack Bedrock unavailable
- Anthropic API key not configured
- Development/testing scenarios

**Setup:**

```bash
# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Pull model
ollama pull llama3.2
```

## System Prompt

The system prompt is carefully crafted for clinical analysis:

### Key Components

1. **Role Definition**: Expert clinical analyst
2. **Core Responsibilities**: Clinical synthesis, pattern recognition, risk stratification
3. **Clinical Framework**: Data integration, interpretation, risk assessment
4. **Specialty Considerations**: Cardiology, Hepatology, Oncology, etc.
5. **Response Structure**: Executive Summary, Key Findings, Correlations, Recommendations

### Prompt Location

Defined in `backend/src/services/bedrock.ts` → `buildSystemPrompt()`

### Customization

To modify the AI behavior, edit the system prompt in:

```typescript
// backend/src/services/bedrock.ts
private buildSystemPrompt(): string {
  return `You are an expert clinical analyst...`;
}
```

## Request Flow

### 1. Document Analysis Request

```typescript
await bedrockService.analyzeHealthData(
  documents, // HealthDocument[]
  documentContents, // Map<string, string>
  patientContext, // Optional string
);
```

### 2. Message Construction

The service builds:

- **System Prompt**: Clinical analysis framework
- **User Message**: Document contents + patient context
- **Messages Array**: Formatted for Bedrock API

### 3. Model Invocation

**Bedrock (Primary):**

```typescript
const command = new InvokeModelCommand({
  modelId: "anthropic.claude-3-5-sonnet-20241022-v2:0",
  body: JSON.stringify({
    anthropic_version: "bedrock-2023-05-31",
    system: systemPrompt,
    messages: messages,
    max_tokens: 4096,
  }),
});
```

**Anthropic API (Fallback):**

```typescript
await anthropicClient.messages.create({
  model: "claude-3-5-sonnet-20241022",
  system: systemPrompt,
  messages: anthropicMessages,
  max_tokens: 4096,
});
```

**Ollama (Local Fallback):**

```typescript
await fetch("http://localhost:11434/api/chat", {
  method: "POST",
  body: JSON.stringify({
    model: "llama3.2",
    messages: [
      { role: "system", content: systemPrompt },
      { role: "user", content: userMessage },
    ],
    stream: false,
  }),
});
```

## Response Processing

The AI response is structured markdown:

```markdown
## Executive Summary

[Clinical summary]

## Key Findings

1. **Finding Category**: Details
2. **Another Finding**: Details

## Clinical Correlations

[Relationships between findings]

## Recommendations

1. Immediate action
2. Follow-up testing

## Uncertainties and Limitations

[What's unclear or needs more info]
```

This is parsed into structured data:

- Summary (string)
- Key Findings (string[])
- Recommendations (string[])
- Full Report (string)

## Error Handling

### Bedrock Unavailable

If Bedrock fails (e.g., LocalStack doesn't support it):

1. Try Anthropic API (if `ANTHROPIC_API_KEY` set)
2. Fall back to Ollama (if running)
3. Return error if all fail

### Error Detection

```typescript
const isBedrockUnavailable =
  config.aws.endpoint &&
  (error.name === "InternalFailure" ||
    error.$metadata?.httpStatusCode === 501 ||
    error.message?.includes("bedrock-runtime"));
```

## HIPAA Compliance

### AWS Bedrock BAA

**Required for Production:**

- Business Associate Agreement (BAA) with AWS
- HIPAA-compliant model usage
- Zero data retention policy

**Setup:**

1. Request BAA from AWS
2. Enable HIPAA compliance in Bedrock
3. Use HIPAA-eligible models only

### Data Handling

- **No Data Retention**: Bedrock doesn't store prompts/responses
- **Encryption**: All data encrypted in transit
- **Audit Logging**: All AI interactions logged
- **Access Control**: IAM-based access restrictions

## Performance Optimization

### Token Limits

- **Max Tokens**: 4096 (configurable)
- **Input**: Document contents + context
- **Output**: Structured clinical analysis

### Caching

Consider implementing:

- Report caching in DynamoDB
- Similar document analysis caching
- Patient context caching

### Async Processing

For large documents:

- Consider async processing
- Queue-based analysis
- Webhook notifications

## Monitoring

### Key Metrics

- **Response Time**: AI analysis duration
- **Token Usage**: Input/output tokens
- **Error Rate**: Failed invocations
- **Fallback Usage**: When fallbacks trigger

### Logging

All AI interactions logged:

```typescript
logger.info("Health data analysis completed", {
  documentCount,
  hasContext,
  model: "claude-3-5-sonnet",
});
```

## Troubleshooting

### Bedrock Access Denied

**Error**: `AccessDeniedException`

**Solutions:**

- Verify AWS credentials
- Check IAM permissions for Bedrock
- Ensure model is available in region

### Model Not Found

**Error**: `ValidationException: Model not found`

**Solutions:**

- Verify model ID is correct
- Check model availability in region
- Use supported model IDs

### Timeout Errors

**Error**: Request timeout

**Solutions:**

- Increase timeout in API client
- Reduce document size
- Split large documents

### Ollama Not Running

**Error**: `Ollama is not running`

**Solutions:**

```bash
# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Start Ollama service
ollama serve

# Pull model
ollama pull llama3.2
```

## Related Documentation

- [Architecture](Architecture)
- [AWS Integration](AWS-Integration)
- [Configuration](Configuration)
- [Operations](Operations)
