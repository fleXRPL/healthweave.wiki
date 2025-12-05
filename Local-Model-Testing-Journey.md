# Local Model Testing Journey

> **Document Purpose**: This document chronicles our journey testing various local LLMs for HealthWeave's medical document synthesis, the challenges encountered, and how we arrived at our optimal configuration.

## Test Environment

### Hardware Specifications

| Component          | Specification              |
| ------------------ | -------------------------- |
| **Machine**        | Mac Studio                 |
| **Chip**           | Apple M1 Max               |
| **Unified Memory** | 32 GB                      |
| **GPU**            | Integrated (shared memory) |
| **Storage**        | SSD                        |

### Key Constraint

Apple Silicon uses **unified memory** - CPU and GPU share the same 32GB RAM pool. This means:

- Large models consume memory needed by OS, apps, and services
- No dedicated VRAM to offload model weights
- Memory pressure causes system instability and crashes

---

## Models Tested

### 1. llama3.1:70b ❌ CRASHED SYSTEM

| Attribute | Value                        |
| --------- | ---------------------------- |
| Size      | 42 GB                        |
| Outcome   | **System crash**             |
| Issue     | Exceeded 32GB unified memory |

**What happened**: Model attempted to load 42GB into 32GB RAM. System became unresponsive, crashed Docker, Chrome, and the IDE multiple times.

**Lesson**: Never exceed ~80% of available unified memory.

---

### 2. qwen2.5:32b ⚠️ MEMORY PRESSURE

| Attribute | Value                    |
| --------- | ------------------------ |
| Size      | 19 GB (30GB loaded)      |
| Quality   | ✅ Excellent             |
| Speed     | 🐢 5-8 minutes           |
| Stability | ⚠️ Intermittent failures |

**What happened**: Model loaded at 30GB (30%/70% CPU/GPU split), leaving only 2GB for system. Analysis would sometimes complete, sometimes timeout or fail due to memory pressure.

**Quality Assessment**: When it worked, output was comprehensive with:

- Detailed clinical correlations
- Specific lab values with reference ranges
- Document citations
- Structured recommendations

**Lesson**: Quality was excellent, but stability was unacceptable for demos.

---

### 3. gemma2:27b ⚠️ SIMILAR ISSUES

| Attribute | Value                |
| --------- | -------------------- |
| Size      | 15 GB                |
| Quality   | ✅ Good              |
| Speed     | 🐢 4-6 minutes       |
| Stability | ⚠️ Connection issues |

**What happened**: Better memory footprint than qwen2.5:32b, but still experienced intermittent connection failures with 14+ documents.

**Lesson**: Even 15GB models can struggle under load with complex prompts.

---

### 4. qwen2.5:14b ❌ POOR INSTRUCTION FOLLOWING

| Attribute | Value                   |
| --------- | ----------------------- |
| Size      | 9 GB                    |
| Quality   | ❌ Poor                 |
| Speed     | ⚡ Fast                 |
| Issue     | Echoed prompt structure |

**What happened**: Model ran quickly but output was essentially the prompt structure echoed back without actual analysis:

```text
1. Executive Summary
   - What are the most important findings?
2. Key Findings
   - State the specific value...
```

**Lesson**: Smaller general models struggle with complex multi-step clinical prompts.

---

### 5. meditron:latest ❌ POOR INSTRUCTION FOLLOWING

| Attribute | Value                   |
| --------- | ----------------------- |
| Size      | 3.8 GB                  |
| Quality   | ❌ Poor                 |
| Speed     | ⚡ Very fast            |
| Issue     | Echoed prompt structure |

**What happened**: Despite being medical-domain trained, the 7B model couldn't follow our sophisticated clinical synthesis prompt. Output was just headers without content.

**Lesson**: Medical fine-tuning doesn't compensate for model size when handling complex instructions.

---

### 6. medllama2:latest ❌ NOT TESTED EXTENSIVELY

| Attribute | Value               |
| --------- | ------------------- |
| Size      | 3.8 GB              |
| Expected  | Similar to meditron |

**Assessment**: Given meditron's failure with same architecture size, likely same instruction-following limitations.

---

### 7. mistral:latest ✅ OPTIMAL CHOICE

| Attribute       | Value            |
| --------------- | ---------------- |
| Size            | 4.4 GB           |
| Quality         | ✅ Good          |
| Speed           | ⚡ 1-2.5 minutes |
| Stability       | ✅ Excellent     |
| Memory Headroom | ~27 GB free      |

**What happened**: Despite being smaller than qwen2.5:14b, Mistral's architecture excels at instruction following. Output includes:

- Comprehensive AI summaries
- Detailed key findings by organ system
- Clinical correlations
- Actionable recommendations
- Appropriate medical terminology

**Why it works**:

1. **Efficient architecture**: Mistral was designed for quality at smaller sizes
2. **Strong instruction following**: Handles complex multi-step prompts well
3. **Memory efficient**: Leaves plenty of headroom for system stability
4. **Ollama-recommended**: Specifically recommended for M1 Max systems

---

## Final Configuration

### Model Settings

```typescript
// backend/src/services/bedrock.ts
model: 'mistral:latest',
options: {
  temperature: 0.3,    // Low variance for consistent output
  top_p: 0.9,
  num_ctx: 32768,      // 32K context to see all documents
}
```

### Why These Settings?

| Setting         | Value          | Rationale                          |
| --------------- | -------------- | ---------------------------------- |
| **Model**       | mistral:latest | Best quality-to-resource ratio     |
| **Temperature** | 0.3            | Consistent, reproducible output    |
| **Context**     | 32K            | Required for 14+ document analysis |

### Performance Metrics

| Metric             | Value                             |
| ------------------ | --------------------------------- |
| Documents analyzed | 14                                |
| Analysis time      | 1.2 - 2.4 minutes                 |
| Memory usage       | ~5 GB                             |
| System stability   | Excellent                         |
| Output quality     | Good (production-ready for demos) |

---

## Model Comparison Summary

| Model              | Size       | Quality      | Speed    | Stability | Verdict                    |
| ------------------ | ---------- | ------------ | -------- | --------- | -------------------------- |
| llama3.1:70b       | 42 GB      | N/A          | N/A      | ❌ Crash  | Too large                  |
| qwen2.5:32b        | 30 GB      | ⭐⭐⭐⭐⭐   | 🐢       | ⚠️        | Best quality, unstable     |
| gemma2:27b         | 15 GB      | ⭐⭐⭐⭐     | 🐢       | ⚠️        | Good quality, unreliable   |
| qwen2.5:14b        | 9 GB       | ⭐⭐         | ⚡       | ✅        | Poor instruction following |
| meditron:7b        | 3.8 GB     | ⭐           | ⚡⚡     | ✅        | Echoes prompt              |
| **mistral:latest** | **4.4 GB** | **⭐⭐⭐⭐** | **⚡⚡** | **✅**    | **✅ OPTIMAL**             |

---

## Key Learnings

### 1. Size Isn't Everything

Mistral at 4.4GB outperformed qwen2.5:14b at 9GB for instruction following. Architecture matters more than parameter count for complex prompts.

### 2. Medical Fine-Tuning ≠ Better Analysis

Meditron and medllama2, despite medical training, couldn't handle our multi-step clinical synthesis prompt. They're better suited for simple Q&A.

### 3. Context Window is Critical

Reducing from 32K to 8K tokens caused dramatic quality loss - the model couldn't "see" all the documents. Always size context for your document load.

### 4. Unified Memory Constraints

On Apple Silicon, you must account for OS + apps + services. A 30GB model in 32GB RAM leaves nothing for the system.

### 5. Temperature Affects Consistency

Lowering from 0.7 to 0.3 significantly improved output consistency across runs with identical inputs.

---

## Production Recommendations

### For Local Development (32GB Mac)

```bash
Model: mistral:latest
Context: 32768
Temperature: 0.3
```

### For Production (AWS Bedrock)

```bash
Model: Claude 3.5 Sonnet
Benefits:
- No memory constraints
- Best-in-class instruction following
- Verified medical citations
- Sub-minute response times
```

---

## Outcome

After extensive testing, **mistral:latest** provides the optimal balance for local development on M1 Max:

✅ **Quality**: Comprehensive clinical analysis with proper structure  
✅ **Speed**: 1-2 minutes for 14 documents  
✅ **Stability**: Zero crashes or timeouts  
✅ **Memory**: Leaves 27GB headroom for system stability

The journey from crashing the system with llama3.1:70b to achieving stable, quality output with mistral:latest demonstrates that **the right model isn't the biggest model - it's the one that fits your constraints while meeting your quality bar**.

---

## Sample Output Quality

With the final configuration, HealthWeave produces:

**AI Summary**: Comprehensive patient overview integrating:

- Medical history (congenital heart defect, valve replacement, MTHFR, MASH F3, CLL)
- Current lab findings with clinical interpretation
- Cross-specialty correlations

**Key Findings**: Organized by system:

- Hematologic Findings
- Hepatic Findings
- Cardiac Findings
- Oncologic Findings
- Genetic Findings

**Recommendations**: Actionable clinical guidance:

- Immediate actions
- Follow-up testing intervals
- Treatment considerations
- Specialist referrals
- Clinical decision points

---

_Document created: December 5, 2025_  
_Test configuration validated on Mac Studio M1 Max 32GB_
