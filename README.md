<h1 align="center">Hi, I'm Aayushi 👋</h1>

<p align="center">
  <b>Early-career engineer building AI systems that work <i>beyond the demo</i>.</b><br/>
  Agent infrastructure · grounded retrieval · LLM evaluation · reliable software
</p>

<p align="center">
  <a href="https://aayushisinha.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-aayushisinha.vercel.app-111111?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/aayushi-sinha-43b0a0281/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:sinhaaayushi19@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hi-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://aayushisinha.vercel.app/AayushiSinha_Resume.pdf"><img src="https://img.shields.io/badge/Résumé-PDF-4B5563?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Résumé"/></a>
</p>

---

### About me

I'm a Computer Science & Engineering graduate (B.Tech, 2026) based in Mumbai. I'm most interested in what happens **after** a system's first good answer: when tools fail, policies conflict, permissions matter, and the real engineering begins.

- 🔧 I like the work after the prototype runs: deployment, integrations, reliability, evaluation, and debugging
- 🧭 I'm drawn to **forward-deployed engineering**: understand what someone needs, build something useful, and stay with it until it works
- 🌱 Still early in my career and learning a lot. I'm looking for roles where I can build, ship, debug, and own meaningful work

---

### 🚀 Featured projects

Each project has an **interactive browser lab** on my [portfolio](https://aayushisinha.vercel.app/). You can edit requests, follow traces, and look at the failure modes yourself.

#### 🛡️ [MCP Gateway on Kubernetes](https://github.com/Sinna19/MCP-Gateway-on-Kubernetes): agent infrastructure
> *One front door. Clear boundaries.*

A team MCP gateway that routes agent tool calls, enforces role rules, and records outcomes through one shared path.
- Namespaced tool routing across services
- Role-aware access control and audit logging. Auth is checked on **every request**, so a revoked key stops working even inside an open session
- Chat and MCP share the same routing, role checks, and audit path, so no interface grants extra privileges
- Write confirmation for chat-initiated actions

`TypeScript` `MCP` `Kubernetes` `Helm` · **Deployed on k3s (Azure VM)**
<br/>[🧪 Interactive lab](https://aayushisinha.vercel.app/labs/mcp-gateway) · [🔍 Implementation walkthrough](https://aayushisinha.vercel.app/labs/mcp-gateway?view=implementation)

#### 🛍️ [Aster & Row](https://github.com/Sinna19/aster-row-agent): grounded support agent
> *Useful answers need reliable foundations.*

A Python customer-support agent that won't make up order details or rely on outdated policy.
- Hybrid lexical + semantic retrieval
- Explicit **source authority**: a relevant document isn't automatically an authoritative one
- A conflict registry flags it when official documents disagree, instead of quietly picking one
- Customer-safe order lookup tool that only exposes safe fields

`Python` `RAG` `scikit-learn` `Streamlit` · **Live on Streamlit**
<br/>[🌐 Live app](https://retail-support-ai.streamlit.app/) · [🧪 Interactive lab](https://aayushisinha.vercel.app/labs/aster-row) · [🔍 Implementation walkthrough](https://aayushisinha.vercel.app/labs/aster-row?view=implementation)

#### 🧪 [Eval Harness](https://github.com/Sinna19/Eval-Harness): AI reliability
> *A green check is the start of a question.*

An evaluation suite for policy-bound support agents. A plausible final answer can still hide a policy violation or a contradiction earlier in the conversation.
- Single-turn and multi-turn conversation cases
- Deterministic rules, gates, and LLM-as-judge scoring
- Baseline regression and stability checks
- Tests the graders too: a keyword match can "pass" a sentence that contradicts the policy

`Python` `LLM Evaluation` `Groq` `Testing`
<br/>[🧪 Interactive lab](https://aayushisinha.vercel.app/labs/eval-harness) · [🔍 Implementation walkthrough](https://aayushisinha.vercel.app/labs/eval-harness?view=implementation)

---

### 🧰 Skills & tools

**Languages**
<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>

**AI / ML**
<br/>
<img src="https://img.shields.io/badge/Model%20Context%20Protocol-000000?style=flat-square&logo=anthropic&logoColor=white"/>
<img src="https://img.shields.io/badge/RAG-6B46C1?style=flat-square"/>
<img src="https://img.shields.io/badge/LLM%20Evaluation-0F766E?style=flat-square"/>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/Groq-F55036?style=flat-square"/>

**Infrastructure & deployment**
<br/>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/>
<img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white"/>
<img src="https://img.shields.io/badge/k3s-FFC61C?style=flat-square&logo=k3s&logoColor=black"/>
<img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white"/>
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white"/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>

**What I'm good at**
- Designing **permission boundaries** and audit paths for agents that call real tools
- Building **grounded retrieval** that considers where a source came from, not just how similar it is
- Writing **evaluations** that catch what a single score misses
- Taking a project from **prototype → debug → deploy**

---

### 📝 Things I've learned

| | |
|---|---|
| **Put the boundary in one place.** | Different interfaces shouldn't quietly grant different privileges. |
| **Relevant doesn't mean authoritative.** | An agent needs to know about its sources, not just their similarity scores. |
| **Test the grader, too.** | Calibration, regression, and reading the failures matter more than a green score. |

---

<p align="center">
  <i>Interested in AI systems, agent infrastructure, or a problem that needs a thoughtful builder?</i><br/>
  <a href="https://aayushisinha.vercel.app/">Explore my portfolio →</a>
</p>
