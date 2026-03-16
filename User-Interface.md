# User Interface

This page provides visual documentation of the HealthWeave application interface and user experience.

## Main Screen

The HealthWeave landing page provides a clean, intuitive interface for uploading medical documents and initiating analysis.

![Main Screen](images/main-screen.png)

## Document Upload & Analysis

### Uploading Documents

Users can upload multiple medical documents simultaneously. The system accepts various document types including PDFs, lab results, imaging reports, and clinical notes.

![Documents Being Analyzed](images/documents-being-analyzed.png)

### Analysis Process

Once documents are uploaded, HealthWeave processes them through specialized AI prompts to extract and synthesize clinical information across multiple medical specialties.

## AI Analysis Results

The AI synthesis engine generates comprehensive clinical insights, including:

- **Executive Summary**: High-level overview of findings
- **Cross-Specialty Findings**: Connections identified across medical domains
- **Genotype-Phenotype Correlation**: Genetic-clinical relationships
- **Medication Analysis**: Drug interactions and pharmacogenomic insights
- **Clinical Recommendations**: Evidence-based next steps
- **Surveillance Plan**: Coordinated monitoring recommendations

### Analysis Rendering Examples

![AI Rendering 1](images/AI-rendering-1.png)

_Example of comprehensive clinical analysis with cross-specialty findings_

![AI Rendering 2](images/AI-rendering-2.png)

_Detailed medication analysis and interaction assessment_

![AI Rendering 3](images/AI-rendering-3.png)

_Clinical recommendations and surveillance planning_

## System Architecture Views

### Frontend Architecture

The frontend is built with Next.js and provides a responsive, modern user interface.

![Frontend Architecture](images/frontend.png)

### Backend Architecture

The backend API handles document processing, AI analysis orchestration, and report generation.

![Backend Architecture](images/backend.png)

## User Workflow

1. **Upload Documents**: Drag and drop or select medical documents
2. **Add Context**: Optionally provide patient context or specific questions
3. **Analysis**: HealthWeave processes documents through specialized AI prompts
4. **Review Results**: Comprehensive analysis displayed with actionable insights
5. **Download Report**: Generate and download a professional PDF report

## Local-Only / Privacy Mode

Privacy-conscious users can enable **Local-only analysis** before submitting documents. When enabled:

- Analysis runs entirely using Ollama on the device or local server
- No data is sent to AWS Bedrock or cloud AI services
- Requires [Ollama](https://ollama.ai) to be installed and running locally

The option appears as a checkbox on the upload form: *"Local-only analysis (Privacy mode)"* with the explanation: *"Analyze entirely on this device using Ollama. No data is sent to AWS or cloud AI services."*

**Resource limits:** The backend detects your machine’s capability (RAM/CPU) and applies safe limits for local runs: maximum number of documents, total upload size, and context length. If you hit a limit, the app will ask you to use fewer or shorter documents or to switch to cloud analysis. Only one local-only analysis runs at a time to avoid overloading the machine. See [Configuration](Configuration#ai-mode-and-local-llm) for tier behavior and optional env overrides.

## Report History

The **Past Reports** button (top-right of the header) opens a list of all previous analyses. From there you can reopen any past report or download its PDF without re-uploading documents.

See [Report History](Report-History) for full details.

## Key Interface Features

- **Drag-and-Drop Upload**: Easy document submission
- **Saved Patient Context**: Patient context is saved per user and pre-filled automatically on return visits
- **Local-Only / Privacy Mode**: Optional toggle for analysis without cloud AI (Ollama only)
- **Real-Time Progress**: Visual feedback during analysis
- **Structured Results**: Organized display of clinical findings
- **PDF Export**: Professional report generation
- **Report History**: Browse, view, and download past analyses from the header
- **Responsive Design**: Works on desktop and mobile devices

---

For technical details about the architecture, see [Architecture](Architecture).

For setup instructions, see [Getting Started](Getting-Started).
