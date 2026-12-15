# 邱玟碩 Wayne Chiu 👋

**邱玟碩（Wayne Chiu）**，國立中央大學資訊管理學系學碩士五年一貫，現為碩士二年級，預計 2027 年夏天畢業。  
**Wun-Shuo Chiu (Wayne)**, M.S. student in Information Management at National Central University (five-year B.S.–M.S. program), expected to graduate in summer 2027.

- 🔬 **研究方向 / Research:** LLM 推理與可靠度（On-Policy Self-Distillation、GRPO）、RAG / GraphRAG
- 🎯 **求職方向 / Looking for:** 2027 年研發替代役；希望在台北從事 AI 架構與部署、機器學習應用相關職務
- 📫 **聯絡 / Contact:** [LinkedIn](https://www.linkedin.com/in/wayne-chiu-ncu)

**Skills:** Python · TypeScript / React / Next.js · FastAPI · Kotlin / Android (Jetpack Compose) · SQL / SQLite · Docker · LLM applications (Gemini, Claude, RAG) · Data analysis & machine learning

---

## ⭐ Featured projects

| Project | What it does | Tech | Proof it works |
|---|---|---|---|
| [**DeHallu**](https://github.com/wayne935/DeHallu) | Reduces LLM hallucination by locating the attention heads behind it (entropy-gradient scoring) and projecting out the hallucination direction at inference time; evaluated with and without RAG. | Python, PyTorch, TransformerLens, Hydra | Hydra configs for every experiment; dataset included (Llama-3.2-1B) |
| [**PaperGraph**](https://github.com/wayne935/PaperGraph) | Turns scientific PDFs into a Neo4j citation graph and answers questions about it in natural language (GraphRAG: template Cypher first, LLM-generated Cypher as fallback). | Python, Neo4j, GROBID, Ollama (qwen3:8b), Docker | Ingested 3 papers end to end (64 citations for LoRA); offline tests for query templates |
| [**Network-monitoring-system**](https://github.com/wayne935/Network-monitoring-system) | Detects attacks on public WiFi (fake routers and hotspots, DNS tampering, TLS interception, port scans) and alerts your phone. | Python, Suricata, ntfy, Docker | 56 automated tests |
| [**Harness**](https://github.com/wayne935/Harness) | A local agent harness: one AI plans and checks work, another executes it, and a lesson playbook makes later tasks better. Includes a live dashboard. | Python, FastAPI, SQLite, MCP | 40 automated tests |

**Research (unpublished):** On-Policy Self-Distillation for LLM reasoning, with a Hydra-based baseline ladder (GRPO, LoRA), vLLM evaluation (avg@k / pass@k) and multi-seed runs. Code will be released after publication; details available on request.

## 🧰 More projects

- [**Hongbao**](https://github.com/wayne935/Hongbao): red-envelope amount calculator for Taiwanese occasions. [Try it](https://wayne935.github.io/Hongbao/) (single-page, no build step).
- [**goal**](https://github.com/wayne935/goal): installable achievement-tracking web app (PWA) that stores data in a local folder.
- [**food-safety-label-tool**](https://github.com/wayne935/food-safety-label-tool): React tool for labelling food-safety text data.
- [**ETF-Net-Asset-Value**](https://github.com/wayne935/ETF-Net-Asset-Value): Android app (Kotlin, Jetpack Compose, Room, WorkManager) showing real-time Taiwan ETF net asset value, premium/discount and alerts.
- [**Boy-or-Girl**](https://github.com/wayne935/Boy-or-Girl): Kaggle-style classification project from a data science course.

## 🚧 In progress

- Portfolio and stock analysis dashboard (FastAPI + Next.js)
- LLM hallucination research (mechanistic interpretability)
- Paper knowledge graph and RAG question answering
