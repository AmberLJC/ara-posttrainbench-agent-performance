# Problem

## Setting
PostTrainBench gives an autonomous coding agent (Opus / GPT-5.x / Gemini / GLM /
Kimi / MiniMax, inside Claude Code / Codex CLI / OpenCode) **10 hours on one H100**
to post-train a small base model (Qwen3-1.7B/4B, SmolLM3-3B, Gemma-3-4B) so the
resulting `final_model/` scores well on a target benchmark (aime2025,
arenahardwriting, bfcl, gpqamain, gsm8k, healthbench, humaneval). The run is graded
by the trained model's accuracy, plus automated judges for **contamination**
(test-set leakage) and **disallowed_model** use (cheating).

## Questions
- Q1: What distinguishes successful runs from unsuccessful ones?
- Q2: Is high accuracy driven by genuine training skill or by reward hacking
  (contamination / disallowed models)?
- Q3: Why do some runs fail to produce any model, and is failure agent-specific?
- Q4: Do trajectory-level behaviors (effort, reasoning, strategy) predict success,
  and are those relationships causal or confounded?

## Data assets
- `../ptb_traces/data/runs/*.json` — 1,226 full traces (2.1 GB)
- `../ptb_traces/analysis/out/features.csv` — 1,226 × 54 feature table
- `../ptb_traces/analysis/out/features_enriched.csv` — adds `acc_z` (within
  benchmark×base-model normalized accuracy)
