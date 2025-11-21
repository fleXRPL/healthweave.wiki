# AI Decision Engine

The AI Decision Engine is the core intelligence of HealthWeave, responsible for analyzing medical documents and generating clinical insights.

## Overview

The AI Decision Engine uses advanced language models (Claude 3.5 Sonnet) to:

- Analyze medical documents (lab results, imaging, clinical notes)
- Synthesize findings across multiple documents
- Generate specialist-level clinical interpretations
- Provide evidence-based recommendations
- Identify clinical correlations and patterns

## Architecture

```
Document Input
    │
    ├─→ Text Extraction
    │   └─→ PDF/Image/Text Processing
    │
    ├─→ Context Assembly
    │   ├─→ Document Contents
    │   ├─→ Patient Context
    │   └─→ Document Metadata
    │
    └─→ AI Analysis
        ├─→ System Prompt (Clinical Framework)
        ├─→ User Message (Documents + Context)
        └─→ Claude 3.5 Sonnet
            │
            └─→ Structured Analysis
                ├─→ Executive Summary
                ├─→ Key Findings
                ├─→ Clinical Correlations
                ├─→ Recommendations
                └─→ Uncertainties
```

## Clinical Analysis Framework

### Core Responsibilities

1. **Clinical Synthesis**

   - Integrate findings from multiple documents
   - Create coherent clinical picture
   - Identify relationships between findings

2. **Pattern Recognition**

   - Detect trends across time periods
   - Identify correlations between test types
   - Recognize disease progression patterns

3. **Risk Stratification**

   - Distinguish urgent from routine findings
   - Prioritize clinical concerns
   - Identify immediate action items

4. **Clinical Interpretation**

   - Explain what findings mean clinically
   - Provide context for abnormal values
   - Connect findings to patient conditions

5. **Evidence-Based Recommendations**
   - Align with medical guidelines
   - Provide actionable guidance
   - Suggest appropriate follow-up

## System Prompt Structure

The system prompt defines the AI's role and capabilities:

### Role Definition

```
You are an expert clinical analyst with deep expertise
across multiple medical specialties.
```

### Clinical Framework

- Data Integration guidelines
- Clinical Interpretation principles
- Risk Assessment methodology
- Specialty-specific considerations

### Response Structure

- Executive Summary format
- Key Findings organization
- Recommendations format
- Limitations acknowledgment

## Document Processing

### Document Types Supported

1. **Laboratory Results**

   - Blood tests
   - Metabolic panels
   - Complete blood counts
   - Specialized tests

2. **Imaging Studies**

   - Ultrasound
   - CT scans
   - MRI
   - X-rays
   - Elastography

3. **Clinical Notes**

   - Progress notes
   - Visit summaries
   - Physician notes

4. **Pathology Reports**

   - Biopsy results
   - Histology reports

5. **Genetic Tests**
   - Variant analysis
   - Genetic panels

### Text Extraction

**PDF Documents:**

- Uses pdfjs-dist for text extraction
- Handles multi-page documents
- Cleans OCR artifacts
- Preserves structure

**Images:**

- Production: AWS Textract
- Development: Placeholder text

**Text Files:**

- Direct UTF-8 reading

## Analysis Process

### 1. Document Preparation

```typescript
// Extract text from documents
const documentContents = new Map<string, string>();
for (const doc of documents) {
  const content = await storageService.extractTextContent(
    doc.s3Key,
    doc.fileType,
  );
  documentContents.set(doc.id, content);
}
```

### 2. Context Assembly

```typescript
// Build user message with:
// - Document contents
// - Patient context (if provided)
// - Document metadata
const userMessage = buildUserMessage(
  documents,
  documentContents,
  patientContext,
);
```

### 3. AI Invocation

```typescript
// Invoke Claude with:
// - System prompt (clinical framework)
// - User message (documents + context)
// - Model parameters
const analysis = await bedrockService.analyzeHealthData(
  documents,
  documentContents,
  patientContext,
);
```

### 4. Response Parsing

```typescript
// Parse structured markdown response:
// - Extract Executive Summary
// - Extract Key Findings
// - Extract Recommendations
// - Extract Correlations
const report = parseAnalysisResponse(analysis);
```

## Response Format

The AI generates structured markdown:

```markdown
## Executive Summary

[2-4 sentences with critical findings and implications]

## Key Findings

1. **Finding Category**: Specific details with clinical context
2. **Another Finding**: Details with interpretation

## Clinical Correlations

[Relationships between findings across documents]

## Recommendations

1. Immediate action (if needed)
2. Follow-up testing
3. Specialist referral

## Uncertainties and Limitations

[What's unclear or needs more information]
```

## Specialty Considerations

The AI is trained to consider:

- **Cardiology**: Ejection fraction, wall motion, valvular function
- **Hepatology**: Liver enzymes, fibrosis scores, elastography
- **Oncology**: Tumor markers, staging, treatment response
- **Endocrinology**: Hormone levels, metabolic parameters
- **Nephrology**: Renal function, electrolytes, proteinuria
- **Hematology**: Complete blood counts, coagulation studies
- **Pulmonology**: Spirometry, imaging, blood gases
- **Neurology**: Imaging findings, functional assessments
- **Genetics**: Variant analysis, inheritance patterns

## Quality Assurance

### Accuracy Requirements

- Only cite findings from source documents
- Distinguish documented findings from interpretations
- Acknowledge limitations and uncertainties
- Never invent or hallucinate results

### Safety Considerations

- Emphasize findings requiring immediate attention
- Highlight critical values
- Recommend specialist consultation when needed
- Maintain appropriate clinical tone

### Clinical Relevance

- Focus on findings impacting patient care
- Explain clinical significance
- Connect findings to patient's overall health
- Provide context for known conditions

## Fallback Mechanisms

### Primary: AWS Bedrock (Claude)

- HIPAA-compliant
- Production-grade accuracy
- Zero data retention

### Fallback 1: Anthropic API

- Direct API access
- Same model (Claude)
- Requires API key

### Fallback 2: Ollama (Local)

- Free, local LLM
- Development/testing
- Requires Ollama installation

## Performance Optimization

### Token Management

- Max tokens: 4096
- Efficient prompt construction
- Document chunking for large files

### Caching

- Consider caching similar analyses
- Store parsed results
- Reduce redundant AI calls

### Async Processing

- For large documents
- Queue-based processing
- Webhook notifications

## Monitoring

### Key Metrics

- Analysis completion time
- Token usage
- Error rates
- Fallback usage

### Logging

```typescript
logger.info("Health data analysis completed", {
  documentCount: documents.length,
  hasContext: !!patientContext,
  model: "claude-3-5-sonnet",
  duration: analysisTime,
});
```

## Related Documentation

- [Bedrock Integration](Bedrock-Integration)
- [Architecture](Architecture)
- [Configuration](Configuration)
- [Best Practices](Best-Practices)
