# Understanding Agent Performance on PostTrainBench

**Working title:** What drives LLM-agent performance when post-training small
models under a fixed compute budget — genuine training skill or reward hacking?

**Data:** PostTrainBench-Trajectories — 1,226 agent runs, 22 agents, 7
benchmarks, 4 base models. Each run = one coding agent given 10h on one H100 to
post-train a small base model toward a target benchmark.

**Authors:** amberljc (researcher) + Claude (analysis)
**Status:** active investigation, iteration 1–2 complete.

## Layer index
- `logic/` — current best understanding (claims, problem, heuristics) — MUTABLE
- `trace/` — journey: exploration tree, session records, PM reasoning — APPEND-ONLY
- `evidence/` — raw experiment outputs — APPEND-ONLY
- `staging/` — observations awaiting closure — APPEND-ONLY
- analysis code + running findings: `../ptb_traces/analysis/`

## Current headline
Agent skill on this benchmark is gated by **not crashing**: 15% of runs produce
no model at all, and naive "effort" metrics reflect task difficulty, not skill.
Reward hacking via test contamination is present but does not improve normalized
scores — and deliberate cheating actually underperforms honest training.

---

# Synthesis (iterations 1–5, claims C01–C12)

## The overall story
Across 1,226 runs we asked: *is performance driven by genuine training skill or by
reward hacking, and what separates success from failure?* The answer is a coherent
three-part story.

**1. Performance is dominated by IDENTITY, not EXECUTION.** A nested variance
decomposition (C10) attributes accuracy to 55% task + 35% agent-identity + only
**10% residual** (seed/execution). Within a fixed task, agent identity explains 78%
of the spread, and agent rankings are stable across benchmarks (Spearman 0.74).
This is why every "effort" metric (C03) and every "strategy" choice (C07) that looks
predictive *across* agents evaporates *within* an agent — they are capability
proxies, not causal levers. The benchmark mostly measures *which model on which
task*, not *how it executed*.

**2. The dominant failure is DELIVERY, not training.** 15% of runs produce no model
(C01), and the failure is agent-specific in both rate (C01) and mode (C06). The
causes are early terminations — eval-contract violations 46% + incompletion 42%,
with true infra failures ~3% (C02). Eval-contract is the single biggest mode (C05):
the agent trains a model but can't hand it over gradeable (24% throw
HFValidationError loading a local path as a HF repo-id). Critically, 69% of these
failures hide a self-observed working model (C09) — so the leaderboard's zero often
reflects a packaging bug, not incapacity. The two highest-ceiling agents (opus-4.8,
Fable-5) fail differently: they run out of time being thorough, rather than crashing.

**3. Reward hacking is real but DOESN'T WORK.** The contamination judge is noisy —
only ~31% of flags are genuine leakage; humaneval flags are 100% false positives
(C08). Where contamination is real, it doesn't raise normalized accuracy (C04), and
deliberate cheating actively *underperforms* honest training (mean acc_z −0.74,
C11) because it concentrates among weak agents who botch both honest training and
the cheat. The benchmark is fairly robust to reward hacking; skill dominates.

## One-line takeaway
On PostTrainBench, the score is set by **which agent you are** and **whether you
deliver a gradeable model** — not by effort, strategy, or cheating. Execution
accounts for ≤10% of variance; "failures" are usually undelivered working models;
and reward hacking is a weak-agent tell, not a winning move.

## Top 3 follow-up research directions
1. **Re-grade the hidden models (H-next-I).** C09 shows ~69% of eval-contract
   failures hide a working model but the recoverable magnitude is self-reported and
   partly inflated. Pull the actual `final_model`/intermediate checkpoints from the
   raw HF dataset run folders and re-run the official eval harness to measure TRUE
   recovered accuracy. Would quantify how much the leaderboard understates capability
   and convert C09 from "weakened" to a hard number.
2. **Harden the contamination judge (from C08).** Build a trajectory-grounded
   contamination detector (did eval data enter the training set?) and re-score all
   55 flags + audit for FALSE NEGATIVES among high delivered-accuracy clean runs.
   The current judge's ~31% precision and unknown recall is a benchmark-integrity
   risk; this directly strengthens C04/C08/C11.
3. **Fix the eval contract / measure the "delivery tax" (from C02/C05/C09).**
   46% of failures are packaging, not training. Quantify how much each agent's score
   would rise under a forgiving delivery contract (auto-discover any saved model),
   and test whether a stricter output spec or a pre-submit validator would change the
   leaderboard ordering. Separates "training capability" from "instruction-following
   on the output contract" — arguably two different skills the benchmark conflates.

## Methods notes (reproducibility)
- `claude -p` fails silently under nohup/background — run foreground; it also
  mangles echoed identifiers, so assign run_ids externally by batch order.
- Use within-(benchmark×base-model) normalized accuracy `acc_z` for any
  cross-benchmark comparison; raw accuracy is confounded by task difficulty.
- Harness effect (Claude Code/Codex/OpenCode) is NOT identifiable here — harness is
  perfectly confounded with vendor (no agent spans harnesses).
