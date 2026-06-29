# Understanding Agent Performance on PostTrainBench

Agent-Native Research Artifact (ARA). What drives LLM-agent performance when post-training
small models under a fixed compute budget — genuine training skill or reward hacking?
Across 1,226 agent runs (22 agents, 7 benchmarks, 4 base models).

- 🎞️ **Interactive visualization:** open `trajectory.html`, or view it rendered at
  https://cdn.jsdelivr.net/gh/AmberLJC/ara-posttrainbench-agent-performance@main/trajectory.html
- 🌐 **ARA Hub:** https://www.evolvinglab.ai/ara?repo=AmberLJC/ara-posttrainbench-agent-performance

## Layout
- `PAPER.md` — synthesis (claims C01–C15, headline, follow-ups)
- `logic/` — current best understanding (problem, claims) — MUTABLE
- `trace/` — exploration tree, sessions, PM reasoning — APPEND-ONLY
- `evidence/` — raw experiment outputs (exp01–exp10, audits) — APPEND-ONLY
- `staging/` — observations awaiting closure
