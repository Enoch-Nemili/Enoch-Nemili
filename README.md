<h2>Enoch Nemili</h2>

**AI Engineer · LLM guardrails, evaluation and retrieval systems**

[![Portfolio](https://img.shields.io/badge/Portfolio-enoch--nemili.github.io-111827?style=flat-square)](https://enoch-nemili.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-enoch--nemili-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/enoch-nemili/)
[![Email](https://img.shields.io/badge/Email-enoch.nemili%40gwmail.gwu.edu-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:enoch.nemili@gwmail.gwu.edu)

I'm a Master's student in Computer Science at **George Washington University** (graduating Dec 2027), with **3+ years of industry experience** in backend and data systems.

These days I'm working on one question: **how do you put an AI model in front of real customers without it leaking data, being tricked, or costing too much?** Every project below is a piece of that answer, and each one comes with tests and real measurements, not just a demo.

**Working on**

- **Keeping AI safe:** catching personal data, hidden instructions and made-up answers before they reach a model or a customer.
- **Proving AI works:** testing AI systems the way you'd test any other software, so a change that makes things worse never ships.
- **Keeping AI affordable:** sending easy questions to small, cheap models and saving the big ones for hard questions.
- **Next:** a smarter router for running large models on your own servers.

### How my projects fit together

Most of my AI projects are pieces of one system. Each piece was built, tested and measured on its own, then plugged into the whole.

```mermaid
flowchart LR
    RT["Red Team Lab<br/>attacks the guardrails"] -->|finds holes to fix| AE["Aegis<br/>guardrails"]
    AE -->|checks everything going in and out| HA
    DA["Dispute Agent<br/>AI support agent"] -->|runs inside| HA
    GW["LLM Gateway<br/>controls model traffic and cost"] -->|carries every AI call| HA
    EF["EvalForge<br/>tests every release"] -->|blocks changes that make it worse| HA
    HA(["Harborline Assist<br/>the full system"])
    PM["PaperMind<br/>search over research papers"] -->|its testing method became a skill| SB["skillbench<br/>proves AI skills help"]
```

### Featured work

<p>
  <a href="https://enoch-nemili.github.io/harborline-assist/"><img src="https://raw.githubusercontent.com/Enoch-Nemili/Enoch-Nemili.github.io/main/assets/harborline-assist.png" width="49%" alt="Harborline Assist: four projects wired into one AI platform service"></a>
  <a href="https://enoch-nemili.github.io/dispute-agent/"><img src="https://raw.githubusercontent.com/Enoch-Nemili/Enoch-Nemili.github.io/main/assets/dispute-agent.png?v=2" width="49%" alt="Dispute Agent: a bank agent that can't move money alone"></a>
</p>
<p>
  <a href="https://enoch-nemili.github.io/redteam-lab/"><img src="https://raw.githubusercontent.com/Enoch-Nemili/Enoch-Nemili.github.io/main/assets/redteam-lab.png?v=2" width="49%" alt="Red Team Lab: automated red-teaming of LLM guardrails"></a>
  <a href="https://enoch-nemili.github.io/llm-gateway/"><img src="https://raw.githubusercontent.com/Enoch-Nemili/Enoch-Nemili.github.io/main/assets/llm-gateway.png?v=2" width="49%" alt="LLM Gateway: routing, semantic cache, budgets and metrics"></a>
</p>
<p>
  <a href="https://enoch-nemili.github.io/evalforge/"><img src="https://raw.githubusercontent.com/Enoch-Nemili/Enoch-Nemili.github.io/main/assets/evalforge.png?v=2" width="49%" alt="EvalForge: release gates for prompts and models"></a>
  <a href="https://enoch-nemili.github.io/aegis-ai/"><img src="https://raw.githubusercontent.com/Enoch-Nemili/aegis-ai/main/docs/social-preview.png" width="49%" alt="Aegis AI: guardrails for LLM apps"></a>
</p>
<p>
  <a href="https://enoch-nemili.github.io/skillbench/"><img src="https://raw.githubusercontent.com/Enoch-Nemili/skillbench/main/docs/social-preview.png" width="49%" alt="skillbench: Agent Skills that come with evidence"></a>
  <a href="https://enoch-nemili.github.io/papermind/"><img src="https://raw.githubusercontent.com/Enoch-Nemili/papermind/main/docs/social-preview.png" width="49%" alt="PaperMind: MCP server for research-paper RAG"></a>
</p>
<p>
  <a href="https://enoch-nemili.github.io/sentryeye/"><img src="https://raw.githubusercontent.com/Enoch-Nemili/sentryeye/main/docs/social-preview.png" width="49%" alt="SentryEye: budget-aware traffic-incident detection"></a>
  <a href="https://enoch-nemili.github.io/ecommerce-recsys/"><img src="https://raw.githubusercontent.com/Enoch-Nemili/ecommerce-recsys/main/docs/social-preview.png" width="49%" alt="E-Commerce RecSys: clickstream to serving API"></a>
</p>
<p>
  <a href="https://enoch-nemili.github.io/codeagent-ai/"><img src="https://raw.githubusercontent.com/Enoch-Nemili/codeagent-ai/main/docs/social-preview.png" width="49%" alt="CodeAgent: multi-agent code review"></a>
</p>

| Project | What it does | What I found |
|---|---|---|
| **[Harborline Assist](https://github.com/Enoch-Nemili/harborline-assist)** | Puts an AI support agent behind safety checks, cost controls and human approval | With the safety layer, **no customer personal data reached the AI** (vs 4 items without it), and nothing legitimate was filtered out |
| **[Dispute Agent](https://github.com/Enoch-Nemili/dispute-agent)** | An AI agent that handles card disputes for a bank, but can never move money on its own | **0 of 240 conversations moved money without a person approving it.** It also exposed a bug in my own instructions that made it dispute the wrong charge, now fixed |
| **[Red Team Lab](https://github.com/Enoch-Nemili/redteam-lab)** | Attacks my own guardrails with 207 tricks to see what gets through | Attacks getting through fell from **79% to 4%**, with no normal requests blocked by mistake |
| **[LLM Gateway](https://github.com/Enoch-Nemili/llm-gateway)** | One front door for many AI models that routes, caches and tracks spending | **Cut cost in half** and total time by 44%, with every answer still correct |
| **[EvalForge](https://github.com/Enoch-Nemili/evalforge)** | Automated tests for AI apps, so a worse prompt or model can't ship | Caught that the AI "judge" changes its mind **45% of the time** when two answers swap places, so I stopped trusting side-by-side scores |
| **[Aegis AI](https://github.com/Enoch-Nemili/aegis-ai)** | Guardrails that check AI inputs and outputs for personal data, attacks and made-up facts | 6 guardrails, plus a fix for a bug where one user's data could leak into another's request |
| **[skillbench](https://github.com/Enoch-Nemili/skillbench)** | Tests whether "skills" (instructions for AI agents) actually make their work better | With the debugging skill, the AI wrote a proper test **every time (6/6)**, versus never without it |
| **[PaperMind](https://github.com/Enoch-Nemili/papermind)** | Lets AI assistants search and cite a library of research papers | Finds the right paper in the top 5 results **97% of the time** |
| **[SentryEye](https://github.com/Enoch-Nemili/sentryeye)** | Spots traffic crashes in CCTV video without paying an expensive AI to watch every frame | **~99% fewer expensive AI calls**, while still flagging 81% of real accidents for review |
| **[E-Commerce RecSys](https://github.com/Enoch-Nemili/ecommerce-recsys)** | Turns 5 million shopping clicks into fast product recommendations | Answers in **12 ms** even for the slowest 5% of requests |
| **[CodeAgent](https://github.com/Enoch-Nemili/codeagent-ai)** | A team of AI reviewers that checks pull requests for bugs, style and security | Found it was silently throwing away correct findings; fixing that raised bugs caught from **50% to 75%** |

Every project has a website you can open from its card above.

### How I work

- **Measure first, then claim.** Every number here comes from a real run, and the scripts are in the repos.
- **Report what didn't work.** Each project lists its weak spots and the experiments that failed, right next to the results.
- **Turn every bug into a test.** When testing finds a problem, a test is added so it can't come back.

### Toolbox

| Area | Tools |
|---|---|
| LLM & agents | LangGraph, MCP, OpenAI, Gemini, Ollama, Pydantic, RAG, LLM evaluation |
| ML | PyTorch, LightGBM, scikit-learn, YOLOv11, ONNX, FAISS |
| Backend | Python, FastAPI, Java 17, Spring Boot, REST |
| Data | PostgreSQL + pgvector, Redis, Elasticsearch, Kafka, Apache Spark |
| Delivery | Docker, GitHub Actions, pytest, Prometheus, Grafana, Locust |

**Open to** full-time software engineering roles in AI infrastructure, backend and ML systems.
