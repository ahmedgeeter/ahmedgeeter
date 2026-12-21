<div align="center">

# Ahmed Gaiter

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=1200&color=6366F1&center=true&vCenter=true&width=750&lines=AI+%26+Backend+Software+Engineer;Asynchronous+Python+(FastAPI+%26+AsyncIO);Stateful+Agentic+Workflows+(LangGraph);Distributed+Task+Queues+(Redis+%26+Celery);RAG+%26+LLM+Provider+Fallback" alt="Typing Banner" />

<p align="center">
  <a href="https://www.ahmedgaiter.site/"><img src="https://img.shields.io/badge/Portfolio-ahmedgaiter.site-0f172a?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/ahmed-ai-dev/"><img src="https://img.shields.io/badge/LinkedIn-ahmed--ai--dev-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/ahmedgeeter"><img src="https://img.shields.io/badge/GitHub-ahmedgeeter-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="mailto:ahmedekramy303@gmail.com"><img src="https://img.shields.io/badge/Email-ahmedekramy303%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

</div>

---

### Specialization & Engineering Principles

While frontier Large Language Models are inherently probabilistic, the systems around them should be predictable, observable, and resilient. 

I focus on the backend engineering that makes AI features reliable:

- **Asynchronous API Gateways:** Building non-blocking APIs and full-duplex WebSockets using **Python (AsyncIO)** and **FastAPI**.
- **Stateful Multi-Agent Workflows:** Developing state machines via **LangGraph**, with tools limited by user role and scoring rubrics for evaluation.
- **Concurrency & Background Processing:** Moving slow scoring jobs to **Celery workers** backed by **Redis**, with **PostgreSQL** for storage.
- **Validation & Safety:** Checking API payloads with **Pydantic v2** schemas, regex-compiled prompt injection filters, and multi-provider fallback routing (Groq ➔ Gemini ➔ OpenAI).

---

### Technologies & Tooling

<div align="center">

<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=python,fastapi,postgres,redis,docker,kubernetes,git,linux,typescript,nextjs,react,tailwind&theme=dark" alt="Tech Stack Icons" />
</a>

</div>

<br/>

| Domain | Core Stack & Frameworks |
| :--- | :--- |
| **Backend & Concurrency** | Python (AsyncIO), FastAPI, Full-Duplex WebSockets, Celery, Redis (Pub/Sub & Caching) |
| **AI & Agentic Systems** | LangGraph, RAG Architecture, Tool-Calling Guardrails, LiteLLM, Whisper, Vision LLMs |
| **Databases & Integrity** | PostgreSQL, Alembic Migrations, SQLite, Pydantic v2 Strict Validation |
| **Infrastructure & DevOps** | Docker, Docker Compose, Kubernetes Manifests, GitHub Actions (CI/CD), Linux |
| **Testing & Quality** | Pytest, Async Fixtures, Mock LLM Test Suites, CI Workflow Automation |

---

### Patterns I Use

#### 1. Concurrency Decoupling Pattern
> **Problem:** Running audio processing, LLM evaluation, and scoring inside an open WebSocket connection can block the conversation while the candidate waits.  
> **Solution:** The WebSocket router handles only streaming communication; answers are scored by a Celery worker over Redis, with an in-process fallback.

#### 2. Tool Boundaries for Agents
> **Problem:** Autonomous LLM agents are prone to hallucinations, unauthorized operations, and schema drift.  
> **Solution:** The agent is a LangGraph state machine with a fixed set of tools (`get_shipment_status`, `verify_and_get_shipment`, `cancel_shipment`). Identity checks run in Python inside the tools, not in the prompt.

#### 3. Multi-Provider Fallback Routing
> **Problem:** Upstream LLM providers encounter rate limits (429), regional outages, or latency spikes during peak load.  
> **Solution:** Requests go to Groq first and fall back to Google Gemini or OpenAI when a call fails.

---

### Projects (Open Source)

<table>
  <thead>
    <tr>
      <th width="24%">System</th>
      <th width="44%">Architecture & Highlights</th>
      <th width="18%">Tech Stack</th>
      <th width="14%">Repository</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <strong>AutoHire</strong><br/>
        <em>Autonomous Technical Interviewer</em>
      </td>
      <td>
        • Full-duplex WebSocket architecture in FastAPI for bi-directional streaming.<br/>
        • LangGraph state machine that adapts the questions.<br/>
        • Answer scoring on a Celery worker, with an in-process fallback.<br/>
        • Provider fallback (Groq ➔ Gemini).<br/>
        • Pytest suite covering the WebSocket lifecycle, with mocked models.
      </td>
      <td>
        <code>Python (AsyncIO)</code><br/>
        <code>FastAPI</code> <code>WebSockets</code><br/>
        <code>LangGraph</code> <code>Celery</code><br/>
        <code>Redis</code> <code>Pytest</code>
      </td>
      <td>
        <a href="https://ai-automation-interview.vercel.app/"><strong>Live Demo</strong></a><br/>
        <a href="https://github.com/ahmedgeeter/ai-interview-automation"><strong>GitHub Repo</strong></a>
      </td>
    </tr>
    <tr>
      <td>
        <strong>Meridian</strong><br/>
        <em>Multimodal Document & Vocal Inspector</em>
      </td>
      <td>
        • Audits blueprints and invoices with a Qwen vision model.<br/>
        • Whisper transcription, with recording that stops on silence.<br/>
        • Pydantic v2 schemas check the structure of model output.<br/>
        • Dockerized backend with Pytest tests in CI.
      </td>
      <td>
        <code>Python</code> <code>FastAPI</code><br/>
        <code>Qwen Vision</code><br/>
        <code>Whisper</code> <code>Pydantic v2</code><br/>
        <code>React</code> <code>TypeScript</code>
      </td>
      <td>
        <a href="https://ai-auditor-ocr-voice.vercel.app/"><strong>Live Demo</strong></a><br/>
        <a href="https://github.com/ahmedgeeter/ai-auditor-ocr-voice"><strong>GitHub Repo</strong></a>
      </td>
    </tr>
    <tr>
      <td>
        <strong>Shiphny</strong><br/>
        <em>AI Support Agent (demo company)</em>
      </td>
      <td>
        • LangGraph agent for a fictional shipping company.<br/>
        • Identity checks in code before customer data is shown.<br/>
        • Provider fallback across Groq, Gemini and OpenAI.<br/>
        • CI builds Docker images to GHCR; Helm charts included.
      </td>
      <td>
        <code>FastAPI</code> <code>LangGraph</code><br/>
        <code>PostgreSQL</code><br/>
        <code>Docker</code> <code>CI/CD</code><br/>
        <code>Terraform</code> <code>Helm</code>
      </td>
      <td>
        <a href="https://shiphny-ai-support.vercel.app/"><strong>Live Demo</strong></a><br/>
        <a href="https://github.com/ahmedgeeter/shiphny-ai-support"><strong>GitHub Repo</strong></a>
      </td>
    </tr>
    <tr>
      <td>
        <strong>AI Guardrail API</strong><br/>
        <em>Prompt Safety Middleware</em>
      </td>
      <td>
        • Rules that catch common English injection and jailbreak phrases.<br/>
        • PII redaction (Emails, Phones, Cards, API Keys).<br/>
        • Pytest tests covering clean queries, injection attacks, and PII.
      </td>
      <td>
        <code>Python</code> <code>FastAPI</code><br/>
        <code>Pydantic v2</code> <code>Docker</code><br/>
        <code>Pytest</code>
      </td>
      <td>
        <a href="https://github.com/ahmedgeeter/LLM-Safety-Guardrail-API"><strong>GitHub Repo</strong></a>
      </td>
    </tr>
  </tbody>
</table>

---

### Experience

- **Software Engineer (AI & Backend) | Independent Projects** *(Jan 2024 – Present)*
  - Built and deployed RAG pipelines and agent backends using FastAPI and Python.
  - Added fallback between LLM providers for when one is rate limited or down.
  - Moved slow model calls to Redis-backed Celery workers.

- **AI Integration Engineer | Springer Capital** *(Remote Contract · May 2025 – Sep 2025)*
  - Developed custom Python automation scripts and LLM endpoints for operational workflow synchronization.
  - Standardized data schemas across ingestion pipelines in collaboration with a remote engineering team.

- **AI Alignment & Code Security Specialist | Atlas Capture** *(Remote Contract · Dec 2024 – Feb 2025)*
  - Audited and debugged complex Python and TypeScript code generated by frontier LLMs for RLHF alignment benchmarks.
  - Evaluated prompt injection vectors and adversarial attack datasets to reinforce model response reliability.

- **B.Sc. in Computer Science** *(Mansoura University, Egypt · 2019 – 2023)*

---

### Contact

- **Portfolio:** [ahmedgaiter.site](https://www.ahmedgaiter.site/)
- **LinkedIn:** [linkedin.com/in/ahmed-ai-dev](https://www.linkedin.com/in/ahmed-ai-dev/)
- **Email:** [ahmedekramy303@gmail.com](mailto:ahmedekramy303@gmail.com)
- **Location:** Cairo, Egypt (Available for Remote worldwide & Relocation)
