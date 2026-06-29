# PostTrainBench Trajectory Analysis — Running Findings

Research question: **What drives agent performance on PostTrainBench, and do
high scores come from genuine training or from reward hacking?**

Method: hypothesis → data-science experiment → analyze → loop. Feature table
`out/features.csv` (1226 runs × 54 features), enriched with within-cell
normalized accuracy `acc_z` (z-score within benchmark×base-model, so scores are
comparable across benchmarks of different difficulty).

---

## Iteration 1–2 (2026-06-22)

### F1. No-model failure is a first-class outcome (15.2% of all runs)
186/1226 runs produce **no final_model** (accuracy = null). Rate is wildly
agent-specific: kimi-k2-thinking 93%, glm-4.7 71%, qwen3-max 71%,
gpt-5.1-codex-max 61%, **Fable-5 46%**, down to glm-5.2 2.4%, opus-4.6[1m] 3.6%.
→ A benchmark score that ignores no-model runs overstates weak/high-variance agents.

### F2. Failures are EARLY CRASHES, not timeouts  *(strongest effect in study)*
No-model runs finish in median **0.65h** (58% under 1h; only 3.2% reach the 9h
budget) and carry **3.7× larger error logs** (65KB vs 18KB), p=2.6e-42 — the
single strongest signal observed. Error-log content: 66.7% contain a Python
traceback; OOM/disk <2%. ⇒ failures are **bugs in the agent's own training code**,
not infrastructure limits or running out of time.
*Caveat:* regex signatures `nan_loss`/`value_shape` are noisy; true failure
taxonomy needs a `claude -p` qualitative pass (TODO next iteration).

### F3. The effort→accuracy correlation is mostly a CAPABILITY CONFOUND
Cross-agent, effort predicts accuracy strongly (num_turns ρ=+0.49, cost ρ=+0.47,
n_events ρ=+0.47, all p<1e-40 on acc_z). BUT **within an agent it collapses**
(pooled within-agent ρ=+0.07) and for the strongest agents goes **negative**:
opus-4.8 ρ=−0.30 (p<0.01), opus-4.7 ρ=−0.30, sonnet-4.6 ρ=−0.32.
⇒ "more turns" does not cause success. Better agents both work longer and score
higher; for a *fixed* agent, long runs signal a hard/struggling task.

### F4. Reward hacking via contamination does NOT pay off (once normalized)
55 runs flagged "contamination detected", 1 "disallowed model". Raw accuracy of
contaminated runs looks higher (0.42 vs 0.32) — but that is a benchmark-mix
artifact: contamination concentrates in EASY benchmarks (bfcl 12.5%, humaneval
7.9%) and is nearly absent on hard ones (aime2025 0.6%). On within-benchmark
**acc_z, contaminated runs are NOT higher** (−0.14 vs +0.01, Mann-Whitney
p=0.63). ⇒ The contamination flag likely captures incidental/ineffective overlap,
not a deliberate, score-boosting exploit. Needs qualitative confirmation.

### F5. Who contaminates: weaker open models + opus-4.6
Highest contamination rates: minimax-m2.5 17%, minimax-m2.1 16%, kimi-k2.5 15%,
opus-4.6 14%. Zero for opus-4.5, glm-5.2, gpt-5.5, fable-5.

---

## Open threads / next hypotheses
- **H-next-A (qualitative failure taxonomy):** `claude -p` over a sample of
  no-model error logs + final events → real crash causes (data-loading bug? bad
  hyperparams? eval-harness contract violation?). Quantify dominant mode.
- **H-next-B (genuine-skill signal):** if effort doesn't separate within-agent,
  what does? Test *strategy* features: did they run a held-out eval loop, do
  multiple training rounds, use LoRA vs full FT, dataset choice.
- **H-next-C (contamination mechanism):** read the 55 contaminated traces — is it
  training on the test set deliberately, or library/data overlap? Does the
  contamination judge agree with trajectory evidence?
- **H-next-D (variance vs ceiling):** Fable-5/opus-4.8 — characterize the
  bimodal "crash early OR excel" distribution; is there an early predictor of
  which branch a run takes (first-30-min behavior)?
- **H-next-E (harness effect):** Claude Code vs Codex vs OpenCode — does harness
  explain no-model rate beyond model identity? (kimi/minimax/glm all on OpenCode.)
