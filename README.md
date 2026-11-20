<h1 align="center">Hi, I'm Vimal Sahani 👋</h1>
<h3 align="center">Backend Infrastructure & Distributed Systems Engineer | AI Systems & Open Source</h3>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=VimalN2005&label=Profile%20Views&color=blueviolet&style=flat" alt="profile views" />
  <img src="https://img.shields.io/github/followers/VimalN2005?label=Follow&style=social" alt="followers" />
</p>

<p align="center">
  🎓 <b>B.Tech IT, IIIT Bhopal (2023–2027)</b> &nbsp;|&nbsp; 
  ⚡ <b>Creator of <a href="https://github.com/VimalN2005/retrylab">RetryLab</a></b> &nbsp;|&nbsp; 
  🛠️ <b>Upstream Contributor to Celery, Django, vLLM & Hugging Face</b>
</p>

---

## 🧪 Flagship System: [RetryLab](https://github.com/VimalN2005/retrylab) (v1.0.0 GA)
> **Deterministic third-party API failure simulation & chaos engineering toolkit for Python, Go, and TypeScript.**

<p align="left">
  <a href="https://github.com/VimalN2005/retrylab/releases"><img src="https://img.shields.io/badge/release-v1.0.0-purple.svg" alt="Release" /></a>
  <a href="https://github.com/VimalN2005/retrylab"><img src="https://img.shields.io/badge/tests-337%20passed-brightgreen.svg" alt="Tests" /></a>
  <a href="https://github.com/VimalN2005/retrylab"><img src="https://img.shields.io/badge/architecture-zero--daemon%20in--process-blue.svg" alt="Architecture" /></a>
  <a href="https://github.com/VimalN2005/retrylab"><img src="https://img.shields.io/badge/SDKs-Python%20%7C%20Go%20%7C%20TypeScript-orange.svg" alt="SDKs" /></a>
</p>

* **Zero-Daemon In-Process Interception:** Intercepts HTTP at transport level (`httpx.BaseTransport`, `requests.BaseAdapter`, Go `http.RoundTripper`, TS Fetch/Axios) with sub-microsecond overhead (~540ns in Go, ~42µs in Python) — up to 100x faster than WireMock/Toxiproxy.
* **Cryptographic Idempotency Auditing:** Uses canonical SHA-256 payload hashing to prevent double-charges and mutation drift during retry storms.
* **Chaos Matrix & Disruption Engine:** Simulates 429 rate limits with dynamic `Retry-After`, TCP RST socket drops, and LLM SSE streaming truncations.
* **Developer Tooling:** Built-in Rich TUI dashboard, Pytest declarative fixtures (`@pytest.mark.retrylab`), and local Chaos Studio web playground.

---

## 🚀 Upstream Open-Source Contributions

Core focus on distributed task queues, LLM inference runtimes, and framework internals:

| Project | Ecosystem | Impact & Delivered PRs | Status |
| :--- | :--- | :--- | :---: |
| **[Celery](https://github.com/celery/celery)** | Distributed Task Queue | Resolved task hierarchy state propagation and worker execution race conditions. | Merged / Upstream |
| **[Django](https://github.com/django/django)** | Web Framework | Optimized model migration serializer internals to prevent circular dependency deadlocks. | Merged / Upstream |
| **[vLLM](https://github.com/vllm-project/vllm)** | High-Throughput LLM Serving | Enhanced tool-call extractions and structured decoding flow for high-throughput serving pipelines. | Active / Upstream |
| **[Hugging Face](https://github.com/huggingface/transformers)** | Transformers & ML Tooling | Patched tokenizer cache invalidation and serialization edge cases across model hubs. | Merged / Upstream |
| **[Meshery](https://github.com/meshery/meshery)** | Cloud Native Service Mesh | Handled distributed workflow states, bugfixes, and CI/CD validation pipelines. | Merged / Upstream |

---

## 🏗️ Core Distributed & AI Systems Projects

| Project | Key Architecture & Tech Stack | Core Impact & Benchmarks |
| :--- | :--- | :--- |
| **[RetryLab](https://github.com/VimalN2005/retrylab)**<br/>*Chaos Engineering & API Testing* | Python, Go, TypeScript, HTTPX, Requests, Typer, Pytest | **337+ tests passed**, zero-daemon in-process interception, sub-microsecond latency, SHA-256 idempotency auditor. |
| **[ScaleFeed (socialFeed)](https://github.com/VimalN2005/socialFeed)**<br/>*Distributed High-Throughput Feed* | Django REST, FastAPI, PostgreSQL, Redis 7, Celery, WebSockets | **1,321x DB speedup** (142ms $\to$ 0.11ms) with Keyset Pagination, Hybrid Fan-out (Redis ZSET for normal, Min-Heap merge for viral accounts). |
| **[DevPilot](https://github.com/VimalN2005/DevPilot)**<br/>*Codebase Intelligence & PR Review Platform* | FastAPI, Tree-sitter AST, pgvector/Qdrant, LangChain, vLLM | Automated AST-level code chunking, semantic PR review checks, **38% token reduction** via syntax pruning. |
| **[EdgeFlow](https://github.com/VimalN2005/EdgeFlow)**<br/>*High-Concurrency Reverse Proxy* | FastAPI, Redis, Docker, Circuit-Breaker | Sliding-window distributed rate limiter, SHA-256 response caching, and failover circuit breakers. |
| **[AadhaarVoice](https://github.com/VimalN2005/AadhaarVoice)**<br/>*Biometric Voice Authentication* | PyTorch, Audio Processing, Anti-Spoofing CNNs | Secure voice verification and deepfake anti-spoofing pipeline inspired by national ID scale. |

---

## 🛠️ Technical Competencies

* **Backend & Distributed Systems:** Python (Asyncio), FastAPI, Django / DRF, Go, Redis (Lua Scripting, ZSETs, Pub/Sub), Celery, WebSockets, Keyset Cursor Pagination, Circuit Breakers, Hybrid Fan-out.
* **Chaos Engineering & Resilience:** Fault Injection, In-Process Transports, Retry Backoff with Jitter, Idempotency Auditing, TCP Chaos, Rate Limiting (Token Bucket / Sliding Window).
* **AI & LLM Infrastructure:** vLLM, LangChain, Hugging Face Transformers, RAG Architectures, Vector Databases (pgvector, Qdrant), Tree-sitter AST Parsing.
* **Databases & DevOps:** PostgreSQL 16 (Composite Indexes, EXPLAIN ANALYZE), Redis 7, Docker, Docker Compose, Linux/Bash, NGINX, GitHub Actions CI/CD.

---

<p align="center">
  📫 <i>Actively seeking Software Engineering (Backend / Infrastructure / AI Systems) Internship Opportunities.</i><br/>
  <b><a href="https://vimalsahani.me">Portfolio</a></b> &nbsp;•&nbsp; 
  <b><a href="https://linkedin.com/in/vimalsahani">LinkedIn</a></b> &nbsp;•&nbsp; 
  <b><a href="mailto:vimaln2005@gmail.com">Email</a></b>
</p>
