Real-AI | Trust & Hallucination Detection Layer

Real-AI is a deterministic trust infrastructure designed to sit between Large Language Models (LLMs) and end-users. It makes hallucinations visible, explainable, and measurable.

🚩 The Problem

Most LLMs today fail silently. Even top-tier models like Gemini 2.0 or Llama 3.1 hallucinate in 3–15% of responses. This "Silent Failure" leads to:

Trust Decay: Users stop relying on AI after a single undetected lie.

Context Rot: Model performance drops by ~40% as chat histories grow and irrelevant tokens accumulate.

Calibration Gap: Models sound authoritative even when their internal probability of being correct is low.

🛠 The Solution: The 4-Layer Trust Stack

Real-AI doesn't just "generate" text; it audits it through four specialized layers:

Deterministic Baseline: Heuristic extraction of atomic claims and negation markers using regex patterns.

Multi-LLM Probing: We use Llama-3-8B and Mistral-7B as independent "prosecutors" to find assumptions and counter-examples in the primary model's output.

Memory Grounding: Claims are cross-referenced against a human-approved knowledge base (FAISS vector index).

Deterministic Confidence Score: A final value $[0.0, 1.0]$ calculated based on grounding hits, probe penalties, and overconfidence markers.

🏗 Technical Architecture

Backend: Python 3.11 + FastAPI (Asynchronous orchestration).

Probes: Cloudflare Workers AI (low-latency inference kernels).

Memory: PostgreSQL (relational events) + FAISS (high-dimensional vector search).

Models Supported: Gemini-3-Flash, Llama-3.1, Mistral-v0.3.

🚀 Deployment (GitHub Pages)

This repository contains the high-fidelity landing page for the Real-AI project.

Rename real_ai_website.html to index.html.

Push to a GitHub repository named real-ai.

Enable Pages in Settings > Pages, selecting the main branch.

Visit https://<your-username>.github.io/real-ai/.

👥 Team: RUAS-SSS

Focus: AI Safety & Deterministic Verification.

Vision: Turning every LLM into an accountable, observable system so humans stay in control.

Built for the 2026 AI Innovation Hackathon.
