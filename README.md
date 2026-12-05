<div align="center">

# Castra

**A human-governed multi-agent system for casting and production operations**

Script in. Ranked, evidence-backed shortlist out. Nothing ships without a human saying yes.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/Orchestration-LangGraph-1C3C3C?style=flat-square)
![pgvector](https://img.shields.io/badge/Retrieval-Postgres%20%2B%20pgvector-336791?style=flat-square)
![Presidio](https://img.shields.io/badge/Privacy-Microsoft%20Presidio-0078D4?style=flat-square)
![Langfuse](https://img.shields.io/badge/Observability-Langfuse-000000?style=flat-square)

[Results](#results) | [Architecture](#architecture) | [Design decisions](#design-decisions) | [Code](#code-excerpts) | [Evaluation](#evaluation) | [Quickstart](#quickstart)

*Built during an AI Engineering internship at MHF Entertainment, 2026*

</div>

---

## Results

| Top-5 hit rate | Latency | Prompt-injection tests | Golden cases |
| :---: | :---: | :---: | :---: |
| **83-87%** | **~10 s** avg | **17 / 17** resisted | **77** versioned |
| 64-67 of 77 across three runs | vs ~30 min by hand* | direct + indirect (OWASP LLM01) | real historical decisions |

Model routing cut estimated inference cost by **~64%** with **no measured drop in hit rate**.**

<sub>* Manual baseline is an estimate from observing the founder's workflow, not a controlled time study.<br>** Calculated from token counts and public list pricing, not billed invoices. See [Limitations](#limitations).</sub>

---

## The problem

Shortlisting a cast is slow, depends on individual memory, and is hard to audit. Fully automating it with an LLM would be fast but unverifiable, prone to hallucination, and unsafe around performer data, including minors' data.

Castra is built on four commitments:

1. **Grounded.** Recommendations come from retrieval over historical decisions, not model guesswork.
2. **Measured.** Every change is scored against a fixed, versioned golden dataset.
3. **Protected.** Personal data is detected and removed before it reaches an embedding or a model.
4. **Governed.** A human approval gate sits between the system and any output.

---

## Architecture

<img width="1800" height="880" alt="image" src="https://github.com/user-attachments/assets/72ceaf44-56ba-49c6-9d8b-f0466358655d" />

```

A supervisor coordinates parallel Casting and Production agents in LangGraph. The graph has one exit, the approval gate, and no output can bypass it.

---

## Design decisions

| Decision | Why |
| --- | --- |
| **PII layer is built before RAG** | Scrubbing after embedding means raw personal data is already in the vector store. Redaction sits in front of ingestion, not behind it. |
| **Hybrid retrieval with RRF** | Dense search handles tone and character type; keyword search handles names and exact attributes. Rank fusion merges both without score tuning. |
| **Cross-encoder re-ranking** | Re-orders the fused top 20 down to a precise top 5, locally, with no external API. |
| **Hard filters are exclusionary** | Language, age range, and gender are never soft-matched. |
| **Approval gate lives in the graph** | It is part of control flow, so it cannot be skipped by a prompt or a code path. |
| **Evaluation first** | A versioned golden dataset gives a repeatable before/after on every pipeline change. |
| **Cascade model routing** | Cheap model for structural extraction; stronger model only for final ranking and justification. |
| **Free-tier runtime** | Gemini free tier for all agent reasoning. The build was done with zero paid services. |

---

## Code excerpts

Simplified excerpts. Full implementations are in the paths noted.

### Privacy: the gate in front of the vector store

`rag/pii.py` - every profile passes through this function before embedding. Minors without a guardian contact are blocked outright.

```python
def scrub_before_embedding(profile: dict, store: MappingStore) -> dict:
    minor = minor_flag(profile)
    if minor and not profile.get("guardian_contact"):
        raise ValueError("Minor profile blocked: guardian_contact required")

    clean = dict(profile)
    for field in ("phone", "email"):            # contact -> reversible token
        if clean.get(field):
            clean[field] = pseudonymize(clean[field], store)
    for field in ("aadhaar", "pan"):            # government IDs -> removed
        if clean.get(field):
            clean[field] = redact(clean[field])
    clean["bio"] = redact(clean.get("bio", ""))

    audit_log(actor=clean["actor_id"], action="scrub", minor=minor)
    return clean
```

### Retrieval: reciprocal rank fusion

<img width="1520" height="424" alt="image" src="https://github.com/user-attachments/assets/44924a90-c0dd-4224-9bd2-b3d56116e723" />


### Orchestration: the approval gate

<img width="1520" height="644" alt="image" src="https://github.com/user-attachments/assets/442edb22-4bd1-4986-a257-e1d877d9d6e5" />


### Evaluation: top-5 hit rate

<img width="1520" height="292" alt="image" src="https://github.com/user-attachments/assets/1ef4429b-0490-4f75-a600-44dc84c34e98" />

### PII Handling

<img width="1520" height="864" alt="image" src="https://github.com/user-attachments/assets/36504c76-a58a-4362-8899-fc24d56da724" />


---

## Core components

**Multi-agent orchestration.** Supervisor pattern in LangGraph with parallel Casting and Production agents, MCP-exposed tools with structured failure handling, per-step timeouts, and bounded retries.

**Hybrid RAG.** Postgres with pgvector, semantic chunking for bios, structure-aware chunking for scripts, HyDE and multi-query expansion, dense plus keyword retrieval fused with RRF, cross-encoder re-ranking, and adaptive retrieval broadening (CRAG-inspired) when top scores are weak.

**Persistent memory.** Mem0 retains founder feedback and past casting decisions across sessions, so recommendations improve with use and need no retraining.

**Privacy by design.** Microsoft Presidio with a custom recognizer for Indian ID patterns. Three output modes (redact, pseudonymize, anonymize), audit logging with no raw PII, deletion workflows, and stricter retention for minors. Mapped to India's DPDP Act 2026 in [`docs/dpdp_compliance.md`](docs/dpdp_compliance.md) as a documented approximation, not a certified legal system.

**Observability.** Langfuse traces every agent step, tool call, and model call. Langfuse is used instead of LangSmith because it covers the same functional ground (tracing, latency, cost) in one tool. LangSmith was not integrated.

---

## Evaluation

Castra was built evaluation-first. A versioned golden dataset of 77 cases, drawn from real historical casting decisions, anchors all measurement. Versioning keeps results from different pipeline versions comparable.

| Layer | What it checks |
| --- | --- |
| Top-5 hit rate | Whether the historically selected actor appears in the system's top five |
| RAGAS | Faithfulness, answer relevancy, context precision, context recall |
| LLM-as-judge | Match quality where no single ground truth exists, with a documented consistency test |
| Agent trajectory | Whether agents took sensible steps in a sensible order, and task completion rate |

Model routing was validated this way: cost fell and hit rate held.

### Limitations

- 77 cases is strong evidence of progress, not a statistically tight estimate.
- The ~30 minute manual baseline is an estimate, not a controlled time study.
- The ~64% cost reduction is calculated from token counts and list pricing, not invoices.
- The 83-87% range reflects run-to-run variation in LLM-dependent components.

---

## Security

A targeted review against the OWASP Top 10 for LLM Applications, focused on **LLM01: Prompt Injection**. Seventeen direct and indirect injection cases were run against the real ingestion pipeline, not a mock, and all were resisted. This covers one risk category at awareness level. It is not a claim of comprehensive security or a full red-team exercise.

Defense in depth comes from the approval gate, the PII layer, and request-level tracing.

---

## Self-hosted serving benchmark

Embedding-model serving was benchmarked with vLLM and Hugging Face TGI on a free GPU session, documenting measured throughput and setup complexity. It was run as a reproducible spin-up, benchmark, and spin-down exercise. MHF's current usage volume does not justify always-on GPU serving.

---

## Repository layout

```
castra/
  agents/       supervisor, casting and production agents, memory, approval gate
  rag/          PII layer, ingestion, embeddings, hybrid retrieval, re-ranking
  eval/         golden dataset, RAGAS harness, judge, agent trajectory scoring
  security/     prompt-injection test suite
  deployment/   FastAPI app, Docker, serving benchmarks
  docs/         compliance note, threat model, cost routing, decisions
  tests/        unit and integration tests
  data/         local synthetic data only (gitignored)
```

---

## Quickstart

```bash
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\Activate.ps1
pip install -e .
python -m spacy download en_core_web_lg
cp .env.example .env                                  # add your free-tier keys
```

Everything runs on free tiers: Gemini API, Supabase (Postgres + pgvector), Hugging Face, Kaggle GPU, and Langfuse.

---



## Data and confidentiality

This project was built on proprietary data belonging to MHF Entertainment.

- The golden dataset, historical casting records, and performer information are not included.
- No personal data of any performer, including minors, is published here.
- This repository documents design, engineering decisions, and evaluation approach only.

---

## Author

**Yuvraj Joshi** - AI Engineer
B.Tech, Computer Science and Engineering (AI Specialization), Medicaps University

[LinkedIn](https://linkedin.com/in/yuvrajjoshi-ai) | [GitHub](https://github.com/yuv2121) | [yuvjoshi1@gmail.com](mailto:yuvjoshi1@gmail.com)
