---
name: rag-eval
description: Evaluate RAG pipelines for faithfulness, context precision/recall, hallucination rate, and P95 retrieval latency.
---
# RAG Evaluation Skill
1. Measure **Context Recall** (did retrieval fetch the ground-truth chunk?) separately from **Faithfulness** (did the LLM stick to retrieved context?).
2. Track P50/P95/P99 retrieval + rerank latency.
3. Maintain a golden Q&A regression set of at least 50 domain queries.
