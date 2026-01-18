# Local LLM Selection Guide for HealthWeave

## Development System Specifications

| Component   | Specification        |
| ----------- | -------------------- |
| **Machine** | Mac Studio 2022      |
| **Chip**    | Apple M1 Max         |
| **Memory**  | 32 GB Unified Memory |
| **OS**      | macOS Sequoia 15.7.2 |

The M1 Max's unified memory architecture provides excellent memory bandwidth for LLM inference, making it well-suited for running larger local models than typical systems with equivalent RAM.

---

## Medical-Specific Models (Recommended First)

For HealthWeave's clinical document synthesis use case, **medical-specific models should be prioritized** over general-purpose models when available. These models are fine-tuned on medical literature, clinical notes, and healthcare data.

### Medical Models Available on Ollama (Official)

| Model                                                    | Size    | Ollama Page | Best For                                              |
| -------------------------------------------------------- | ------- | ----------- | ----------------------------------------------------- |
| **[meditron:7b](https://ollama.com/library/meditron)**   | ~3.8 GB | Official ✅ | Medical exam QA, differential diagnosis, disease info |
| **[medllama2:7b](https://ollama.com/library/medllama2)** | ~3.8 GB | Official ✅ | Medical Q&A, open-source medical dataset trained      |

> **Note**: These models don't appear in the main [ollama.com/search](https://ollama.com/search) results due to lower pull counts, but they ARE official Ollama library models.

### Why Medical Models Matter

1. **Domain Vocabulary**: Pre-trained on medical terminology, drug names, gene symbols, and clinical abbreviations
2. **Clinical Reasoning**: Fine-tuned on diagnostic reasoning and treatment protocols
3. **Citation Awareness**: Better at referencing medical databases (ClinVar, OMIM, PubMed)
4. **Guideline Knowledge**: Trained on ACMG, NCCN, AHA, and other clinical guidelines
5. **Safety Considerations**: More likely to include appropriate clinical disclaimers

### Installation Commands

```bash
# Medical-specific models (try these first!)
ollama pull meditron:7b
ollama pull medllama2:7b
ollama pull biomistral:7b

# Check what's available
ollama list
```

### ⚠️ Important Note on Medical Models

While medical-specific models excel at clinical terminology and reasoning, they are often **smaller (7B parameters)** due to training data licensing and compute constraints. For complex multi-document synthesis, you may need to balance:

- **Medical models (7B)**: Better domain knowledge, may struggle with complex synthesis
- **General models (14B-32B)**: Stronger reasoning/synthesis, less medical-specific training

**Recommended Strategy**: Test both and compare output quality for your specific use case.

---

## Model Selection Hierarchy

Based on the system specifications and HealthWeave's medical document synthesis requirements, here is the recommended model hierarchy:

### Recommended Models for 32GB M1 Max

| Model                                                           | Size   | Fit                 | Use Case                                      |
| --------------------------------------------------------------- | ------ | ------------------- | --------------------------------------------- |
| **[meditron:latest](https://ollama.com/library/meditron)** 🏥   | 3.8 GB | ✅ **Medical**      | Differential diagnosis, medical exam QA       |
| **[medllama2:latest](https://ollama.com/library/medllama2)** 🏥 | 3.8 GB | ✅ **Medical**      | Medical Q&A, health information               |
| **qwen2.5:32b** ⭐                                              | 19 GB  | ✅ **Best general** | Complex multi-doc synthesis, strong reasoning |
| gemma2:27b                                                      | 15 GB  | ✅ Great            | Excellent reasoning, Google's best            |
| qwen2.5:14b                                                     | 9 GB   | ✅ Good             | Faster inference, solid quality               |
| ministral-3:latest                                              | 6 GB   | ✅ Works            | Quick testing                                 |
| mistral:latest                                                  | 4.4 GB | ✅ Works            | Lightweight fallback                          |
| llama3.2:latest                                                 | 2 GB   | ⚠️ Limited          | Too small for complex synthesis               |

🏥 = Medical-specific model ([Official Ollama library](https://ollama.com/search))

### Currently Installed Models (Your System)

```
NAME                  SIZE      USE CASE
meditron:latest       3.8 GB    🏥 Medical-specific (official Ollama)
medllama2:latest      3.8 GB    🏥 Medical Q&A (official Ollama)
qwen2.5:14b           9.0 GB    ⭐ Good general balance
gemma2:27b            15 GB     ⭐ Excellent reasoning
qwen2.5:32b           19 GB     ⭐ Best general synthesis
ministral-3:latest    6.0 GB    Quick testing
mistral:latest        4.4 GB    Lightweight fallback
llama3.2:latest       2.0 GB    Too small for complex synthesis
```

**You have an excellent model set!** Both medical-specific models AND strong general models installed.

---

## Primary Recommendation: Qwen2.5:32b

### Installation

```bash
ollama pull qwen2.5:32b
```

### Configuration in `bedrock.ts`

```typescript
model: 'qwen2.5:32b',
```

### Why Qwen2.5:32b for HealthWeave

1. **Superior Instruction Following**

   - Critical for mandatory citation requirements in medical analysis
   - Better adherence to complex, multi-section output formats
   - More consistent structured output (Executive Summary, Key Findings, etc.)

2. **Enhanced Medical Reasoning**

   - Stronger cross-document correlation capabilities
   - Better pattern recognition across multiple health documents
   - More accurate clinical interpretation

3. **Citation Quality**

   - Better at generating properly formatted citations (PMID, ClinVar, etc.)
   - More consistent application of citation rules across the report
   - Closer to Claude-quality output for local testing

4. **Optimal Resource Utilization**

   - ~20GB model leaves ~12GB for OS and applications
   - M1 Max memory bandwidth ensures smooth inference
   - No system crashes or slowdowns during extended use

5. **Context Window**
   - Supports large context windows (configured at 32K tokens)
   - Essential for multi-document medical synthesis
   - Can process 15-25 medical documents simultaneously

---

## Model Comparison for Medical Synthesis Tasks

### Key Requirements for HealthWeave

| Requirement                   | Meditron   | MedLlama2  | Qwen2.5:32b | Gemma2:27b |
| ----------------------------- | ---------- | ---------- | ----------- | ---------- |
| **Medical terminology**       | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐    | ⭐⭐⭐     |
| **Clinical guidelines**       | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐   | ⭐⭐⭐      | ⭐⭐⭐     |
| **Citation formatting**       | ⭐⭐⭐⭐   | ⭐⭐⭐     | ⭐⭐⭐⭐    | ⭐⭐⭐⭐   |
| Complex instruction following | ⭐⭐⭐     | ⭐⭐⭐     | ⭐⭐⭐⭐⭐  | ⭐⭐⭐⭐⭐ |
| Multi-document synthesis      | ⭐⭐⭐     | ⭐⭐⭐     | ⭐⭐⭐⭐⭐  | ⭐⭐⭐⭐⭐ |
| Structured output             | ⭐⭐⭐     | ⭐⭐⭐     | ⭐⭐⭐⭐⭐  | ⭐⭐⭐⭐⭐ |
| Inference speed               | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐      | ⭐⭐⭐     |
| Memory usage                  | 3.8 GB     | 3.8 GB     | 19 GB       | 15 GB      |

### Medical vs General Model Trade-offs

| Aspect                     | Medical Models (7B)                          | General Models (14B-32B)            |
| -------------------------- | -------------------------------------------- | ----------------------------------- |
| **Domain knowledge**       | ✅ Excellent - trained on PubMed, guidelines | ⚠️ Good - general medical awareness |
| **ACMG/NCCN guidelines**   | ✅ Explicit training                         | ⚠️ May know, less reliable          |
| **ClinVar/OMIM citations** | ✅ Familiar with format                      | ⚠️ Can generate, may hallucinate    |
| **Drug interactions**      | ✅ PharmGKB-aware                            | ⚠️ General awareness                |
| **Complex reasoning**      | ⚠️ Limited by size                           | ✅ Strong multi-step reasoning      |
| **Multi-doc synthesis**    | ⚠️ May miss connections                      | ✅ Better pattern recognition       |
| **Structured output**      | ⚠️ Sometimes inconsistent                    | ✅ Better format adherence          |
| **Inference speed**        | ✅ Fast (~4GB)                               | ⚠️ Slower (~20GB)                   |

### Recommended Testing Strategy

```bash
# You already have these installed! Run comparison tests:

# Test 1: Medical model for clinical accuracy
ollama run meditron:latest

# Test 2: General model for synthesis capability
ollama run qwen2.5:32b

# Compare outputs on same document set
# Look for: citation accuracy, guideline references, synthesis quality
```

### Performance Trade-offs

| Model                | Quality      | Speed    | Memory |
| -------------------- | ------------ | -------- | ------ |
| **qwen2.5:32b**      | Best general | Moderate | 19 GB  |
| **gemma2:27b**       | Excellent    | Moderate | 15 GB  |
| **meditron:latest**  | Best medical | Fast     | 3.8 GB |
| **medllama2:latest** | Good medical | Fast     | 3.8 GB |
| qwen2.5:14b          | Good         | Fast     | 9 GB   |

---

## Medical Model Deep Dive

### Meditron (Official Ollama)

**Ollama Page**: [ollama.com/library/meditron](https://ollama.com/library/meditron)  
**Source**: Adapted from Llama 2 for medical domain  
**Sizes**: 7B (3.8 GB) and 70B (too large for 32GB RAM)  
**Use Cases per Ollama**:

- Medical exam question answering
- Supporting differential diagnosis
- Disease information queries
- General health information queries

```bash
ollama pull meditron:7b
# or for latest
ollama pull meditron:latest
```

**Best for**: Clinical reasoning, medical exam-style analysis, differential diagnosis support

---

### MedLlama2 (Official Ollama)

**Ollama Page**: [ollama.com/library/medllama2](https://ollama.com/library/medllama2)  
**Source**: Fine-tuned Llama 2 on open-source medical dataset  
**Size**: 7B (3.8 GB)  
**Purpose**: Designed to answer medical questions, serve as research starting point

```bash
ollama pull medllama2:7b
# or for latest
ollama pull medllama2:latest
```

**Best for**: Medical Q&A, general medical information queries

> ⚠️ **Note from Ollama**: "This model is intended as a starting point for further research and is not a replacement for a medical professional."

---

## Alternative Models Worth Considering

### If Qwen2.5:32b Has Issues

1. **gemma2:27b** (~16 GB)

   - Google's latest model
   - Excellent reasoning capabilities
   - Good instruction following

   ```bash
   ollama pull gemma2:27b
   ```

2. **command-r:35b** (~20 GB)

   - Cohere's RAG-optimized model
   - Specifically designed for document synthesis
   - May provide better retrieval-augmented generation

   ```bash
   ollama pull command-r:35b
   ```

3. **phi3:14b** (~8 GB)
   - Microsoft's efficient model
   - Surprisingly strong reasoning for size
   - Good for faster iteration during development
   ```bash
   ollama pull phi3:14b
   ```

---

## Models to Avoid

### Too Large for System

| Model         | Size   | Issue                                   |
| ------------- | ------ | --------------------------------------- |
| llama3.1:70b  | 42 GB  | Exceeds 32GB RAM, causes system crashes |
| qwen2.5:72b   | ~40 GB | Would crash system                      |
| mixtral:8x22b | ~85 GB | Far exceeds system capacity             |

### Too Small for Medical Synthesis

| Model           | Size   | Issue                                               |
| --------------- | ------ | --------------------------------------------------- |
| llama3.2:latest | 2 GB   | Insufficient reasoning for complex medical analysis |
| phi3:mini       | 2 GB   | Cannot handle multi-document synthesis              |
| tinyllama       | 1.1 GB | Not suitable for medical domain                     |

### Wrong Specialization

| Model        | Size   | Issue                                     |
| ------------ | ------ | ----------------------------------------- |
| deepseek-ocr | 6.7 GB | Optimized for OCR, not clinical reasoning |
| codellama    | varies | Code-focused, not medical                 |
| starcoder    | varies | Code-focused, not medical                 |

---

## Production vs Development Strategy

### Local Development (Current)

- **Model**: qwen2.5:32b
- **Purpose**: Rapid iteration, testing, demo preparation
- **Quality**: Good - suitable for development and internal demos
- **Cost**: Free (runs locally)

### Production/External Demos

- **Model**: Claude 3.5 Sonnet (via Anthropic API)
- **Purpose**: Client-facing demos, production deployment
- **Quality**: Best - verified medical citations, superior reasoning
- **Cost**: ~$3-15 per 1M tokens

### Fallback Chain (implemented in bedrock.ts)

```
1. AWS Bedrock (Claude) → Production
   ↓ (if unavailable)
2. Anthropic Direct API → Production fallback
   ↓ (if unavailable)
3. Ollama (qwen2.5:32b) → Local development
```

---

## Quick Reference Commands

### Check Installed Models

```bash
ollama list
```

### Pull Recommended Model

```bash
ollama pull qwen2.5:32b
```

### Test Model

```bash
ollama run qwen2.5:32b "Summarize the clinical significance of elevated liver enzymes in a patient with CLL."
```

### Check System Resources During Inference

```bash
# In another terminal while model is running
htop
# or
top -o MEM
```

### Remove Unused Large Models

```bash
ollama rm llama3.1:70b  # Free up 42GB
```

---

## Updating Model Selection in Code

Edit `backend/src/services/bedrock.ts`:

```typescript
// In invokeOllama method
body: JSON.stringify({
  // MEDICAL-SPECIFIC MODELS (Official Ollama - try these first!)
  model: 'meditron:latest',     // 🏥 Differential diagnosis, medical exam QA
  // model: 'medllama2:latest', // 🏥 Medical Q&A focused

  // GENERAL MODELS (Strong reasoning, larger context)
  // model: 'qwen2.5:32b',      // ⭐ Best general synthesis
  // model: 'gemma2:27b',       // Google's excellent reasoning
  // model: 'qwen2.5:14b',      // Good balance speed/quality

  messages: [
    { role: 'system', content: systemPrompt },
    { role: 'user', content: userMessage },
  ],
  stream: false,
  options: {
    temperature: 0.7,
    top_p: 0.9,
    num_ctx: 16384,  // 16K for 7B models, 32768 for larger models
  },
}),
```

### Model-Specific Context Window Recommendations

| Model            | Recommended num_ctx | Notes                                   |
| ---------------- | ------------------- | --------------------------------------- |
| meditron:latest  | 8192 - 16384        | 7B model, conservative context          |
| medllama2:latest | 8192 - 16384        | 7B model, conservative context          |
| qwen2.5:32b      | 32768               | Large model, can handle full context    |
| gemma2:27b       | 32768               | Large model, excellent context handling |
| qwen2.5:14b      | 16384 - 32768       | Medium model, balance speed/context     |

---

## Summary

For HealthWeave development on a Mac Studio M1 Max with 32GB RAM:

| Scenario                       | Recommended Model                 | Rationale                                         |
| ------------------------------ | --------------------------------- | ------------------------------------------------- |
| **Clinical accuracy priority** | meditron:latest 🏥                | Medical-specific training, differential diagnosis |
| **Complex synthesis priority** | qwen2.5:32b ⭐                    | Strong reasoning, multi-doc correlation           |
| **Balanced approach**          | Both (compare)                    | Test both, use best for each case                 |
| **Quick iteration/testing**    | qwen2.5:14b or medllama2          | Fast, good quality                                |
| **Production demos**           | Claude 3.5 Sonnet (Anthropic API) | Best quality, verified citations                  |
| **Resource-constrained**       | meditron or medllama2             | Smallest footprint (3.8 GB each)                  |

### Recommended Installation for HealthWeave

```bash
# Medical-specific models (Official Ollama library)
ollama pull meditron:latest    # Medical reasoning, differential diagnosis
ollama pull medllama2:latest   # Medical Q&A

# General high-capability models
ollama pull qwen2.5:32b        # Best general synthesis (19GB)
ollama pull gemma2:27b         # Excellent alternative (15GB)
ollama pull qwen2.5:14b        # Faster option (9GB)

# Verify installation
ollama list
```

**Model Pages**:

- [meditron](https://ollama.com/library/meditron) - Medical domain adapted
- [medllama2](https://ollama.com/library/medllama2) - Medical Q&A focused

### Bottom Line

For **HealthWeave's medical document synthesis**:

| Priority | Model                   | Why                                                                |
| -------- | ----------------------- | ------------------------------------------------------------------ |
| 1️⃣       | **meditron:latest**     | Official medical model, differential diagnosis, clinical reasoning |
| 2️⃣       | **qwen2.5:32b**         | When complex multi-doc synthesis needs stronger reasoning          |
| 3️⃣       | **medllama2:latest**    | Alternative medical model for Q&A format                           |
| 🏆       | **Claude (production)** | Best of both - medical knowledge + reasoning                       |

**Testing Recommendation**: Run the same document set through `meditron` and `qwen2.5:32b`, compare:

- Citation accuracy
- Guideline references
- Multi-document correlation
- Output structure adherence

---

_Last updated: December 2025_
_System: Mac Studio M1 Max 32GB_

_See also: [Bedrock Integration](Bedrock-Integration) | [Configuration](Configuration) | [Getting Started](Getting-Started)_
