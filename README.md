# Hi, I'm Utku Şahin (`0xkaiken`)

**Materials Science & Engineering graduate (IKCU, 2026)** building **local-first RAG pipelines, multi-agent orchestration runtimes, serverless AI workflows, and LLM evaluation/safety tooling**.

📍 Izmir, Turkey *(Hybrid in Izmir · Remote · Open to Relocate)*
🔗 [LinkedIn](https://www.linkedin.com/in/utku-sahin-696397210) · 🤗 [Hugging Face (`0xkaiken`)](https://huggingface.co/0xkaiken) · ✉️ [utku1551@gmail.com](mailto:utku1551@gmail.com)

---

### Selected Projects

| Project | Focus | Stack | Highlights |
|---|---|---|---|
| [**FabrikaRAG**](https://github.com/0xkaiken/factoryrag) | Bilingual (TR/EN) local manufacturing RAG | Python, FastAPI, PostgreSQL (`pgvector`, FTS, `pg_trgm`), Ollama, React, Docker | Hybrid RRF + cross-lingual noise gating, claim-level citation checks, exact part-ID abstention (`50% → 100%` refusal, `0%` false refusal), optional `bge-reranker-v2-m3` & Tesseract OCR |
| [**Ratchet**](https://github.com/0xkaiken/Ratchet) | Local-first multi-agent orchestration runtime & desktop app | Rust (`tokio`, `axum`, `ratatui`, `rusqlite`), SQLite, Electron, React, TypeScript | Single Rust CLI/TUI binary + authenticated loopback sidecar, 9-state verified build/review loop with mandatory human sign-off, read-only Rooms, `why` decision provenance, oracle E2E suite |
| [**BulletinFlow**](https://github.com/0xkaiken/bulletinflow) | Event-driven serverless AI pipeline on AWS | TypeScript, AWS CDK, EventBridge, Lambda, DynamoDB, SQS/DLQ, Bedrock, Zod | Conditional-write idempotency, partial batch failure retries + DLQ replay, Zod schema auto-repair, human-in-the-loop review queue, 18-case golden eval & local Ops Console |
| [**AxisBench**](https://github.com/0xkaiken/AxisBench) | Materials characterization workbench with LLM reporting | Python, Dash + FastAPI, SciPy, Plotly, Playwright, Anthropic API | Unified DSC, TGA, DTA, FTIR, Raman & XRD workflows, multi-rate kinetics, open-library matching (COD, Materials Project, RRUFF), deterministic-by-default reporting, 1,800+ tests |
| [**Kaiken**](https://github.com/0xkaiken/kaiken) | Parallel AI agent console & LLM red-team evaluation | Python, Playwright, Win32, PyRIT, Claude Code / Codex / OpenCode | Multi-model Gauntlet sweeps (0–3 LLM judge), PyRIT multi-turn campaigns, AutoTune (120+ transforms), Win32 computer-use, TLA+ proofs, 1,100+ tests & Gitleaks CI |

---

### Open-Weight Models & Alignment Evaluation (🤗 [huggingface.co/0xkaiken](https://huggingface.co/0xkaiken))

- [**`0xkaiken/Qwen3-1.7B-Abliterated-Zero`**](https://huggingface.co/0xkaiken/Qwen3-1.7B-Abliterated-Zero) — Refusal-filtered mechanistic direction projection (`OBLITERATUS`, Layer-18 `diff_means`) in BF16 `safetensors` & `Q8_0` GGUF; evaluated on 342 strictly held-out prompts with `0.975×` perplexity vs. stock on a single 6 GB laptop GPU.
- [**`0xkaiken/Qwen3-8B-OBLITERATED-Hybrid-Lexotomy`**](https://huggingface.co/0xkaiken/Qwen3-8B-OBLITERATED-Hybrid-Lexotomy) — Multi-direction norm-preserving SVD abliteration (536 matrices across 19 layers + `lm_head`) paired with 1-row Lexotomy CoT-exit vocab surgery, synced across BF16 `safetensors` and `Q4_K_M`/`Q6_K` GGUF with coherence, tool-call, JSON-schema, and GSM8K checks.

---

### Core Stack
`Python` · `TypeScript` · `Rust` · `FastAPI` · `React` · `Electron` · `PostgreSQL / pgvector` · `SQLite` · `AWS CDK` · `Docker` · `Ollama / llama.cpp` · `Hugging Face` · `PyRIT` · `Playwright` · `GitHub Actions`
