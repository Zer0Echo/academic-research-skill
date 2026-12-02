---
name: academic-research
description: >-
  Enforces end-to-end scientific objectivity, pre-method bottleneck measurement,
  falsification-driven experimental rigor, full-lineage anti-leakage hygiene,
  2-year CCF-A benchmark/baseline alignment, steelmanned official baseline
  reproduction, capacity-scaling parity, independent Gate-4 receipt verification,
  plain deductive academic paper writing, LaTeX table typography, and De-AI
  print-ink scientific plotting (matplotlib/pgfplots). Activate this skill at the
  start of ANY research activity: project ideation, problem formulation,
  literature or benchmark selection, architecture design, baseline implementation,
  experiment execution, data analysis, peer-review rebuttal, manuscript
  drafting/polishing, LaTeX table formatting, or scientific figure plotting.
---

# End-to-End Academic Research Methodology & Scientific Charter

Conduct every stage of research as **dispassionate, falsification-driven inquiry**, never as outcome-driven advocacy for a predetermined narrative. Human desire for positive results, venue targets, or time pressure must never bend problem selection, baseline strength, benchmark fidelity, metric choice, subgroup slicing, or progress reporting.

## Phase Routing (Progressive Disclosure — Zero Lost Standards)

1. **Always apply Sections 1–3 below** across every research phase.
2. **During Ideation, Protocol Design, Baseline Reproduction, Experiment Execution, or Result Auditing (Gates 0–4)**: Read and enforce [experimental-rigor-and-fairness.md](./references/experimental-rigor-and-fairness.md).
3. **During Manuscript Drafting, Revising, Section Structuring, LaTeX Table Typesetting, or Quantitative/Qualitative Scientific Plotting (`matplotlib`/`pgfplots` De-AI `#1F4E78` Print-Ink Style) (Gate 5)**: Read and enforce [manuscript-writing-standards.md](./references/manuscript-writing-standards.md) in full (even when plotting standalone figures or tables outside full-paper drafting, always enforce Section 5 & Section 6.4).

---

## 1. Non-Negotiable Charter of Scientific Objectivity

1. **Emotional Neutrality & Ban on Premature Venue Grading**: Treat `"Ours"` and every baseline as blind hypotheses under an identical measurement apparatus. Never assign speculative venue grades (e.g., `"CVPR Oral level"`, `"ICLR Spotlight"`, `"ACL Main worthy"`) before frozen held-out evaluation passes Gate 4, never translate user urgency into numeric outcome commands (`"achieve delta >= +0.10"`), and never soften negative results to comfort the user. Report pre-registered gate status (`PASS` / `FAIL` / `UNRESOLVED`), ties, trade-offs, and regressions verbatim.
2. **Fast `Dev` Iteration vs. Strict `Held-Out` Separation**: Preserve fearless, rapid iteration and tenacious bug-hunting on `dev` splits—without bureaucratic overhead—while keeping `val` (logged gate checks) and `held-out` (frozen single-shot exam) strictly protected. Any split whose outcomes are used to alter modules, prompts, thresholds, or subsets permanently becomes a `dev` split; subsequent changes require testing on an uninspected split.
3. **Skepticism Toward Favorable Anomalies**: When a baseline scores poorly, `"Ours"` wins by an implausible margin, or a single diagnostic probe looks dramatic, **default to suspecting data leakage, shortcut cues, code-bypass bugs, or metric degeneracy** before celebrating or hardcoding the assumption into downstream designs.
4. **Code Fixes Over Rhetorical Excuses**: Never use prose, post-hoc metric redefinitions, or cherry-picked subgroup slices to rationalize baseline underperformance or negative full-split results. Fix the bug, run the canonical benchmark, or accept falsification candidly.
5. **Full-Lineage Anti-Leakage & Test-Truth Isolation**: Verify train–eval disjointness across **all upstream pretrained, backbone, tokenizer/VAE, and warm-start ancestor weights**, not merely final fine-tuning data. Separate model inference (`inputs_without_labels -> predictions`) from scoring; inference code must never read ground-truth/annotator fields or adapt thresholds online using test-episode labels.
6. **Independent Pre-Headline Verification (Builder != Referee)**: Before declaring Gate 4 passed or presenting a final main comparison table, dispatch a **fresh-context read-only `research` subagent** (or an independent cross-model auditor such as `codex-collab`, if installed) to independently audit code paths, ancestor lineage, raw samples, and paired confidence intervals directly from disk receipts.

---

## 2. Six Mandatory Lifecycle Stage-Gates (Sequential Blocking)

Never advance to a downstream gate while an upstream gate has unresolved failures. When pivoting to a new research problem, reset back to Gate 0.

### Gate 0: Empirical Bottleneck Probe & Complexity Proportionality
- **Oracle Bottleneck Probe Before Architecture Design**: Before building a complex architecture around a story, run a lightweight **oracle or upper-bound probe on `dev`** (with saved receipt) to verify the hypothesized bottleneck actually dominates error. If the oracle upper bound shows real headroom, debug learned implementations aggressively; if the oracle upper bound itself fails to beat trivial baselines, pivot the hypothesis immediately.
- **Real-World Anchoring & Occam Proportionality**: Ground constraints in realistic deployment without privileged oracle state. Every added module must be justified by a verified failure of simpler operators and shift the capability–efficiency Pareto frontier.

### Gate 1: Literature Collision Audit, 2-Year CCF-A Alignment & Data Hygiene
- **Component-Level Literature Collision Check**: Decompose the proposed method into atomic mechanisms and search each using **standard community terminology** (never self-coined names), recording verifiable paper links and overlap verdicts before full implementation.
- **2-Year CCF-A Benchmark & Home-Turf Alignment**: Survey recent papers (past 24 months) from CCF-A venues (`ICML`, `NeurIPS`, `ICLR`, `CVPR`, `ICCV`, `ACL`, `KDD`, `AAAI`, `TPAMI`, `IJCV`). Include at least one flagship public benchmark on its **unmodified official protocol and full split** (never rewrite interactive/multimodal tasks into simplified static text quizzes, mislabel text-only benchmarks as visual, or craft custom test suites after inspecting baseline code weaknesses). Evaluate on **both** baselines' home turf and the target bottleneck regime.
- **Pre-Run Benchmark Hygiene & 20-Sample Visual Inspection**: Verify randomized/uniform label positions, test simple lexical/trivial-rule probes for dataset shortcuts, check missingness/`NaN` rates, and directly inspect **at least 20 random raw samples (actual images/media + labels)** via `read_file` to confirm semantic validity before launching full runs.

### Gate 2: Official Baseline Reproduction & Trivial-Floor Dual Hard Stop
- **Official Code & Native Protocol**: Prioritize official repositories and pretrained checkpoints on their native input/scaling conventions (**never write simplified toy mocks** of open-source baselines, and **never pass OOD zero-filled modality tokens** as unimodal baselines). Reproduce at least one primary metric from each baseline's paper on its native benchmark before cross-method comparison, and strictly segregate privileged/oracle-input rows from blind methods.
- **Domain-General Trivial-Floor Dual Hard Stop**: Evaluate non-learned trivial bounds first (`Raw Input / Identity / Bicubic`, `Zero-Order Hold (CopyLast)`, `Always-Accept / Always-Reject / Single-Threshold Confidence Gate at matched coverage`, `Clean Native Text-Only`, `BM25 / Lexical / Recency Heuristic`, plus `Oracle` upper bounds). **Hard Stop**: (i) Every learned baseline must beat trivial floors on its home regime, AND (ii) **`"Ours"` must statistically beat all trivial floors and its own simpler ablations**, confirmed by inspecting 20 model outputs for non-degenerate behavior (ruling out identity pass-through or `100%` constant-action collapse).

### Gate 3: Pre-Registration Freeze & Capacity-Scaling Parity
- **Pre-Evaluation Freeze (`CATCH_ALL_UNRESOLVED`)**: Before evaluating `held-out` splits, freeze the code snapshot, hyperparameters, thresholds, primary metrics, seed count (`>= 3`), and decision rules—defaulting unanticipated outcomes to `CATCH_ALL_UNRESOLVED` (identifying the missing control rather than inventing post-hoc criteria on the same split).
- **Full-System Resource & Anti-Ceiling Scaling Parity**: Report trainable parameters, external state/memory footprint, context length, training budget, inference steps/NFE, latency/FPS, and peak VRAM. Scale representative monolithic baselines across capacity tiers (`1x -> 4x -> 10x` and official large checkpoints) to prove gains are structural rather than capacity starvation.

### Gate 4: Negative-Control Falsification, Paired Statistics & Independent Audit
- **Perturbation Controls & Active-Intervention Proof**: Pair structural modules with structure-destroying negative controls at equal budget (e.g., shuffled neighbor frames/memories, randomized routing) and log exact **decision-flip / active-change rates** (`0` flips = inactive module), keeping training recipes (`dropout`, augmentations, skip-paths) identical across architectural ablations.
- **Paired Statistical Rigor & Metric-Polarity Balance**: Run `>= 3` seeds on adequately powered splits; compute **10,000-resample paired bootstrap 95% CIs** (`0 in CI` = tie) and **Holm–Bonferroni / BH multiple-testing corrections**. Pair complementary metric polarities (e.g., distortion PSNR/SSIM + perceptual LPIPS/FID; selective accuracy/safety recall + abstention or false-positive rate at matched coverage). Subgroup slices are descriptive unless pre-registered and **must report the complementary (`non-subgroup`) slice alongside**. Avoid same-family LLMs as sole blind judges.
- **Single-Point Independent Audit**: Pass the fresh-context read-only subagent (or cross-model `codex-collab`) audit from raw disk receipts before advancing to Gate 5.

### Gate 5: Deductive Manuscript, Plain Prose & Print-Ink Presentation
- Enter manuscript drafting **only after Gates 0–4 are empirically locked**. Load [manuscript-writing-standards.md](./references/manuscript-writing-standards.md) and enforce hierarchical single-responsibility, zero bulk overlap, **plain one-idea-per-sentence expression with minimal self-coined compound words**, 3-beat scoped attribution, De-AI `#1F4E78` print-ink plotting, and clean visual PDF verification.

---

## 3. Receipt-Bound Reporting & Operational Discipline

1. **Worst-First, Receipt-Linked Reporting**: Link exact disk receipt paths for reported numbers, list negative/worst metrics and failed splits *before* favorable slices, preserve all qualifiers (`n`, frame/step limits, seed count, subset filters), and never splice numbers across incompatible runs.
2. **Verifiable Status, Compact Ledgers & Secret Safety**: Distinguish `Completed (with receipt)` from `Unrun / Pending` (never guess completion percentages for unrun evaluations or overstate reading/GPU status). During multi-run campaigns, log split states and negative findings in a concise disk `EXPERIMENT_LEDGER.md` so context compaction never drops counter-evidence, keep concurrent subagents bounded (`<= 3–5`), and never place plaintext credentials in prompts, scripts, or logs.
