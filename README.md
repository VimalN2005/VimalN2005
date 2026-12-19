<h1 align="center">Hi, I'm Vimal Sahani 👋</h1>
<h3 align="center">Backend Infrastructure & Distributed Systems Engineer | AI Systems & Open Source</h3>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=VimalN2005&label=Profile%20Views&color=blueviolet&style=flat" alt="profile views" />
  <img src="https://img.shields.io/github/followers/VimalN2005?label=Follow&style=social" alt="followers" />
</p>

<p align="center">
  🎓 <b>B.Tech IT, IIIT Bhopal (2023–2027)</b> &nbsp;|&nbsp; 
  ⚡ <b>Creator of <a href="https://github.com/VimalN2005/retrylab">RetryLab</a></b> &nbsp;|&nbsp; 
  🛠️ <b>Upstream Contributor to Celery, Django, OpenTelemetry, Meshery &amp; TensorFlow</b><br/>
  🌐 <b><a href="https://vimalsahani.me">Portfolio</a></b> &nbsp;•&nbsp;
  <b><a href="https://linkedin.com/in/vimal-sahani">LinkedIn</a></b> &nbsp;•&nbsp;
  <b><a href="mailto:vimalsahani2005@gmail.com">vimalsahani2005@gmail.com</a></b><br/>
  📌 <i>14+ Merged OSS PRs across 8 Orgs &bull; 337+ Tests in RetryLab &bull; 1,321&times; Postgres Speedup in ScaleFeed &bull; 38% Token Drop in DevPilot</i>
</p>

---

## 🧪 Flagship System: [RetryLab](https://github.com/VimalN2005/retrylab) (v1.0.0 GA)
**Deterministic third-party API failure simulation & chaos engineering toolkit for Python, Go, and TypeScript.**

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

<p align="center">
  <img src="https://raw.githubusercontent.com/VimalN2005/retrylab/main/assets/demo.gif" alt="RetryLab Terminal Demo" width="760" />
</p>

---

## 🚀 Upstream Open-Source Contributions (Merged Pull Requests)

Direct contributions merged into industry-standard open-source distributed systems, observability frameworks, and core runtimes:

| Project | Ecosystem | Merged Pull Requests & Technical Impact | Status |
| :--- | :--- | :--- | :---: |
| **[Celery](https://github.com/celery/celery)** | Distributed Task Queue | • [**#10605**](https://github.com/celery/celery/pull/10605): Store stamping metadata with extended results (`celery.backends.database`).<br/>• [**#10606**](https://github.com/celery/celery/pull/10606): Store task children hierarchy state with database backend.<br/>• [**#8014**](https://github.com/celery/celery/pull/8014): Multi-server URL sanitization and password leak prevention in bugreports. | <img src="https://img.shields.io/badge/Merged-8957e5?style=flat&logo=git&logoColor=white" alt="Merged" /> |
| **[Django](https://github.com/django/django)** | Web Framework | • [**#21875**](https://github.com/django/django/pull/21875): Contributed `django.utils.module_loading.qualname` helper to core utility engine (Fixed #36523). | <img src="https://img.shields.io/badge/Merged-8957e5?style=flat&logo=git&logoColor=white" alt="Merged" /> |
| **[OpenTelemetry](https://github.com/open-telemetry/opentelemetry-python-genai)** | CNCF Observability | • [**#869**](https://github.com/open-telemetry/opentelemetry-python-genai/pull/869): Preserve instrumentor singleton state on re-instantiation across OpenAI, LlamaIndex, and OpenAI-Agents.<br/>• [**#853**](https://github.com/open-telemetry/opentelemetry-python-genai/pull/853): Preserve method snapshots on instrumentor re-instantiation.<br/>• [**#915**](https://github.com/open-telemetry/opentelemetry-python-genai/pull/915): Require `langchain-core` instead of `langchain` in instrumentation dependencies.<br/>• [**#1020**](https://github.com/open-telemetry/opentelemetry-python-genai/pull/1020): Deduplicate AGENTS.md rules into modular nested specifications. | <img src="https://img.shields.io/badge/Merged-8957e5?style=flat&logo=git&logoColor=white" alt="Merged" /> |
| **[Google TensorFlow](https://github.com/tensorflow/tensorflow)** | Core ML Framework | • [**#127639**](https://github.com/tensorflow/tensorflow/pull/127639): Float64 numerical stability regression test harness for `tf.math.log_sigmoid` second derivatives. | <img src="https://img.shields.io/badge/Merged-8957e5?style=flat&logo=git&logoColor=white" alt="Merged" /> |
| **[Hugging Face](https://github.com/huggingface/transformers)** | Transformers & ML Tooling | • [**#48489**](https://github.com/huggingface/transformers/pull/48489): SigLIP2 Flash Attention implementation examples and validation.<br/>• [**#48197**](https://github.com/huggingface/transformers/pull/48197): VibeVoice neural speech synthesis documentation pipeline fixes. | <img src="https://img.shields.io/badge/Merged-8957e5?style=flat&logo=git&logoColor=white" alt="Merged" /> |
| **[Microsoft PyRIT](https://github.com/microsoft/PyRIT)** | AI Red Teaming | • [**#2547**](https://github.com/microsoft/PyRIT/pull/2547): Engineered Garak divergence scenario for automated AI safety evaluation & jailbreak suites. | <img src="https://img.shields.io/badge/Merged-8957e5?style=flat&logo=git&logoColor=white" alt="Merged" /> |
| **[LangChain AI](https://github.com/langchain-ai/open-swe)** | Autonomous Agents | • [**#2416**](https://github.com/langchain-ai/open-swe/pull/2416): Prompt-section configuration schema mapping for autonomous software engineering benchmarks. | <img src="https://img.shields.io/badge/Merged-8957e5?style=flat&logo=git&logoColor=white" alt="Merged" /> |
| **[Meshery](https://github.com/meshery/meshery)** | Cloud Native Service Mesh | • [**#22609**](https://github.com/meshery/meshery/pull/22609): Isolated ExportModel temp working directories preventing concurrency race conditions in Go.<br/>• [**#22898**](https://github.com/meshery/meshery/pull/22898): Guarded against nil patternData in pattern updates with rich validation error events. | <img src="https://img.shields.io/badge/Merged-8957e5?style=flat&logo=git&logoColor=white" alt="Merged" /> |

---

## 🏗️ Core Distributed & AI Systems Projects

| Project | Key Architecture & Tech Stack | Core Impact & Benchmarks |
| :--- | :--- | :--- |
| **[RetryLab](https://github.com/VimalN2005/retrylab)**<br/>*Chaos Engineering & API Testing* | Python, Go, TypeScript, HTTPX, Requests, Typer, Pytest | **337+ tests passed**, zero-daemon in-process interception, sub-microsecond latency, SHA-256 idempotency auditor. |
| **[ScaleFeed (socialFeed)](https://github.com/VimalN2005/socialFeed)**<br/>*Distributed High-Throughput Feed* | Django REST, FastAPI, PostgreSQL, Redis 7, Celery, WebSockets | **1,321x DB speedup** (142ms &rarr; 0.11ms) with Keyset Pagination, Hybrid Fan-out (Redis ZSET for normal, Min-Heap merge for viral accounts). |
| **[DevPilot](https://github.com/VimalN2005/DevPilot)**<br/>*Codebase Intelligence & PR Review Platform* | FastAPI, Tree-sitter AST, pgvector/Qdrant, LangChain, vLLM | Automated AST-level code chunking, semantic PR review checks, **38% token reduction** via syntax pruning. |
| **[EdgeFlow](https://github.com/VimalN2005/EdgeFlow)**<br/>*High-Concurrency Reverse Proxy* | FastAPI, Redis, Docker, Circuit-Breaker | Sliding-window distributed rate limiter, SHA-256 response caching, and failover circuit breakers. |
| **[AadhaarVoice](https://github.com/VimalN2005/AadhaarVoice)**<br/>*Biometric Voice Authentication* | PyTorch, FastAPI, Audio Processing, AASIST CNNs | Secure voice verification and deepfake anti-spoofing pipeline inspired by national ID scale. |

---

## 🛠️ Technical Competencies

* **Backend & Distributed Systems:** Python (Asyncio), FastAPI, Django / DRF, Go, Redis (Lua Scripting, ZSETs, Pub/Sub), Celery, WebSockets, Keyset Cursor Pagination, Circuit Breakers, Hybrid Fan-out.
* **Chaos Engineering & Resilience:** Fault Injection, In-Process Transports, Retry Backoff with Jitter, Idempotency Auditing, TCP Chaos, Rate Limiting (Token Bucket / Sliding Window).
* **AI & LLM Infrastructure:** vLLM, LangChain, Hugging Face Transformers, RAG Architectures, Vector Databases (pgvector, Qdrant), Tree-sitter AST Parsing.
* **Databases & DevOps:** PostgreSQL 16 (Composite Indexes, EXPLAIN ANALYZE), Redis 7, Docker, Docker Compose, Linux/Bash, NGINX, GitHub Actions CI/CD.

---

<p align="center">
  📫 <i>B.Tech IT '27 (IIIT Bhopal) &mdash; Available immediately for 6-mo SWE/AI Internships &amp; Junior SWE roles (Remote Worldwide / India).</i><br/>
  <b><a href="https://vimalsahani.me">Portfolio</a></b> &nbsp;•&nbsp; 
  <b><a href="https://linkedin.com/in/vimal-sahani">LinkedIn</a></b> &nbsp;•&nbsp; 
  <b><a href="mailto:vimalsahani2005@gmail.com">Email</a></b>
</p>
