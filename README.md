# Nikhil Pandey

**I build AI agents, the environments they run in, and the checks that tell you when to trust them.**
Boston, MA · moving to SF or NYC · M.S. Information Systems, Northeastern (Dec 2026) · available January 2027

---

### What I'm looking for

A founding or early engineering role at an AI startup working on **coding agents, RL environments, evals, or production agent infrastructure**. I want to own a hard problem end to end, talk to the people using what I build, and ship every week. If your team is building the layer that makes agents reliable, I'd like to talk.

### The thing I keep coming back to

I once audited a model's confidence against reality: rows it scored 0.8 to 1.0 were confirmed on the page only 42% of the time. It was most certain exactly where it was wrong, and we had been routing human review by that number.

Since then I build the gates: deterministic verifiers that override the model when it contradicts its source, eval harnesses that reject changes before they ship, and noise estimates on every result. Generating code is no longer the bottleneck. Verifying it is.

---

### Now building: [noticewise](https://github.com/nikhilp0799/noticewise) · *just started, plan public, results posted as they land*

People lose benefits they still qualify for because of paperwork, not eligibility: in the Medicaid unwinding, 69% of disenrollments were for procedural reasons. noticewise is a voice-first, multilingual assistant: photograph an official letter, ask in your own language what it means, and hear the deadline, what to send, a checklist and a draft reply. It runs on small vision, speech and language models that keep sensitive documents on hardware you control. The rule that shapes everything: **no date, amount or case number is spoken unless a verifier ties it to the place in the photo it came from**, and the headline metric is zero confidently wrong deadlines.

The build covers the whole stack, each step measured against an alternative: document vision (OCR vs VLM), speech (cascade vs end-to-end), retrieval over program rules, tool-calling agents over MCP, a grounding verifier and prompt-injection suite, an eval harness gated in CI, vLLM and Apple-Silicon serving, quantization, and SFT, GRPO and multi-turn RL with reward hacking watched for on purpose. Scope comes from conversations with benefits navigators first.

---

### Recent work

**Terminal-Bench 3 study** · *can a fully specified, honestly graded task beat a frontier coding agent?*
I built original Terminal-Bench 3 tasks in Harbor (finance and data engineering) and ran Claude Opus 5 and gpt-5.6-sol on them repeatedly in Docker sandboxes, after blind kill-tests. Every task is deterministic and uncheatable: the oracle scores 1.0, while no-op and scripted cheat agents score 0. Every apparent model failure traced back to ambiguity in my own spec, never the model. The only difficulty that held was an unstated concurrency window the agent's own tests could not trigger.

**EQD Risk Engine** · [eqd-risk-engine.vercel.app](https://eqd-risk-engine.vercel.app/) · *built from scratch, runs every weekday on live option data*
Volatility surfaces, Monte Carlo pricing of exotics, VaR, stress tests and a daily P&L explain, plus a tool-using LLM agent that investigates any day the model cannot explain. I took the average daily unexplained P&L from 105bp to about 3bp of book value, one measured cause at a time. The agent is scored by a benchmark with answer keys (clean-day accuracy 0% to 94%) and a fact-checker with zero false alarms. 2,000+ tests, and every wrong turn is written down next to its fix.

**Shizen** · AI & Data Engineer · Jan to Apr 2026
Broke a Python monolith into microservices and built the agent and data layer: tool-calling agents that find and verify company disclosures, LLM extraction where every one of 28K+ figures cites its page, a two-timeline store that answers "what did we know, and when", and A/B evals that block prompt changes with no measured gain. Cut cost per company 49%. Used Claude Code daily across nine repos, with file-based agent memory and hooks that enforce guardrails.

**SociaBee** · Early Engineer (part-time) · Sep 2026 to present
React Native and TypeScript app on a Python and PostgreSQL API. Exactly-once ledger crediting, per-account isolation enforced by tests, and a CI pipeline proven to block every deliberately injected defect.

**Civica** · 2022 to 2024 · Distributed PySpark on Databricks for financial and healthcare clients, 50K+ documents a day.

---

### Stack

**Agents and evals:** Claude Code, Codex, MCP, function calling, PydanticAI, Harbor, eval harnesses, A/B gating, calibration audits, golden-file tests
**ML and RL:** PyTorch, Hugging Face Transformers, PPO, A*-PO, REINFORCE, MCTS, scikit-learn, Modal
**Retrieval and data:** RAG, Pinecone, embeddings, Document AI, PostgreSQL, DuckDB, Redis, PySpark, Databricks, Airflow
**Product and infra:** Python, TypeScript, SQL, FastAPI, Next.js, React, React Native, Docker, GitHub Actions, GCP, AWS, Azure
**Quant:** Monte Carlo, VaR and ES, backtesting, PCA, stress testing

### Reach me

[LinkedIn](https://www.linkedin.com/in/nikhilpandey19) · [Live project](https://eqd-risk-engine.vercel.app/) · npandey0799@gmail.com
