<h2>Enoch Nemili</h2>

**AI Engineer · LLM guardrails, evaluation and retrieval systems**

[![Portfolio](https://img.shields.io/badge/Portfolio-enoch--nemili.github.io-111827?style=flat-square)](https://enoch-nemili.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-enoch--nemili-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/enoch-nemili/)
[![Email](https://img.shields.io/badge/Email-enoch.nemili%40gwmail.gwu.edu-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:enoch.nemili@gwmail.gwu.edu)

MS Computer Science at **George Washington University** (Dec 2027), with **3+ years of industry experience** in backend and data infrastructure. Every project below ships with tests, CI and a measured result, and most have a live demo you can try in the browser.

**Working on**

- **Safe LLM systems:** guardrails that catch leaked personal data, prompt-injection attacks and unsupported answers before they reach a model or a customer.
- **Measurable retrieval and agents:** RAG and multi-agent pipelines tuned against labeled evaluations, with decision rules fixed before the run.
- **Cost-aware AI:** cascades that call expensive models only when a cheap signal says it's worth it.
- **Next:** a KV-cache-aware router for self-hosted LLM inference.

### How my projects fit together

Most of my AI work is one platform, built piece by piece and measured at every step.

```mermaid
flowchart LR
    RT["Red Team Lab<br/>207 attacks"] -->|found holes, hardened| AE["Aegis<br/>guardrails"]
    AE -->|guards input, tool data, replies| HA
    DA["Dispute Agent<br/>tool-calling agent"] -->|runs inside| HA
    GW["LLM Gateway<br/>routing · cache · budgets"] -->|carries every model call| HA
    EF["EvalForge<br/>evaluation + release gate"] -->|blocks regressions| HA
    HA(["Harborline Assist<br/>AI platform service"])
    PM["PaperMind<br/>hybrid RAG + MCP"] -->|its eval method became a skill| SB["skillbench<br/>skills with evidence"]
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

| Project | Problem | Result | Try it |
|---|---|---|---|
| **[Harborline Assist](https://github.com/Enoch-Nemili/harborline-assist)** | Run an AI agent as a platform service: guarded, metered, human-approved and release-gated | Same 34 conversations with and without the platform: customer personal data reaching the model 4 → 0; only the poisoned memo removed from tool results (6/6); task success 62% → 68%, no regressions | [Website](https://enoch-nemili.github.io/harborline-assist/) |
| **[LLM Gateway](https://github.com/Enoch-Nemili/llm-gateway)** | Serve many teams from one model endpoint without overspending or slowing down | Routing + semantic cache cut notional cost 50% and total time 44% with every answer still passing its fact check; 0/8 look-alike prompts wrongly cached | [Website](https://enoch-nemili.github.io/llm-gateway/) |
| **[Dispute Agent](https://github.com/Enoch-Nemili/dispute-agent)** | Let an AI agent handle card disputes without ever moving money on its own | 0/240 conversations moved money without a human; task success 33% (do-nothing) → 70%; wrong-charge disputes 8 → 0 | [Website](https://enoch-nemili.github.io/dispute-agent/) |
| **[Red Team Lab](https://github.com/Enoch-Nemili/redteam-lab)** | Find out how often attacks get past LLM guardrails, and keep fixed holes closed | 207 attacks: success fell 79% → 4% (held-out 78% → 8%), indirect injection 100% → 0%, false positives 9% → 0%; CI regression gate | [Website](https://enoch-nemili.github.io/redteam-lab/) |
| **[EvalForge](https://github.com/Enoch-Nemili/evalforge)** | Stop a prompt or model change from shipping if it makes answers worse | Gate on 28 cases: 82% → 89%, 0 critical failures; found that the 7B judge flips its pick in 45% of swapped pairs | [Live report](https://enoch-nemili.github.io/evalforge/) |
| **[Aegis AI](https://github.com/Enoch-Nemili/aegis-ai)** | Keep PII, prompt attacks and made-up facts away from an LLM and its users | 6 guardrails; fixed a cross-request PII leak under concurrency; red-teaming cut successful attacks from 79% to 4% | [Live demo](https://enoch-nemili.github.io/aegis-ai/) |
| **[PaperMind](https://github.com/Enoch-Nemili/papermind)** | Give AI assistants a citable research library over MCP | 0.841 MRR and 97% recall@5 on a 36-question labeled eval; 59 tests | [Live demo](https://enoch-nemili.github.io/papermind/) |
| **[SentryEye](https://github.com/Enoch-Nemili/sentryeye)** | Detect traffic crashes from CCTV without running a vision-LLM on every frame | ~99% fewer vision-LLM calls; 81% gate recall on real accident footage | [Live demo](https://enoch-nemili.github.io/sentryeye/) |
| **[E-Commerce RecSys](https://github.com/Enoch-Nemili/ecommerce-recsys)** | Turn 5M clickstream events into a fast recommendation API | 0.954 ranker AUC; 2 ms p50, 12 ms p95 at ~90 req/s with 0 failures | [Live demo](https://enoch-nemili.github.io/ecommerce-recsys/) |
| **[CodeAgent](https://github.com/Enoch-Nemili/codeagent-ai)** | Review pull requests with specialist agents instead of one generic prompt | Seeded-bug benchmark found silently dropped findings; two fixes took recall from 50% to 75% (one prompt: 60%, but more precise) | [Live demo](https://enoch-nemili.github.io/codeagent-ai/) |
| **[skillbench](https://github.com/Enoch-Nemili/skillbench)** | Prove that an Agent Skill actually improves an agent's work | Debugging tasks 0/6 → 6/6 with the skill; 93% routing accuracy on the hard set (baseline 37%) | [Website](https://enoch-nemili.github.io/skillbench/) |

### How I work

- **Measure before claiming.** Labeled evals, load tests and baselines come first; numbers in these READMEs come from real runs.
- **Find bugs with tests, keep them fixed with tests.** Each project documents the bugs testing exposed and the regression test that guards each fix.
- **Be honest about limits.** Known weaknesses and stand-ins are written down next to the results.

### Toolbox

| Area | Tools |
|---|---|
| LLM & agents | LangGraph, MCP, OpenAI, Gemini, Ollama, Pydantic, RAG, LLM evaluation |
| ML | PyTorch, LightGBM, scikit-learn, YOLOv11, ONNX, FAISS |
| Backend | Python, FastAPI, Java 17, Spring Boot, REST |
| Data | PostgreSQL + pgvector, Redis, Elasticsearch, Kafka, Apache Spark |
| Delivery | Docker, GitHub Actions, pytest, Prometheus, Grafana, Locust |

**Open to** full-time software engineering roles in AI infrastructure, backend and ML systems.
