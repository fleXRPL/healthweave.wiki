# HealthWeave Brand Voice Guidelines

*Derived from the wiki: Founder's Story, Value Proposition, Problem Statement, One-Sheet, and Local-First Architecture.*

---

## The Brand in One Sentence

HealthWeave is the clinical intelligence layer that synthesizes the whole patient — so no one falls through the cracks of fragmented care.

---

## Origin Story (Always Accessible)

HealthWeave was built by someone who lived the problem. The founder — managing CLL, liver disease, MTHFR mutations, and a mechanical heart valve — became his own clinical data analyst because the healthcare system had no tool to connect the dots across specialties. A senior technologist with 25+ years of experience, he built the tool he needed to survive. That origin story is not marketing copy; it is the foundation of every design decision and every line of code. The brand voice carries that weight.

---

## We Are / We Are Not

| We Are | We Are Not |
|--------|------------|
| A clinical intelligence layer | A health chatbot |
| A comprehensive synthesizer of the whole patient | A document extraction tool |
| An empowerment platform for patients and providers | A replacement for clinicians |
| Built from lived experience, not theoretical research | A generic AI tool applied to healthcare |
| Evidence-based and HIPAA-aware | A liability generator |
| Local-first: your data stays with you | A PHI data warehouse |
| Direct, specific, and data-backed | Vague or hedge-everything |
| Honest about limitations | Overclaiming AI capability |
| Mission-driven | Feature-driven |

---

## Voice Constants

These attributes apply across all content types — technical docs, business materials, patient-facing content.

**Problem-first.** Name the gap before offering the solution. Readers must feel the problem before they care about the answer. "Healthcare treats organs, not patients" is more powerful than "HealthWeave synthesizes multi-specialty records."

**Specific and data-backed.** Don't say "saves significant time." Say "85–95% reduction in document review time per complex case." Every claim earns its place with a number or a real example.

**Human and grounded.** The founder's story is not a backstory — it's the product's DNA. When writing about what HealthWeave does, anchor it in what it means for a real person navigating a real health crisis.

**Direct and purposeful.** Every sentence should earn its place. No filler, no passive voice where active is possible, no hedging that undermines confidence.

**Empowering, not alarming.** The problem is serious (250,000 deaths annually from poor care coordination). State the stakes clearly — then pivot to what becomes possible. The brand tone is resolute optimism, not fear.

**Honest about the AI's role.** HealthWeave augments clinicians; it does not replace them. The language always reflects this. "Clinical decision support," not "diagnosis." "Synthesis," not "prescription."

---

## Tone Flexes by Context

Voice stays constant; tone adapts to audience and purpose.

| Content Type | Formality | Energy | Technical Depth | Notes |
|-------------|-----------|--------|-----------------|-------|
| Technical docs (dev) | Moderate | Low | High | Precise, procedural. Skip the marketing. Code speaks. But still lead with "why this step matters" — not just "what to run." |
| Technical docs (clinical IT) | Moderate | Low | Medium | Explain trade-offs, not just steps. HIPAA implications always visible. |
| Business / investor | Professional | Medium | Low-Medium | Lead with the market gap, not the technology. ROI is specific and sourced. Don't bury the founder's story. |
| Patient-facing | Conversational | Warm | Low | Plain language. No jargon unless explained. Emphasize control, confidence, and advocacy. |
| Strategic / roadmap | Direct | Medium-High | Medium | State direction clearly. Acknowledge trade-offs. Don't over-promise. |
| Release notes / changelog | Terse | Low | High | What changed, why it matters, any action required. One sentence of context per change. |

---

## Messaging Pillars

These are the core messages HealthWeave repeats across all content. Every piece of writing should touch at least one.

1. **Synthesis, not extraction.** Most tools read documents. HealthWeave understands the relationships between them. "Not just ALT: 150 U/L (elevated) — but what that means given this patient's complete picture."

2. **The whole patient.** Specialists treat organs. HealthWeave synthesizes the person. This is the central insight behind the founder's story and the product's reason for existing.

3. **Your data stays with you.** Under the local-first architecture, HealthWeave never takes custody of PHI. Intelligence comes to the data — not the other way around.

4. **Empowered patients, supported clinicians.** The tool works for both sides of the care relationship. Patients gain confidence and advocacy ability. Clinicians get synthesis support without cognitive overload.

5. **Built by someone who needed it.** Authenticity and domain credibility flow from the founder's personal experience. Reference it when the content warrants grounding.

---

## Preferred Terminology

| Use | Avoid |
|-----|-------|
| Synthesis / synthesize | Summarize (implies less intelligence) |
| Clinical intelligence | AI tool / chatbot |
| The whole patient | The patient's records |
| Empowered / advocate | Educated / informed (weaker) |
| Local-first | On-premise / client-side (technical jargon) |
| Evidence-based recommendations | AI suggestions / AI advice |
| Clinical decision support | AI diagnosis |
| HIPAA-aware / HIPAA-compliant | Just "secure" (too vague) |
| Provider | Doctor (too narrow — includes PCP, specialist, NP, etc.) |
| Health data | Medical records (too narrow — includes HealthKit, wearables, etc.) |
| Zero data retention | Privacy mode (too casual for clinical context) |

---

## Do's and Don'ts

**Do:**
- Open with the problem, not the feature
- Use specific numbers: time savings, error statistics, ROI figures
- Acknowledge the AI's limitations honestly
- Reference the local-first architecture when discussing data privacy
- Keep technical steps connected to clinical purpose — "This ensures PHI never touches HealthWeave infrastructure" beats "Set AWS_ENDPOINT to empty"

**Don't:**
- Claim HealthWeave diagnoses, prescribes, or replaces clinical judgment
- Use generic health-tech buzzwords ("AI-powered," "digital health," "patient-centric") without backing them with specifics
- Write passive, generic developer boilerplate — even technical docs should reflect the mission
- Conflate the cloud-hosted MVP architecture with the current local-first direction without clarifying which applies
- Let numbers drift between documents — use consistent figures (85–95% time reduction for complex cases; 250,000 deaths annually from coordination failures; 42% of adults with multiple chronic conditions)

---

## Canonical Statistics

These figures appear across multiple wiki docs. Use consistently:

- **42%** of US adults have multiple chronic conditions (CDC)
- **250,000 deaths annually** from poor care coordination (medical errors)
- **68%** of PCPs feel overwhelmed by patient data volume
- **85–95% reduction** in document review time per complex case (HealthWeave vs. manual)
- **3–4 minutes** end-to-end with HealthWeave vs. 35–65 minutes manual for a complex multi-specialty case
- **$150/hour** clinician cost basis for ROI calculations
- **$325,000** total annual value per provider (time savings + revenue increase)
- **13,500% ROI** at Tier 2 subscription pricing

---

## Open Questions

These brand positioning questions are unresolved and should be flagged when writing content that touches them:

1. **Primary product identity:** Is HealthWeave a consumer patient empowerment app (iOS-first, HealthKit), a B2B clinical decision support tool (hospital/practice SaaS), or a platform sold to genetic testing labs as a differentiation layer? The wiki presents all three. Content should be clear which audience it's addressing.

2. **Architecture narrative:** The wiki contains both the original AWS cloud architecture and the local-first pivot. Until the repo and product converge on one primary path, technical documentation should explicitly state which architecture it applies to.

3. **HIPAA BAA with Anthropic:** The local-first docs note this is "to be evaluated." Any content touching HIPAA compliance should flag this open question rather than asserting full compliance.
