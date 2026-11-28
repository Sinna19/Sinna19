# Hi, I'm Aayushi

I like figuring out how things work, and I'm most interested in them right after they stop working.

I'm a CS grad (2026) in Mumbai. I'm early in my career and building in public while I look for my first role. I keep coming back to what happens after the demo: a request that arrives with a revoked key, two official policy docs that disagree, a test that goes green for the wrong reason. I've learned the most from those, so they're most of what I build.

Eventually I want to do forward-deployed work. That means sitting with someone's actual problem, building the thing, and staying until it holds up.

---

### What I've built, and what each one taught me

**[MCP Gateway on Kubernetes](https://github.com/Sinna19/MCP-Gateway-on-Kubernetes)**
<br/>The question that shaped this one was what happens if someone's key gets revoked while their session is still open. So auth is checked on every request, not once at login. Chat and MCP also share the same routing, role checks and audit log, so neither one is a quiet back door. Runs on k3s on an Azure VM.
<br/><sub>`TypeScript` `MCP` `Kubernetes` `Helm` · [lab](https://aayushisinha.vercel.app/labs/mcp-gateway) · [how it works](https://aayushisinha.vercel.app/labs/mcp-gateway?view=implementation)</sub>

**[Aster & Row](https://github.com/Sinna19/aster-row-agent)**
<br/>A support agent for a made-up store. What I took away is that the most *relevant* document isn't always the *right* one. So it tracks which sources are authoritative, and when two official docs disagree, it says so instead of picking one. Order lookups only ever show safe fields.
<br/><sub>`Python` `hybrid retrieval` `scikit-learn` `Streamlit` · [live app](https://retail-support-ai.streamlit.app/) · [lab](https://aayushisinha.vercel.app/labs/aster-row) · [how it works](https://aayushisinha.vercel.app/labs/aster-row?view=implementation)</sub>

**[Eval Harness](https://github.com/Sinna19/Eval-Harness)**
<br/>A keyword check can "pass" an answer that contradicts the policy it's checking, and that bothered me enough to build this. It runs single- and multi-turn cases through hard rules and an LLM judge, compares each run against a baseline, and tests the graders as well as the agent.
<br/><sub>`Python` `LLM evaluation` `Groq` · [lab](https://aayushisinha.vercel.app/labs/eval-harness) · [how it works](https://aayushisinha.vercel.app/labs/eval-harness?view=implementation)</sub>

Each project has a small interactive lab on [my site](https://aayushisinha.vercel.app/). You can send your own requests and watch where things break.

---

### Right now

- Starting to contribute to [LiteLLM](https://github.com/BerriAI/litellm). My first PR is in review.
- Wiring LiteLLM into the eval harness so the same cases can run across different model providers
- Looking for my first role in AI engineering, agent infrastructure or forward-deployed work. Remote or anywhere.

### Notes to self

- Put the permission check in one place.
- Relevant ≠ authoritative.
- A green check is the start of a question.

---

Build it. Break it. Understand it. Improve it.

[portfolio](https://aayushisinha.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/aayushi-sinha-43b0a0281/) · [email](mailto:sinhaaayushi19@gmail.com) · [résumé](https://aayushisinha.vercel.app/AayushiSinha_Resume.pdf)
