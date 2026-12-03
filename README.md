<div align="center">
  <img src="./assets/hero-banner.svg" alt="Anurag Kumar — AI / ML Systems Engineer & Distributed Software Engineer" width="100%" />

  <br />
  <br />

  <a href="https://anuragsinghmusics-wq.github.io">
    <img src="./assets/website-cta.svg" alt="Open Interactive Portfolio Website at anuragsinghmusics-wq.github.io" width="100%" />
  </a>

  <br />
  <br />

  <p>
    <a href="https://anuragsinghmusics-wq.github.io"><img src="https://img.shields.io/badge/Interactive_Portfolio-Launch_Live_Site-10B981?style=for-the-badge&logo=vercel&logoColor=white" alt="Interactive Portfolio" /></a>
    <a href="https://www.linkedin.com/in/anurag-singh-398a70322/"><img src="https://img.shields.io/badge/LinkedIn-Anurag_Singh-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
    <a href="https://www.tensortonic.com/profile/anuragsinghmusics"><img src="https://img.shields.io/badge/TensorTonic-Verified_ML-A78BFA?style=for-the-badge&logo=pytorch&logoColor=white" alt="TensorTonic" /></a>
    <a href="mailto:anuragsinghmusics@gmail.com"><img src="https://img.shields.io/badge/Email-anuragsinghmusics@gmail.com-38BDF8?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  </p>

  <img src="./assets/impact-metrics.svg" alt="Key Engineering Impact Metrics" width="100%" />
</div>

---

## Experience & Education

### **AI Engineer Intern** — *Dee Design House Pvt. Ltd.* *(Jun 2026 – Aug 2026 · Jaipur, India)*
- **Autonomous Multi-Phase LLM Code Pipeline:** Architected a multi-tier analysis service and async worker (`Python`, `Node.js`, `PostgreSQL`, `Redis`) executing an **8-phase state machine over SSE** across **15+ repositories** ([`AI-Code-Analyzer-and-Report-maker-Agent`](https://github.com/anuragsinghmusics-wq/AI-Code-Analyzer-and-Report-maker-Agent)).
- **Deterministic AST Grounding:** Built **Tree-sitter AST** static verification and deterministic validation gates to detect circular dependencies and ground LLM claims directly in source code to eliminate hallucinations.
- **Fault-Tolerant Orchestration:** Engineered exponential backoff with full jitter across LLM API calls and job queues, cutting **execution latency by 35%** and **API/token costs by 30%**.
- **Production Quality Gates:** Validated model outputs against regression suites (**>90% unit & integration coverage**) and shipped containerized Docker workflows in Agile sprints.

### **B.Tech in Computer Science & Engineering** — *IIIT Raichur* *(2023 – Expected May 2027)*
- **Teaching Assistant:** Data Structures & Operating Systems (`CS`).
- **Core Coursework:** Machine Learning, Deep Learning, Natural Language Processing, Deep Learning for Medical Imaging, Data Structures & Algorithms, Object-Oriented Design (`C++`/`Java`), Operating Systems, DBMS, Distributed Systems, Networks.

---

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚖️ JusBuild on Indian Legal Judgments</h3>
      <p><strong><code>0.801 ± 0.004</code> Micro-F1 · <code>81.7%</code> Verdict Acc</strong></p>
      <p>100% open-source, zero-API-key re-implementation &amp; extension of Buffa et al. (CLSR 2025) over 275 Indian judgments (31,865 sentences). Replaced broken CRF graph rewiring with relative-position + BiGRU (<code>+0.116</code> micro-F1) and paired Chroma/BGE-M3 + Qwen2.5-7B RAG with disposition gating.</p>
      <p><code>PyTorch</code> · <code>InLegalBERT</code> · <code>BGE-M3</code> · <code>ChromaDB</code> · <code>Qwen2.5-7B</code></p>
      <a href="https://github.com/anuragsinghmusics-wq/JusBuild-Paper-Implementation-on-Indian-Legal-Dataset">Repository →</a>
    </td>
    <td width="50%" valign="top">
      <h3>🤖 Agentic RAG &amp; QLoRA Benchmark</h3>
      <p><strong><code>+0.162</code> F1 2Wiki · <code>+0.108</code> F1 HotpotQA</strong></p>
      <p>Multi-hop QA harness benchmarking No Retrieval, Fixed RAG, and 6-turn JSON tool-calling loops across HotpotQA, MuSiQue, and 2WikiMultihopQA. Formalized a 7-class failure taxonomy and distilled filtered 7B teacher traces into a 4-bit QLoRA 3B SLM.</p>
      <p><code>PyTorch</code> · <code>Qwen2.5-3B/7B</code> · <code>QLoRA</code> · <code>BGE-small</code></p>
      <a href="https://github.com/anuragsinghmusics-wq/Agentic-RAG-Failure-Analysis-Model-Benchmark-Tool-Calling">Repository →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🏭 Industrial Edge Vision (YOLOv8s INT8)</h3>
      <p><strong><code>31.3 ms</code> p95 (-35.1%) · <code>88.56%</code> mAP@50</strong></p>
      <p>Real-time factory PPE compliance system (2,200 images, 5 classes) quantized to INT8 via ONNX Runtime / TensorRT with async RTSP ring buffers, <code>-58.2%</code> VRAM savings, <code>&lt;45 ms</code> MQTT alerts, and a 7-failure-mode CI/CD release gate.</p>
      <p><code>YOLOv8s</code> · <code>ONNX/TensorRT</code> · <code>FastAPI</code> · <code>Docker</code> · <code>Prometheus</code></p>
      <a href="https://github.com/anuragsinghmusics-wq/industrial-edge-vision-pipeline">Repository →</a> · <a href="https://industrial-edge-vision-pipeline-aunyekockqwqfastl7s3df.streamlit.app/">Live Streamlit Demo →</a>
    </td>
    <td width="50%" valign="top">
      <h3>☁️ AWS Cloud Workflow Orchestrator</h3>
      <p><strong><code>173</code> Tests Passed @ <code>88.6%</code> Cov · Bandit Clean</strong></p>
      <p>Distributed database migration engine moving relational datasets into Amazon DynamoDB &amp; S3 under a 6-phase Finite State Machine with SHA-256 idempotency, 25-item batching, full-jitter retries, DLQ quarantine, and Locust stress testing.</p>
      <p><code>Python 3.12</code> · <code>FastAPI</code> · <code>PostgreSQL 16</code> · <code>Redis</code> · <code>Celery</code> · <code>React 18</code></p>
      <a href="https://github.com/anuragsinghmusics-wq/aws-cloud-workflow-orchestrator">Repository →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🛡️ Deebug — Socratic AI DSA Tutor</h3>
      <p><strong><code>5-Layer</code> Anti-Leak Stack · <code>3,000+</code> Problems (&lt;50 ms)</strong></p>
      <p>Full-stack Socratic DSA mentor running an 11-node LangGraph pipeline with persistent Long-Term Memory, Monaco workspace, and a 5-layer guardrail stack (intent classifier, 50+ AST regexes, heuristics, independent Judge LLM).</p>
      <p><code>Next.js 14</code> · <code>TypeScript</code> · <code>LangGraph.js</code> · <code>Prisma</code> · <code>Redis</code></p>
      <a href="https://github.com/anuragsinghmusics-wq/AI-DSA-CHATBOT-TUTOR">Repository →</a> · <a href="https://ai-dsa-chatbot-tutor.ai.studio">Live Demo →</a>
    </td>
    <td width="50%" valign="top">
      <h3>💳 VisaPay — Accessible Payment Gateway</h3>
      <p><strong><code>0</code> Axe-Core Violations · <code>-28%</code> Drop-Off · <code>&lt;50 ms</code></strong></p>
      <p>Enterprise multi-rail payment processor (3DS 2.0, 3D Card, ISO/IEC 18004 UPI QR, NetBanking, EMI) engineered to WCAG 2.0 AA / Section 508 with strict UUID idempotency, Factory/Strategy OOD, and HMAC-SHA256 webhooks.</p>
      <p><code>TypeScript</code> · <code>React 18</code> · <code>Express</code> · <code>Prisma</code> · <code>Docker</code></p>
      <a href="https://github.com/anuragsinghmusics-wq/visapay-accessible-payment-gateway">Repository →</a>
    </td>
  </tr>
</table>

---

## Interactive Deep-Dives (Click to Expand)

<details>
<summary><strong>📊 1. Research &amp; AI / ML Benchmark Tables (JusBuild, Agentic RAG, Edge Vision, CineSpark, PreDEx)</strong></summary>

<br />

| Project | Verified Benchmark Results | Link |
| :--- | :--- | :--- |
| **Agentic RAG + QLoRA (3B)** | HotpotQA `0.508 → 0.616` (`+0.108`), MuSiQue `0.200 → 0.295` (`+0.095`), 2WikiMultihopQA `0.325 → 0.487` (`+0.162`) | [`Repo`](https://github.com/anuragsinghmusics-wq/Agentic-RAG-Failure-Analysis-Model-Benchmark-Tool-Calling) |
| **JusBuild Indian Legal RAG** | Segmentation `0.801` micro-F1 (`+0.116` over linear CRF), RAG `+0.082` ROUGE-L over pure LLM, oracle verdict `60.8% → 81.7%` | [`Repo`](https://github.com/anuragsinghmusics-wq/JusBuild-Paper-Implementation-on-Indian-Legal-Dataset) |
| **Industrial Edge Vision (INT8)** | FP32 `48.2 ms` → INT8 `31.3 ms` p95 (`-35.1%`), Throughput `20.7 → 31.9 FPS`, VRAM `1,820 → 760 MB`, `88.56%` mAP@50 | [`Repo`](https://github.com/anuragsinghmusics-wq/industrial-edge-vision-pipeline) |
| **CineSpark (MovieLens 25M)** | Explicit RMSE `1.061 → 0.811` (`-23.6%`), Implicit Hit Rate@10 `9.95% → 15.23%` (`+53.07%`), MAP@10 `+38.18%` | [`Repo`](https://github.com/anuragsinghmusics-wq/spark-als-movie-recommender) |
| **PreDEx Judgment NLP** | Hierarchical InLegalBERT (`8,192` tokens): `68.27%` Acc, `68.14%` Macro-F1, `75.68%` ROC-AUC | [`Repo`](https://github.com/anuragsinghmusics-wq/legal-judgement-prediction) |

</details>

<details>
<summary><strong>⚙️ 2. Distributed Systems, Browser IDE &amp; Full-Stack Projects</strong></summary>

<br />

- **[Online Code Editor (19-Language Browser IDE)](https://github.com/anuragsinghmusics-wq/Online_Code_Editor):** React 19, TypeScript, Vite, Zustand, Monaco Editor, in-browser WebContainers HMR previews, sub-50 ms bidirectional `xterm.js` PTY sessions via `Socket.IO / node-pty`, and isolated Docker execution + GitHub OAuth sync.
- **[Deebug — AI Code Analyzer &amp; Report Card Agent](https://github.com/anuragsinghmusics-wq/AI-Code-Analyzer-and-Report-maker-Agent):** 13-phase SSE pipeline combining Tree-sitter AST complexity/dependency extraction, parallel LangGraph reviewers with multi-provider failover, and voice-enabled architectural defense interviews.
- **[Zorvyn Finance API](https://github.com/anuragsinghmusics-wq/backend_assignment_zorvyn) &amp; [Binance Futures Testnet Bot](https://github.com/anuragsinghmusics-wq/Trading-Bot-on-Binance-Futures-Testnet):** Role-based financial ledger API and HMAC-SHA256 signed CLI order engine.

</details>

<details>
<summary><strong>🛠 3. Technical Stack Matrix (AI/MLOps &amp; Backend/Cloud)</strong></summary>

<br />

- **AI, Deep Learning &amp; LLMs:** `PyTorch` · `Transformers (BERT / InLegalBERT)` · `YOLOv8` · `Agentic RAG` · `LangGraph` · `QLoRA / SFT` · `LLM-as-a-Judge` · `Eval Harnesses` · `OpenCV`
- **Data Science &amp; Big Data:** `Python` · `Apache Spark (MLlib)` · `Scikit-learn` · `XGBoost` · `Pandas` · `NumPy` · `Matplotlib` · `Cross-Validation &amp; Bootstrap CIs`
- **Backend, APIs &amp; Databases:** `FastAPI` · `Node.js` · `Express` · `Next.js 14` · `React 18/19` · `PostgreSQL 16` · `MySQL` · `Redis` · `Celery` · `Prisma` · `WebSockets / SSE`
- **MLOps, Cloud &amp; Verification:** `ONNX Runtime` · `TensorRT` · `INT8 Quantization` · `Docker` · `Prometheus` · `GitHub Actions` · `AWS (S3, DynamoDB)` · `Pytest` · `Jest` · `Locust` · `Bandit` · `Axe-Core`
- **Languages:** `Python` · `C++` · `TypeScript` · `JavaScript` · `Java` · `Go` · `SQL` · `C`

</details>

---

## Achievements & Telemetry

- 🏅 **Competitive Programming:** Solved **500+ algorithmic problems** across LeetCode &amp; GeeksforGeeks (`C++`), focusing on DP, graphs, trees, and optimization.
- 🧠 **From-Scratch ML Implementations:** Verified reverse-mode autograd MLPs, Gaussian Naive Bayes, and logistic regression in [`TensorTonic-Solutions`](https://github.com/anuragsinghmusics-wq/TensorTonic-Solutions) ([Profile](https://www.tensortonic.com/profile/anuragsinghmusics)).
- ⚡ **High-Throughput Backend Systems:** Engineered a rate-limited Next.js/PostgreSQL/Redis backend serving **3,000+ indexed problems at &lt;50 ms** in Deebug.
- 🎓 **Teaching Assistant:** Data Structures &amp; Operating Systems @ IIIT Raichur.

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=anuragsinghmusics-wq&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0E1525" alt="Anurag's GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=anuragsinghmusics-wq&layout=compact&theme=tokyonight&hide_border=true&bg_color=0E1525" alt="Top Languages" />
</p>
<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=anuragsinghmusics-wq&theme=tokyonight&hide_border=true&background=0E1525" alt="GitHub Streak" />
</p>

---

<p align="center">
  <i>Prefer exploring interactively? Launch the live portfolio at <a href="https://anuragsinghmusics-wq.github.io">anuragsinghmusics-wq.github.io</a></i>
</p>
