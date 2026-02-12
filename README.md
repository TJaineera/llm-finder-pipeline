# LLM Finder Pipeline
#### Agentic RAG, Multi-Agent Systems, Vision with Reasoning

Modern AI systems don't rely on a single model. They use multiple LLMs — different sizes, different specialties — each handling a specific task like a team of experts.

But evaluating these models is tricky. You can't just run benchmarks in isolation. **You need to test each model in the actual role it plays.**

That's what this project does. We build three production-grade pipelines and use them as testbeds to measure how different models perform in their assigned roles.

---

## The Evaluation Approach

Three principles:

1. **Role-specific testing** — Evaluate models based on their assigned task: router, reasoner, or judge.
2. **Real-world scenarios** — Run complete end-to-end workflows, not abstract tests.
3. **Holistic measurement** — Track cost, latency, faithfulness, relevance, and scientific validity.

---

## Pipeline 1: Agentic RAG for Document Analysis

Instead of pre-embedding everything, we let an agent read documents on the fly. This tests the LLM's actual depth and awareness.

**How it works:**

1. Load a large document, split into high-level chunks (no embedding step)
2. **Router Agent** (small, fast model) skims chunks to find relevant sections
3. Recursively zoom in — split selected sections into smaller chunks, re-route
4. **Synthesizer Agent** (powerful model) crafts a cited answer from the isolated paragraphs
5. **Evaluation Agent** scores faithfulness and relevance

**Model assignment:**
- Routing → 8B model (fast, cheap)
- Synthesis → 70B model (deep understanding)
- Evaluation → Top-tier model (reliable judgment)

---

## Pipeline 2: Multi-Agent Scientific Research

A "Co-Scientist" system where multiple agents collaborate on research tasks.

**Components:**
- Parallel ideation agents generate hypotheses
- Tournament ranking agent compares and ranks them
- Deep critique agent stress-tests the best ideas
- Safety check agent flags risks

**Evaluation:** Quality scoring + human-in-the-loop review.

---

## Pipeline 3: Vision + Reasoning for Scanned Forms

Processing poorly scanned documents where pure OCR fails.

**Two-stage approach:**

1. **Vision model** extracts raw text (handles blur, skew, handwriting)
2. **Reasoning model** refines and corrects using tools and logic

**Final step:** Automated QA scores accuracy, inference quality, and completeness — flags fields needing human review.

---

## What We Found

| Task Type | Best Model Size | Why |
|-----------|-----------------|-----|
| High-throughput (routing, ideation) | Small (4B-8B) | Fast, cheap, sufficient for filtering |
| Focused logic (safety, refinement) | Mid (14B) | Good instruction-following, tool use |
| Deep reasoning (synthesis, critique, eval) | Large (70B-235B) | Quality justifies cost |
| Multimodal (OCR) | Vision-specific | Modality matters more than size |

---

## Key Takeaways

- **No single best LLM** — Combine cheap models for scale, expensive ones for precision
- **Role-based selection** — Router, synthesizer, judge are different jobs
- **Escalation pattern** — Start fast and cheap, escalate to stronger models when needed
- **Automated evaluation** — Use top-tier LLMs as judges to score quality continuously
- **Observability** — Track cost, latency, and quality metrics together

---

## Quick Start

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_API_KEY",
    base_url="https://api.studio.nebius.com/v1/"  # or Ollama, Together AI, etc.
)

# Assign models by role
MODEL_ROUTER = "meta-llama/Llama-3.1-8B-Instruct"
MODEL_SYNTHESIZER = "meta-llama/Llama-3.3-70B-Instruct" 
MODEL_EVALUATE = "Qwen/Qwen3-235B-A22B"
```

