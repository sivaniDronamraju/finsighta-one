# FinSighta One

FinSighta One is a multi-agent AI system designed to analyze financial documents using retrieval-augmented generation (RAG) and agent-based reasoning. The project simulates how different financial agents (e.g., analyst, risk evaluator, summarizer) collaborate to extract insights from unstructured financial text.

This project was built as an applied exploration of agentic AI systems, focusing on reasoning orchestration rather than single-model inference.

---

## Problem Statement

Financial documents such as earnings reports, filings, and market analyses are long, unstructured, and difficult to analyze quickly. Traditional single-pass LLM prompting often misses context, reasoning depth, or risk signals.

This project explores whether a **multi-agent architecture** can:
- Decompose financial analysis into specialized roles
- Improve reasoning clarity and structure
- Produce more actionable insights from the same input text

---

## Approach

The system uses a **multi-agent pipeline** where each agent has a clearly defined responsibility:

- **Retriever Agent**: Fetches relevant context from financial documents using RAG
- **Analyst Agent**: Interprets financial performance and trends
- **Risk Agent**: Identifies potential financial or business risks
- **Synthesizer Agent**: Combines outputs into a coherent final response

Agents communicate sequentially, passing structured outputs rather than raw text, enabling clearer reasoning and traceability.

---

## Notebook Overview

The notebook demonstrates:
- Document ingestion and chunking
- Context retrieval for financial queries
- Agent role definition and prompt design
- Multi-step reasoning across agents
- Final synthesized financial insights

All logic is implemented in a single notebook for clarity and reproducibility.

---

## Key Concepts Demonstrated

- Multi-agent LLM systems
- Retrieval-Augmented Generation (RAG)
- Prompt engineering for agent roles
- Structured reasoning pipelines
- Applied AI system design

---

## Tech Stack

- Python
- Large Language Models (LLMs)
- Retrieval-Augmented Generation (RAG)
- Kaggle Notebook environment

---

## Notes

This repository focuses on **system design and reasoning flow**, not production deployment. The notebook is intended as a clear, educational demonstration of agentic AI concepts applied to financial analysis.

---

## Author

Sivani Dronamraju
