<div align="center">

<img src="assets/logo.jpg" width="105" style="border-radius: 14px;" alt="TK-Vault Logo" />

# 🧠 TK-Vault — Sovereign Document Intelligence & Air-Gapped RAG Engine
### *100% Offline Retrieval-Augmented Generation with Java Okapi BM25, Apache PDFBox/POI & PyTorch Scratch Transformer*

[![Java](https://img.shields.io/badge/Java-17%20%7C%2021-orange?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/) [![Spring Boot](https://img.shields.io/badge/Backend-Spring%20Boot%203.3.0-brightgreen?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot) [![React](https://img.shields.io/badge/Frontend-React%2019-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/) [![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/) [![Tailwind CSS](https://img.shields.io/badge/UI-Tailwind%20CSS%20v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/) [![PyTorch](https://img.shields.io/badge/Neural%20Engine-PyTorch%20Scratch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/) [![SQLite](https://img.shields.io/badge/Database-SQLite%20JPA-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/) [![License](https://img.shields.io/badge/License-Proprietary-dc2626?style=for-the-badge&logo=lock&logoColor=white)](LICENSE.md)

<p align="center">
  <a href="https://github.com/Tharun4743/TK-Vault">📦 <b>Official GitHub Repository</b></a>
  • <a href="run.bat">⚡ <b>One-Click Launcher (run.bat)</b></a>
  • <a href="LICENSE.md">🔒 <b>Proprietary License</b></a>
</p>

</div>

---

## 1. 📌 Problem Statement & Context

Institutional teams handling confidential financial, legal, defense, and academic documents face critical obstacles when deploying AI retrieval workflows:

* 🔒 **Cloud Data Exfiltration Risk:** Sensitive internal files (policy schedules, student records, balance sheets, compliance audits) cannot be transmitted to external SaaS LLM APIs.
* 📡 **Air-Gapped & Offline Constraints:** Laboratory vaults, classified workstations, and restricted campus intranets operate without external internet connectivity.
* 🔢 **Subword Embedding Smearing:** Dense neural embeddings often split exact alphanumeric codes (policy IDs, roll numbers, invoice codes) into fragments, causing retrieval misses and hallucinated figures.
* 💸 **GPU & API Cost Barriers:** Running external commercial LLM APIs incurs continuous token billing, while third-party multi-billion-parameter local weights require heavy VRAM hardware.

---

## 2. 🔍 Existing Solutions & Critical Gaps

| Feature / Metric | Cloud RAG APIs (OpenAI / SaaS) | Local Weight Wrappers (Ollama / WebUI) | 🧠 TK-Vault (Sovereign RAG) |
| :--- | :---: | :---: | :---: |
| **Network Sovereignty** | ❌ Sends data over WAN | ⚠️ Requires external weight pulls | ✅ **100% Loopback & Air-Gapped (`127.0.0.1`)** |
| **Exact Code / ID Recall** | ⚠️ Subword embedding drift | ⚠️ Prone to numeric hallucinations | ✅ **Exact Lexical Match via Java Okapi BM25** |
| **Pretrained Model Weights** | ❌ External cloud checkpoints | ❌ Multi-GB third-party weights | ✅ **Zero External Weights (Custom PyTorch Transformer)** |
| **Citation Traceability** | ⚠️ Often generic or unverified | ⚠️ Inconsistent chunk mapping | ✅ **Grounded `[Document (Page X)]` Citations** |
| **Ongoing API Token Cost** | 💸 Metered per 1k tokens | ✅ Local inference (high VRAM) | ✅ **USD 0 Ongoing Cost on Commodity Hardware** |

### ⚠️ Critical Limitations of Existing Alternatives:

* 🚫 **Zero Egress Guarantees Missing:** Cloud RAG wrappers route sensitive organizational context to third-party infrastructure outside institutional control.
* 🛑 **Heavyweight Footprint:** Standard local model runners demand large GGUF downloads (4–16 GB VRAM) before answering a single query.
* ⚠️ **Unbounded Synthesis:** Without deterministic lexical gating prior to generation, models fabricate answers even when no supporting passage exists.

---

## 3. 💡 Proposed Solution & Architectural Innovation

**TK-Vault** unites deterministic Java lexical retrieval, grounded evidence filtering, local neural inference, and an offline workspace UI:

* 📚 **Native Java Okapi BM25 Engine (`BM25Engine.java`):** Maintains a thread-safe (`ReentrantReadWriteLock`) in-memory inverted index (`k1 = 1.5`, `b = 0.75`) for exact keyword, figure, and identifier matching.
* 🧠 **PyTorch Scratch Transformer (`ai_service`):** Implements a causal decoder-only Transformer (`CausalSelfAttention`, triangular masking, pre-LayerNorm blocks, GELU MLP) paired with `CustomBPETokenizer` on port `5000` with zero pretrained weight downloads.
* 🛡️ **Evidence-Gated WebSocket Streaming:** `ChatWebSocketHandler` (`/ws/chat`) checks BM25/vector relevance thresholds before streaming cited tokens (`[Document (Page X)]`), refusing unsupported prompts cleanly.
* 📄 **Async PDF & Office Ingestion (`DocumentController.java`):** Accepts `.pdf`, `.docx`, `.doc`, `.txt`, and `.md` uploads up to `50 MB` (`202 Accepted` + `jobId`) via Apache PDFBox and Apache POI.
* 🎨 **React 19 Task-Manager Workspace:** Features Chat Workspace (`#chat`), Document Library (`#library`), per-document filtering, Dark/Light `ThemeToggle`, and SQLite session persistence (`data/tkvault.db`).

---

## 4. ⚙️ Technical Approach & System Architecture

### 📐 High-Level Architectural Flowchart:

```mermaid
graph TD
    UI["React 19 + TypeScript Workspace (:5173)"] -->|"REST Upload & History"| API["Spring Boot 3.3.0 Core Gateway (:8080)"]
    UI <-->|"Real-Time Token Stream (/ws/chat)"| WS["ChatWebSocketHandler"]
    API --> Parser["Apache PDFBox / POI + AsyncDocumentProcessor"]
    Parser --> BM25["Java Okapi BM25 Inverted Index (In-Memory)"]
    Parser --> DB[("Local SQLite Database (data/tkvault.db)")]
    WS <--> BM25
    WS <--> DB
    WS -->|"Loopback HTTP /generate"| AI["Python FastAPI + PyTorch Scratch Transformer (:5000)"]
```

| System Subsystem | Technologies Used | Functional Purpose |
| :--- | :--- | :--- |
| **Client Presentation Tier** | React 19, TypeScript 5.8, Vite 6, Tailwind CSS v4 | Chat workspace, library management, citation chips, dark/light theme switcher |
| **Core Backend & WebSocket** | Spring Boot 3.3.0 (Java 17), `ChatWebSocketHandler` | REST APIs (`/api/documents`, `/api/chats`, `/api/health`) and `/ws/chat` token streaming |
| **Lexical & Vector Retrieval** | `BM25Engine.java`, `ChromaDBService.java` | Primary in-memory Okapi BM25 ranking (`k1 = 1.5`, `b = 0.75`) with vector fallback |
| **Document Parsing Pipeline** | Apache PDFBox 3.0.2, Apache POI 5.2.5 | Asynchronous text extraction and sliding-window chunking (`50 MB` cap, job status polling) |
| **Data Persistence Tier** | SQLite JDBC (`sqlite-jdbc`), Spring Data JPA | Local relational storage (`data/tkvault.db`) for documents, chunks, chats, settings & audit logs |
| **Neural Inference Engine** | Python, FastAPI, Uvicorn, PyTorch, `CustomBPETokenizer` | Loopback (`127.0.0.1:5000`) decoder-only transformer serving `/health`, `/status`, `/generate`, `/train` |

### 🔄 End-to-End Operational Lifecycle Workflow:

```mermaid
flowchart LR
    A["1. Async Document Upload"] --> B["2. PDFBox / POI Chunking"]
    B --> C["3. In-Memory BM25 & SQLite Index"]
    C --> D["4. Top-K Grounded Retrieval"]
    D --> E["5. Loopback PyTorch Stream + Citations"]
```

1. **Ingestion & Indexing:** User uploads PDF/DOCX/TXT/MD via `POST /api/documents/upload` (`202 Accepted` + `jobId`) → `AsyncDocumentProcessor` extracts pages and populates `BM25Engine` + `data/tkvault.db`.
2. **Evidence Retrieval:** Query arrives over `ws://localhost:8080/ws/chat` → `BM25Engine` retrieves top-`K` scored chunks and checks relevance threshold (`> 0.05`).
3. **Synthesis & Grounded Refusal:** Verified chunks (`[Document (Page X)]`) pass to `http://127.0.0.1:5000/generate`, streaming token responses + clickable citations back to the UI (or issuing an explicit insufficiency refusal).

### ⚡ Quickstart (`run.bat` & Local Startup):

```bat
:: Single-click Windows launch (starts :5000 AI Service, :8080 Spring Boot, :5173 Vite UI)
run.bat
```

<details>
<summary>Manual Three-Terminal Startup (Java 17/21, Node 18+, Python 3.10+)</summary>

1. **AI Service (`:5000`)**: `python -m uvicorn ai_service.server:app --host 127.0.0.1 --port 5000`
2. **Backend Core (`:8080`)**: `tools\apache-maven-3.9.6\bin\mvn.cmd -f backend\pom.xml spring-boot:run`
3. **Frontend UI (`:5173`)**: `cd frontend && npm install && npm run dev`

</details>

---

## 5. 📈 Quantifiable Impact & Measurable Benefits

* 🔒 **100% Loopback Data Sovereignty:** Document parsing (`PDFBox`/`POI`), SQLite storage (`data/tkvault.db`), and `PythonAiClient` calls stay strictly inside local host boundaries (`127.0.0.1`).
* 🎯 **Exact Alphanumeric Identifier Recall:** In-memory Okapi BM25 eliminates neural embedding tokenization loss on IDs, dates, roll numbers, and financial figures.
* 🛡️ **Citation-Grounded Refusals:** Unmatched queries trigger threshold guardrails instead of fabricated answers, keeping every answer anchored to `[Document (Page X)]` evidence.
* 💰 **Zero Recurring SaaS Token Fees:** Avoids cloud LLM API subscriptions (typically USD 20–50/user/month or USD 4,800+ annually per team) with zero external API keys required.

---

## 6. 🚀 Feasibility, Operational Viability & Scalability

* 🔬 **Technical Feasibility:** Decoupled Spring Boot (`8080`), FastAPI PyTorch (`5000`), and React Vite (`5173`) processes run cleanly on CPU or CUDA hardware with automatic hardware detection at `/health`.
* 💰 **Economic & Setup Viability:** Includes a bundled portable Maven runtime (`tools/apache-maven-3.9.6`) and single-click [`run.bat`](run.bat) launcher for zero-friction offline setup.
* 🏛️ **Operational Governance:** Enforces `50 MB` upload caps, strict extension/MIME allowlists in `DocumentController`, SQLite persistence, and [`LICENSE.md`](LICENSE.md) proprietary compliance.
* 📈 **Modular Extensibility:** Additional parsers, BPE tokenizer vocabularies (`ai_service/tokenizer`), and vector collections can be extended cleanly without changing the WebSocket contract.

---

## 7. 👨‍💻 Engineering Author

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🔍 <b>FINDORA AI</b> — 6-Signal Campus Lost &amp; Found Intelligence Network &amp; Telegram Bot &nbsp;<a href="https://github.com/Tharun4743/findora-ai"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://findoravsbec.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🧠 <b>TK-Vault (AURA)</b> — Sovereign Document Intelligence &amp; Air-Gapped Local RAG Engine &nbsp;<a href="https://github.com/Tharun4743/TK-Vault"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a><br/>
        • 🛡️ <b>SecureMailScope</b> — AI-Assisted Cryptographic Email Security Posture Engine &amp; MV3 Extension &nbsp;<a href="https://github.com/Tharun4743/SecureMailScope"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>
      </p>
      <p>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## 8. 🔒 License

This project is proprietary and confidential software governed by [`LICENSE.md`](LICENSE.md). Unauthorized copying, redistribution, or commercial exploitation without explicit permission is prohibited.

<!-- =========================================================================
   SEO & SEARCH ENGINE METADATA (CRAWLER INDEXING)
   Entity: Tharunkumar K (Tharun4743 / tharunkumark4743)
   Institution: V.S.B. Engineering College, Karur (VSBEC)
   Department: Information Technology (Batch 2024-2028)
   Project: TK-Vault (Sovereign Document Intelligence & Air-Gapped RAG Engine)
   Canonical URL: https://github.com/Tharun4743/TK-Vault
========================================================================= -->
