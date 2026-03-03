# HealthWeave Local‑First Architecture

## Executive Summary

HealthWeave is pivoting from a cloud‑hosted data model to a **local‑first, client‑sovereign architecture**. Instead of storing Protected Health Information (PHI) in HealthWeave‑controlled cloud databases, the **user’s device is the authoritative data store**. Claude and other AI models act as a **stateless reasoning layer**, invoked on demand against locally assembled context and configured for zero data retention.

This shift:

- Eliminates most HIPAA infrastructure burden associated with hosting PHI.
- Removes per‑user cloud storage and long‑term compute costs.
- Positions HealthWeave as a **trust‑maximizing health assistant** where “your data never leaves your device; the intelligence comes to you.”

The core insight: **HealthWeave does not need to store health data to deliver value – it needs to reason over it.** Data lives with the user; reasoning lives in the cloud (or on local models), strictly separated.

## Why This Pivot, Why Now

The original AWS architecture (Bedrock, S3, DynamoDB, Cognito, LocalStack) was technically sound for a hosted, HIPAA‑compliant backend. However, for an early‑stage product, three forces make a local‑first model clearly preferable:

- **Regulatory surface area**: Every byte of PHI stored in the cloud requires BAAs, retention/deletion policies, breach protocols, and audit infrastructure. If HealthWeave never takes custody of PHI, most of this disappears.
- **Infrastructure economics**: Hosted architectures scale costs linearly with users (storage, I/O, compute). Local‑first shifts those costs to the edge; **marginal cost per user trends toward zero** for the platform operator.
- **User trust and positioning**: Privacy‑aware patients increasingly ask where their data lives. A credible, verifiable “on‑device first” stance is a strong differentiator in a cloud‑saturated health AI landscape.

## Local‑First Architecture Overview

### Guiding Principle

- The **user’s device is the source of truth**.
- HealthWeave’s application layer:
  - Reads records from local storage.
  - Assembles context‑appropriate prompts.
  - Sends those prompts to an AI model via a zero‑retention API.
  - Renders responses locally and (optionally) persists synthesized artifacts **only on the device**.
- No PHI is stored, logged, or retained on HealthWeave‑controlled servers.

### Data Residency

Depending on platform, health data resides in:

- **iOS / macOS**
  - Apple HealthKit: vitals, labs, medications, activity.
  - App‑sandboxed document storage and Files app integrations for imported PDFs (labs, notes, imaging summaries).
- **Web / Desktop**
  - Local filesystem, IndexedDB, or SQLite – all **client‑side**, never synced to a HealthWeave server.
- **Imported documents**
  - Kept as local files and processed in‑memory at analysis time.

Users may choose to sync via **their own iCloud, Google Drive, or other personal cloud**. That sync is user‑controlled and outside HealthWeave’s custodial boundary – and therefore outside its PHI‑hosting obligations.

### AI Interaction Model

When a user requests analysis:

1. The app retrieves relevant local health records (e.g., recent labs, meds, symptoms).
2. It constructs a **minimal PHI** prompt containing only what is necessary to answer the question.
3. The prompt is sent to Claude (via the Anthropic API) with **zero‑data‑retention** configured.
4. The response is rendered locally and, if the user chooses, saved as a local annotation or PDF.
5. No PHI is persisted on any HealthWeave‑controlled backend.

Claude operates as a **stateless reasoning engine**: the application supplies context; the model returns analysis. This mirrors Apple’s on‑device intelligence model – reasoning over local data without becoming its custodian.

### Local‑First Architecture Diagram

```mermaid
flowchart LR
    %% Style groups
    classDef device fill:#E3F2FD,stroke:#1565C0,stroke-width:1px,color:#0D47A1;
    classDef service fill:#F1F8E9,stroke:#558B2F,stroke-width:1px,color:#33691E;
    classDef external fill:#FFF3E0,stroke:#EF6C00,stroke-width:1px,color:#E65100;
    classDef storage fill:#F3E5F5,stroke:#6A1B9A,stroke-width:1px,color:#4A148C;

    subgraph UserDevice["User Device (Authoritative Data Store)"]
        HK[Health Data (HealthKit / Google Fit / Local DB)]:::storage
        DOCS[Local Documents (PDFs, Notes)]:::storage
        APP[HealthWeave App<br/>(SwiftUI / Web Client)]:::device
        REPORTS[Local Reports & Annotations<br/>(PDF, cached insights)]:::storage
    end

    subgraph AICloud["AI Reasoning (Stateless)"]
        CLAUDE[Claude / Other Model<br/>(Anthropic API, zero-retention)]:::service
    end

    subgraph UserCloud["User-Controlled Cloud (Optional)"]
        ICLOUD[iCloud / CloudKit / Drive<br/>(User's own account)]:::external
    end

    %% Data assembly on device
    HK --> APP
    DOCS --> APP
    REPORTS --> APP

    %% Prompt construction and call
    APP -->|Constructs minimal‑PHI prompt| PROMPT[(Prompt Payload)]:::service
    PROMPT -->|HTTPS (zero‑retention)| CLAUDE
    CLAUDE -->|Analysis response| APP

    %% Local output
    APP -->|Render insights| REPORTS

    %% Optional sync (user-controlled)
    REPORTS <--> ICLOUD

    %% Notes
    class UserDevice device;
    class AICloud service;
    class UserCloud external;
```

## iOS Implementation Path

iOS is the reference implementation for HealthWeave’s local‑first design, leveraging Apple’s native health infrastructure.

| Component        | Implementation                                                                |
| ---------------- | ----------------------------------------------------------------------------- |
| Health data      | HealthKit – vitals, labs, medications, activity (already sandboxed on device) |
| Document storage | App‑sandboxed local files + Files app integration for imported lab PDFs       |
| AI layer         | Anthropic API via `URLSession`; prompt construction and rendering in SwiftUI  |
| Report output    | Local PDF generation via `PDFKit`; no server‑side rendering                   |
| User auth        | Sign in with Apple; no HealthWeave‑managed identity system                    |
| Optional sync    | CloudKit (user’s own iCloud); HealthWeave never touches the sync layer        |

For many mobile‑first use cases, this removes the need for a dedicated backend API entirely; the app can talk directly to the Anthropic API and any optional telemetry endpoints that **do not contain PHI**.

## What Gets Eliminated from the Original Architecture

Under the local‑first model, these AWS components from the original design are no longer core requirements:

- **Amazon S3** – per‑user document storage buckets.
- **Amazon DynamoDB** – report persistence and audit log tables.
- **Amazon Cognito** – user identity and JWT management.
- **AWS Bedrock** – Claude access (replaced by direct Anthropic API calls).
- **LocalStack** – local AWS emulation for development.

The Node.js / Express backend shrinks to:

- Optional **non‑PHI services** (e.g., configuration, feature flags, release channels).
- Optional analytics or telemetry streams that never include PHI.

For an iOS‑first MVP, the backend can be minimized or omitted entirely.

## HIPAA and Compliance Implications

The local‑first model does not eliminate the need to think about regulation, but it **dramatically narrows the scope**.

| Obligation                      | Status Under Local‑First Model                                                                            |
| ------------------------------- | --------------------------------------------------------------------------------------------------------- |
| PHI at rest (cloud)             | Eliminated – PHI resides on the user’s device, not HealthWeave infrastructure.                            |
| PHI in transit                  | Minimized – prompts should avoid unnecessary identifiers and use abstraction where clinically acceptable. |
| BAA with AWS                    | No longer required – HealthWeave is not hosting PHI on AWS.                                               |
| BAA with Anthropic              | To be evaluated – may be required if prompts contain PHI; zero‑retention is a key mitigation.             |
| Audit logging (server‑side)     | Simplified – logs can be local/device‑scoped; no centralized PHI audit store.                             |
| Breach notification (cloud PHI) | Greatly reduced – there is no HealthWeave‑controlled PHI datastore to breach.                             |
| Data deletion / portability     | Trivial – users delete/move their own local files; HealthWeave doesn’t own a central copy.                |

### PHI in Prompts

Even with local‑first storage, prompts may contain PHI. Prompt construction should:

- Prefer **relative dates** over exact birthdates when safe.
- Use ranges (e.g., “A1c in the 7–8% range”) instead of unnecessary precision.
- Omit identifiers that are not relevant to the clinical reasoning task.

This is a **design discipline**, not an infrastructure feature, and further reduces regulatory exposure.

## Competitive Positioning

The local‑first architecture is both a technical simplification and a **market narrative**:

- Most health AI platforms say: _“Trust us with your data.”_
- HealthWeave instead says: _“Your data never leaves your device. We bring the intelligence to you.”_

High‑level comparison:

| Attribute          | HealthWeave (Local‑First)                      | Typical Competitor                                |
| ------------------ | ---------------------------------------------- | ------------------------------------------------- |
| Data custody       | User owns and controls all data on‑device      | Vendor‑hosted PHI in proprietary cloud databases  |
| HIPAA liability    | Minimal – no hosted PHI                        | Full BAA and infrastructure burden                |
| Infra cost profile | Near‑zero marginal cost per additional user    | Costs scale linearly with users and data volume   |
| User trust         | Verifiable privacy (no server PHI)             | Requires trust in vendor controls and disclosures |
| Regulatory risk    | Lower – no centralized PHI datastore to breach | Higher – central, breach‑prone PHI stores         |
| AI model choice    | Any API‑accessible (or local) model            | Often locked to provider‑specific stacks          |

## Development Roadmap

### Phase 1 – Local‑First Foundation

- Ship an iOS app with:
  - HealthKit integration for labs, vitals, medications, and activity.
  - Local document import and storage for PDFs and clinical notes.
  - Direct Anthropic API integration via `URLSession` (no backend intermediary).
  - Local PDF report generation (PDFKit).
  - Sign in with Apple for basic identity.

### Phase 2 – Intelligence Layer

- Build a structured prompt‑construction layer that assembles context from local records.
- Support multi‑document synthesis across time (labs, notes, imaging).
- Add specialty‑aware modes (cardiology, endocrinology, genetics, etc.).
- Implement PHI‑minimizing prompt templates.

### Phase 3 – UX and Sharing

- Doctor‑ready PDF reports generated and shared **locally** (email, AirDrop, portal upload).
- Optional CloudKit sync for cross‑device continuity, fully under the user’s iCloud account.
- On‑device annotation and longitudinal trend views over local time‑series data.
- Export flows (e.g., FHIR bundles) for EHR integration initiated directly from the device.

## Strategic Implications

### IP Ownership

- HealthWeave’s IP resides in:
  - Prompt engineering and clinical reasoning logic.
  - UX that makes complex health data legible and actionable.
  - Orchestration patterns between local data stores and AI models.
- Because HealthWeave **does not own a central PHI dataset**, there is no ambiguity between “data asset” and “product IP” – simplifying both governance and partnership discussions.

### Path to Market

- A small team (or solo developer) can ship a clinically useful MVP as:
  - A single Swift project.
  - A Claude (Anthropic) API key.
  - No managed AWS infrastructure or BAA negotiation required for the first test users.

### Acquisition and Partnership

- Many potential acquirers (EHR vendors, health systems, consumer health platforms) already own mature data infrastructure.
- What they often lack is **clinical AI orchestration and UX** – exactly what HealthWeave builds.
- A product without a burdensome PHI data warehouse can be **cleaner to acquire**, since it avoids migrating or inheriting sensitive datasets and associated liabilities.

## Open Questions and Design Decisions

Key items to resolve as the architecture evolves:

| Question             | Considerations                                                                                                    |
| -------------------- | ----------------------------------------------------------------------------------------------------------------- |
| BAA with Anthropic?  | Required if prompts routinely contain PHI for commercial deployments; evaluate zero‑retention vs. BAA.            |
| Offline capability?  | Support partial offline (local browsing + cached reports); AI reasoning still requires connectivity.              |
| Cross‑device sync?   | CloudKit is natural for Apple ecosystems; decide whether HealthWeave orchestrates this or leaves it user‑managed. |
| Web / Android story? | Web can use IndexedDB/SQLite; Android can use local files and Google Fit – all still local‑first.                 |
| Regulatory class?    | AI outputs may qualify as clinical decision support; SaMD / FDA 510(k) status must be evaluated pre‑launch.       |

## Conclusion

The local‑first pivot is a **clarification**, not a retreat. The original cloud‑hosted architecture was ambitious and technically sound, but it solved a harder infrastructure problem than necessary for HealthWeave’s core value proposition.

By treating the user’s device as the authoritative data store and Claude as a stateless reasoning engine, HealthWeave becomes:

- Simpler to build.
- Cheaper to operate.
- Easier to trust.
- Cleaner to commercialize or eventually exit.

HealthWeave is, at its core, a **clinical intelligence layer** that makes any patient’s existing health data – wherever it lives – legible, actionable, and doctor‑ready, **without ever taking custody of it**.
