# Ved Chadderwala

Backend and AI engineer. MS CS at USC (May 2027). Previously Google, Zanskar Research.

I build backend systems and LLM pipelines, then measure whether they actually work. Every claim below links to the code, paper or product behind it.

**Looking for:** new grad 2027 roles in backend, AI/LLM engineering and forward-deployed engineering.
[vedchadderwala.com](https://vedchadderwala.com) · [LinkedIn](https://www.linkedin.com/in/ved-chadderwala-196529223/) · vhchadderwala@gmail.com

---

## Proof

| Claim | Number | Evidence |
|---|---|---|
| RL post-training improves text-to-SQL, and I can say why | Spider execution accuracy **59.1% → 71.8%** (Qwen2.5-Coder 1.5B), 76.8% → 79.4% (7B) | [RLVR-Text-to-SQL](https://github.com/ved-2004/RLVR-Text-to-SQL) |
| A model's own logits predict its mistakes | Label-entropy AUROC **0.83 to 0.91** across Qwen2.5 3B to 32B | [Router2Reflector](https://github.com/ved-2004/Router2Reflector) |
| I audit my own results | Found our RAG step had silently returned no passages, fixed it, re-tested 15 retrieval setups with paired bootstrap CIs | [RAG audit report](https://github.com/ved-2004/Router2Reflector/blob/main/rag_eval/REPORT.md) |
| Published research | Co-first author, ActAgen, ICCIS 2026 (Springer LNNS) | Paper link coming |
| Shipped product with real users | **20 users, 50+ papers** turned into runnable PyTorch code | [runpaper.app](https://runpaper.app) · [code](https://github.com/ved-2004/RunPaper) |
| Production backend at a trading platform | Instrument search **60 ms → 14 ms** at P95 | Zanskar Research (internship) |

---

## Research

**[RLVR Text-to-SQL](https://github.com/ved-2004/RLVR-Text-to-SQL)** · independent study · PyTorch, TRL, vLLM, GRPO, LoRA, Modal
What does RL actually change in a model? One fixed GRPO recipe, binary execution reward, two model sizes.
- +12.7 points at 1.5B and +2.6 at 7B, both significant in paired McNemar tests (p = 1e-23 and 4e-5).
- The gain tracks how much the base model could already solve with more samples (pass@8 minus pass@1: 18.8 vs 6.8 points). Voting over 8 base-model samples recovers 86% of the 1.5B gain with no training.
- The MLP update alone carries 78% of the gain, attention 36%. It is not stored in a few neurons.

**[R2R: Routing and Reflection for Reliable LLM Inference](https://github.com/ved-2004/Router2Reflector)** · USC CSCI 544 · Qwen2.5 3B to 32B, XGBoost, Modal
When should a model trust its first answer, retrieve, re-check, or abstain?
- Label entropy from a single forward pass flags wrong answers with AUROC 0.83 to 0.91, 13 to 21 points above asking the model how confident it is.
- Abstaining when unsure gives 82% to 99% accuracy on the questions answered, at 44% to 92% coverage, across six benchmarks.
- After the course, I re-ran the full pipeline: retrieval had been returning nothing. I rebuilt it over 33M Wikipedia chunks and a 24.4M-snippet medical corpus. No retrieval setup gave a reliable gain, and I report that as the result.

**ActAgen: memory- and compute-efficient runtime for RL** · co-first author, ICCIS 2026
Hyperdimensional Q-learning with prioritized replay: the goal reached in 39% fewer episodes on CartPole, and an honest account of where the extra compute bought nothing (LunarLander).

## Building

**[RunPaper](https://runpaper.app)** · TypeScript, Python, GCP, Sentry
Upload an ML paper, get structured notes and a runnable PyTorch repo. Async multi-stage pipeline, monitored in production. 20 users, 50+ papers.

## Industry

- **Amani Dental** (SWE intern, now): MCP tools and agent workflows that let a dental front desk check insurance eligibility from chat. Cut integration tool-definition tokens by 42%.
- **Caisson Ventures** (founding engineer intern): 9-stage agent pipeline turning a product page into ready-to-run ads in under 10 minutes, with policy checks between stages. Stripe billing end to end.
- **Zanskar Research** (SWE intern): Elasticsearch instrument search 60 → 14 ms at P95, the in-house 2FA that cleared SEBI compliance review, 15 production REST APIs.
- **Google** (SWE intern, Android): designed and prototyped multi-page text selection for the Android PDF viewer, with a thread-safe selection model. Wrote the design proposal and drove sign-off.

## Stack

**Languages:** Python, TypeScript, Go, Java, C++, SQL
**Backend:** FastAPI, gRPC, PostgreSQL, Redis, Elasticsearch, Typesense, BullMQ, Docker, AWS, GCP
**ML and LLMs:** PyTorch, Transformers, vLLM, TRL, GRPO, LoRA, MCP, RAG, evals
