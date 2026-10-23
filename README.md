<div align="center">

# Castra

### A Human-Governed Multi-Agent System for Casting and Production Operations

*Built during an AI Engineering internship at MHF Entertainment*

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat-square)
![LangGraph](https://img.shields.io/badge/Orchestration-LangGraph-1C3C3C?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/Vector_Store-Postgres_%2B_pgvector-336791?style=flat-square)
![Docker](https://img.shields.io/badge/Deployment-Docker-2496ED?style=flat-square)
![Langfuse](https://img.shields.io/badge/Observability-Langfuse-black?style=flat-square)

**Multi-agent orchestration · Hybrid RAG · Automated evaluation · PII protection · Human-in-the-loop governance**

</div>

---

## Overview

Castra is a multi-agent AI system that automates shortlisting for casting and production operations. It reads a script and produces a ranked, evidence-backed shortlist in about 10 seconds. The same task takes roughly 30 minutes by hand.

The design principle is simple: **the system is measured before it is trusted, and nothing reaches a decision-maker without human approval.** Every pipeline change is scored against a versioned golden dataset of real historical casting decisions. Every output passes through a hard human-approval gate.

> **Context:** Castra was designed and built end to end by a single engineer during a May-Aug 2026 internship at MHF Entertainment. This repository documents the architecture, engineering decisions, and evaluation methodology. Proprietary data is not included (see [Data and Confidentiality](#data-and-confidentiality)).

---

## Results at a Glance

| Metric | Result |
|---|---|
| Top-5 hit rate on historical casting decisions | **83-87%** (64-67 of 77 cases across three runs) |
| End-to-end latency | **~10 s average**, ≤15 s on the longest scripts |
| Manual baseline | ~30 min per shortlist *(estimated by observing the founder's workflow)* |
| Inference cost reduction from model routing | **~64%** *(estimated: token counts × public list pricing)* |
| Hit-rate change after routing | **No measured drop** (64-67 of 77 across runs) |
| Prompt-injection test cases (OWASP LLM01) | **17 of 17 resisted** (direct and indirect) |
| Evaluation set | **77** versioned golden cases |

---

## The Problem

Shortlisting for a production is slow, relies on individual memory, and is hard to audit. A casting decision draws on script requirements, past work, prior decisions, and the founder's accumulated judgment. Pure LLM automation would be fast, but it would also be unverifiable, prone to hallucination, and unsafe to use without oversight. This is especially true when performer data, including minors' data, is involved.

Castra addresses this with four commitments:

1. **Grounded:** recommendations come from retrieval over historical decisions, not from model guesswork.
2. **Measured:** every change is scored against a fixed golden dataset.
3. **Protected:** personal data is detected and redacted before it reaches a model.
4. **Governed:** a human approval gate sits between the system and any output.

---

## Architecture

```mermaid
flowchart TD
    A[Script Input] --> B[Supervisor Agent]
    B --> C[Casting Agent]
    B --> D[Production Agent]
    C --> E[Hybrid RAG Retrieval]
    E --> F[Ranking]
    D --> F
    M[(Persistent Memory - Mem0)] <--> B
    F --> G{Human Approval Gate}
    G -->|Approved| H[Ranked Shortlist]
    G -->|Rejected / Revised| B
    P[PII Protection Layer] -.-> B
    L[Langfuse Tracing] -.-> B
```

A **supervisor agent** coordinates **parallel Casting and Production agents** built with LangGraph. The graph has a single exit: the **human-approval gate**. No output can bypass it.

---

## Core Components

### 1. Multi-Agent Orchestration
- Supervisor-pattern architecture in **LangGraph**, with Casting and Production agents running in parallel.
- Model routing assigns work by task: a smaller model for script extraction and a larger model for final ranking.
- The **human-approval gate** is part of the graph's control flow, not an optional step.

### 2. Hybrid Retrieval-Augmented Generation
Retrieval runs over historical casting decisions stored in **PostgreSQL with pgvector**:

| Stage | Technique |
|---|---|
| Query expansion | **HyDE** (hypothetical document embeddings) |
| Candidate retrieval | **Dense (vector) + keyword** retrieval |
| Fusion | **Reciprocal Rank Fusion (RRF)** |
| Precision pass | **Cross-encoder re-ranking** |

Combining dense and keyword signals handles both semantic similarity (tone, character type) and exact-match needs (names, specific attributes). The cross-encoder then improves ordering precision on the fused candidate set.

### 3. Persistent Agent Memory
Castra uses **Mem0** to retain founder feedback and past casting decisions across sessions. Recommendations improve with use and need no retraining.

### 4. Privacy by Design
A **PII-protection layer** built on **Microsoft Presidio** provides:
- Detection, redaction, and pseudonymization of personal data
- **Dedicated safeguards for minor performers**
- Alignment with India's **Digital Personal Data Protection (DPDP) Act**

### 5. Cost-Aware Inference
Model routing sends cheap, structured work (script extraction) to a smaller model and keeps the larger model for the final ranking decision. This cut estimated per-request inference cost by **~64%** with **no measured drop in hit rate**.

### 6. Observability
The containerized deployment is instrumented end to end with **Langfuse**. Every agent step, tool call, and model call is traced, so latency and error rates are visible per component.

---

## Evaluation Methodology

Castra was built evaluation-first. A **versioned golden dataset of 77 cases** drawn from real historical casting decisions (~60 from MHF productions, the remainder from associated Bollywood films) anchors all measurement. The dataset is versioned so that results from different pipeline versions stay comparable.

The automated harness combines three layers:

| Layer | Purpose |
|---|---|
| **Retrieval metric (top-5 hit rate)** | Checks whether the historically selected choice appears among the system's top five |
| **RAGAS** | Scores retrieval and generation quality |
| **LLM-as-judge** | Scores output quality where no single ground truth exists |
| **Agent-trajectory scoring** | Checks that agents take the intended steps and tool calls |

The harness gives a **repeatable before/after measurement on every pipeline change**. This is how the model-routing decision was validated: cost fell and hit rate held.

### Reported Results

- **Top-5 hit rate: 83-87%** (64, 66, and 67 of 77 across three runs spanning 83.1% to 87.0%)
- **No measured degradation** after introducing model routing

### Limitations
- The golden set contains 77 cases. Results are strong evidence of progress but not a statistically tight estimate.
- The ~30-minute manual baseline is an estimate from observing the founder's workflow. It is not a controlled time study.
- The ~64% cost reduction is calculated from token counts and public list pricing, not from billed invoices.
- The run-to-run range reflects variation in LLM-dependent components.

---

## Security

An applied AI-security review was run against the **OWASP Top 10 for LLM Applications**, focused on **LLM01: Prompt Injection**:

- **17 test cases**, covering both **direct** and **indirect** injection
- Executed against the system's **real ingestion pipeline**, not a mock
- **All 17 were resisted**

This is a targeted review of one risk category, not a claim of comprehensive security. Defense in depth comes from the human-approval gate, the PII layer, and request-level tracing.

---

## Self-Hosted Model Serving Benchmark

Self-hosted embedding-model serving was benchmarked with **vLLM** and **Hugging Face TGI** on GPU infrastructure. The benchmark documented measured **throughput** and **setup complexity**, and it informed the serving trade-offs for deployment.

---

## Tech Stack

| Area | Technologies |
|---|---|
| Orchestration | LangGraph, multi-agent supervisor pattern |
| Retrieval | PostgreSQL, pgvector, dense + keyword retrieval, RRF, cross-encoder re-ranking, HyDE |
| Memory | Mem0 |
| Evaluation | RAGAS, LLM-as-judge, agent-trajectory scoring, versioned golden dataset |
| Observability | Langfuse |
| Privacy | Microsoft Presidio, DPDP Act alignment |
| Serving | vLLM, TGI, Docker |
| Language | Python |

---

## Data and Confidentiality

This project was built on proprietary data belonging to MHF Entertainment. To protect the company and the individuals involved:

- The golden dataset, historical casting records, and performer information are **not included** in this repository.
- No personal data of any performer, including minors, is published here.
- This repository describes the system's design, engineering decisions, and evaluation approach.

---

## Author

**Yuvraj Joshi** - AI Engineer
B.Tech, Computer Science & Engineering (AI Specialization), Medicaps University

[LinkedIn](https://linkedin.com/in/yuvrajjoshi-ai) · [GitHub](https://github.com/yuv2121) · yuvjoshi1@gmail.com

*Also by the author: [SimplifyRepo.ai](https://github.com/yuv2121), an AI repository-intelligence platform live with 30+ users.*
