# Alan (An) Dang

**CS @ Denison University '28 · GPA 3.81 · systems, applied AI, distributed backends**

I build low-latency systems and local-first AI tools. Software Engineer Research Intern at The Lisska Center, working on OCaml static analysis. Shipped [Kites](https://github.com/Unheat/Kites) to 1,500+ users.

[Email](mailto:dang_a1@denison.edu) · [LinkedIn](https://www.linkedin.com/in/an-dang-1726b4315/) · [Kites Live](https://kites-translator.pages.dev/) · [Chrome Web Store](https://chromewebstore.google.com/detail/pcaokchkdgnmfgjkljfpghlfohbdjcmj) · [LeetCode](https://leetcode.com/u/Unheat/)

## Featured Projects

### [Kites](https://github.com/Unheat/Kites) — in-browser WebGPU manga translator (40+ languages)
`TypeScript` · `React 19` · `WebGPU` · `ONNX Runtime Web` · `Cloudflare Workers` · `Durable Objects`
- **1,500+ users**, **50+ GitHub stars**; BlossomHack 2025 Software Track Winner (160 participants).
- Runs OCR, translation, and inpainting locally in the browser. An offscreen document keeps inference alive during service worker suspension; a Workers gateway routes across 10+ providers with EMA timeouts and circuit breakers.
- Caching WebGPU shaders per 64 px bubble-size bucket cut inpainting from **10.7 s to 1.2 s (−89%)**.

### [SlothMCP](https://github.com/Unheat/slothMCP) — MCP gateway for Cursor and Claude Code
`TypeScript` · `Node.js` · `MCP SDK` · `MiniSearch (BM25)` · `Vitest`
- Collapses tool schemas into **4 meta-tools** and spawns servers on demand with 5-minute idle shutdown: **−80% prompt tokens**, **~1.8 GB → 18 MB RAM** across 15 servers.
- Searches tool metadata with BM25 and shapes results as CSV with JSON-pointer access: **−65.5% result tokens** vs raw JSON.

### [Market Forensics](https://github.com/Unheat/memeTrading) — audited equity research agents
`Python` · `LangGraph` · `FAISS` · `BM25` · `SEC EDGAR` · `XBRL`
- Built for **30+ Denison Investment Club analysts** (NVIDIA x Nebius AI Hackathon 2026); 5 agents in a LangGraph DAG cross-check social trends, valuations, and financial statements.
- FAISS + BM25 rank fusion lifted recall@5 from **71% to 94%** on 60+ analyst questions; deterministic citation checks against SEC accession numbers cut diligence from **4 hours to 90 seconds**.

### [Entrywise](https://github.com/Unheat/entrywise) — double-entry ledger API
`Go` · `PostgreSQL` · `pgx` · `sqlc` · `k6`
- Enforces balanced transactions with a deferred PostgreSQL trigger, exact amounts as `NUMERIC(38,0)` past `2^53` to `10^30`, and idempotent writes claimed inside the transfer transaction.
- ID-ordered row locks pass a 1,000-transfer concurrency test; **544 tests, 88.8% coverage**.

## Experience

**The Lisska Center** — Software Engineer Research Intern · May 2026 – Sep 2026
- Built an OCaml static analyzer using amortized resource analysis and linear programming (Coin-OR Clp) to bound runtime and memory, replacing 2+ hours of manual review with under 2 seconds; recomputes AWS Lambda limits in <200 ms per code change.
- Set memory limits on 200+ Lambda functions from analyzer bounds instead of manual over-provisioning, cutting Lambda cost **40% ($12k/yr)**.

**MP Transformation** — Software Engineer Intern · Jun 2025 – Aug 2025
- Built a real-time voice support agent streaming bidirectional audio over WebSockets to FastAPI across **10k+ calls**; tuned Silero VAD to cut reply wait from **1.4 s to under 400 ms**.
- Cached repeat answers in Redis over 500k+ support records, cutting pgvector queries **42%**.

**Phenikaa Group** — Software Engineer Intern · May 2024 – Jul 2024
- Built Go ingestion on AWS ECS, SQS, and DynamoDB for **1M+ daily GPS readings**; 5-second report windows cut DynamoDB throttling from **4.5% to 0%** and write capacity **30%**.
- Coalesced writes and recycled buffers to cut p95 ingestion latency **86%** (450 ms → 65 ms) during reconnect spikes.

## Open Source

- **[CRXJS](https://github.com/crxjs/chrome-extension-tools/pull/1244)** (Vite plugin, 4.2k+ stars) — merged PR #1244: restored Vite 8 entry-point discovery, ending service worker registration crashes in local dev.
- **[OpenSearch](https://github.com/opensearch-project/opensearch-build/pull/6573)** (`opensearch-build`, Python distribution tooling) — open PR #6573: isolated each performance test in its own folder, ending order-dependent failures.

## Skills

- **Languages:** TypeScript, Go, Python, C/C++, OCaml, SQL, Java, JavaScript, Bash
- **Systems & AI:** WebGPU, ONNX Runtime Web, pgvector, Whisper STT, Silero VAD, LangGraph, FAISS, BM25, MCP
- **Cloud & Infra:** AWS (ECS, SQS, DynamoDB, Lambda, S3), Cloudflare Workers, Docker, Terraform, PostgreSQL, Redis, Linux, GitHub Actions

## Recognition

- **BlossomHack 2025** — Software Track Winner (160 participants)
- **Ohio Competitive Programming Contest 2026** — Second Prize (45 teams from 5 colleges)
- **Forbes B. Wiley Award** — Excellence in Mathematics and Computer Science, Denison University

## Contact

Email: [dang_a1@denison.edu](mailto:dang_a1@denison.edu) · LinkedIn: [an-dang-1726b4315](https://www.linkedin.com/in/an-dang-1726b4315/)
