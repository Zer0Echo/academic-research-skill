# Operational Playbook: Bottleneck Probing, Hygiene Audits, Baseline Steelmanning & Statistical Verification (Gates 0–4)

Use this reference when formulating research problems, designing protocols, reproducing baselines, executing experiments, or auditing results. Keep early `dev` exploration fast and lightweight; enforce strict freeze and independent verification before locking `val`/`held-out` claims.

---

## 1. Gate 0: Oracle Bottleneck Probe & Literature Collision Matrix

### 1.1 Fast `Dev` Bottleneck Probe (Separating Idea Viability from Implementation Bugs)
1. Express the core hypothesis as a minimal **oracle or upper-bound probe** on `dev` data before building heavy trainable modules (e.g., testing whether ground-truth retrieved passages lift exact-match accuracy over closed-book generation, or whether ground-truth bounding-box crops improve fine-grained recognition over full-frame inputs).
2. **Interpretation Rule**:
   - *Oracle probe succeeds, learned model fails*: **Do not abandon the idea prematurely**—hunt implementation bugs aggressively (normalization, gradient norms, conditioning bypass, learning rate).
   - *Oracle probe itself shows near-zero or negative gain*: **Pivot immediately**—no learned network can extract signal where the idealized upper bound fails.
3. **Diagnostic Sanity Control**: Before elevating an empirical diagnostic (e.g., gradient cosine, attention entropy, effective rank) into an architectural pillar, verify via single-factor control that it is not a code-bypass artifact (e.g., an extreme threshold simultaneously disabling two modules) or trivial high-dimensional orthogonality (`~90°` indicates independence, not opposition). If mechanistic predictions fail empirical tests **twice** in the same direction, pause speculation and re-measure raw error distributions.

### 1.2 Component-Level Literature Collision Matrix
Decompose the proposed method into atomic sub-mechanisms and query academic search tools using **generic, peer-established terminology** (never custom project acronyms):

| Atomic Mechanism / Sub-Problem | Standard Search Terms | Closest Prior Papers (Verifiable URL, Venue, Year) | Overlap (`Identical` / `Partial` / `Distinct`) | Action (`Adopt as Baseline` / `Isolate Delta` / `Drop`) |
| :--- | :--- | :--- | :--- | :--- |
| *e.g., Entropy-guided token pruning* | `"adaptive token merging ViT"`, `"attention-based token pruning"` | `[Paper Title](https://...) (ICLR 2025)` | `Partial` | Include `[Author 2025]` in baseline roster and isolate novel mechanism |

---

## 2. Gate 1: 2-Year CCF-A Protocol Matrix & Pre-Run Data Hygiene

### 2.1 CCF-A Benchmark & Fairness Survey
Survey **5–10 papers from the past 24 months in CCF-A venues** in the exact subfield and document:

| Dimension | Mandatory Audit Questions | Anti-Distortion Requirement |
| :--- | :--- | :--- |
| **Flagship Arenas** | Which 1–2 high-complexity public benchmarks anchor recent SOTA tables? | Run **unmodified official tasks and full splits**. Never convert interactive/CLI/embodied environments into static multiple-choice proxies, never mislabel unimodal text suites as visual/multimodal benchmarks, never report arbitrary subsets without full-split official metrics, and never design test suites *after* inspecting baseline code edge cases. |
| **Baseline Roster** | Which methods represent the 2–4 dominant paradigms? | Include **official open-source repositories and official pretrained checkpoints** alongside controlled equal-backbone re-trainings. Never omit canonical domain SOTA/defenses. |
| **Home-Turf + Target Regime** | Which metrics test baselines' native regime vs. our target bottleneck? | Report both side-by-side. Parity on opponents' home turf validates baseline health before claiming target-regime superiority. |
| **Privileged Input Segregation** | Does any method consume oracle/privileged signals (`ground-truth bounding boxes`, `gold retrieved passages`, `privileged simulator state`)? | Segregate privileged methods into explicitly labeled reference rows; never rank open-book methods directly against closed-book/blind baselines. |

### 2.2 Lightweight Pre-Run Hygiene Checks (Execute Natively in Python + `read_file`)
Before launching full training or benchmark sweeps, run four fast project-native checks:
1. **Ancestor Checkpoint Lineage Check**: Cross-check evaluation IDs/clips against training sets of **all upstream pretrained, backbone, VAE/DiT, and warm-start checkpoints** (fine-tuning on clean data from a contaminated warm-start checkpoint remains contaminated). Record clean item counts explicitly.
2. **Shortcut & Position-Bias Check**: Randomize candidate option/action indices and confirm uniform ground-truth index distribution; test a trivial lexical, sequence-length, or position-0 heuristic on `dev` to confirm surface artifacts (e.g., negation words or answer-length bias) cannot solve the benchmark.
3. **Input Schema Whitelist & Zero Test-Loop Adaptation**: Strip all ground-truth and annotator metadata keys (`gt_*`, `label`, `target`, `answer`, `gold_*`, `annotator_*`) prior to `model()` calls, and confirm evaluation loops update **zero** thresholds or calibration states from ground-truth test labels across episodes. Check per-modality `NaN`/empty rates and cross-modal timestamp lag.
4. **20-Sample Raw Multimodal Eyeball**: Sample 20 random evaluation items and inspect the **actual images/frames and JSON/text records via `read_file`** to verify semantic match (catching corrupted/mismatched media files before wasting compute).

---

## 3. Gate 2: Official Baseline Reproduction & Domain-General Trivial Floors

### 3.1 Reproduction Clearance & Bug-Hunting Checklist
1. **Zero Hand-Written Mocks**: Always invoke the real baseline library/repo; never substitute self-written heuristic approximations.
2. **Native Modality & Scaling Conventions**: Run super-resolution/restoration models at native scale factors (`4x` native rather than `1x` on bicubic-upsampled inputs); for unimodal ablations of multimodal models, pass clean native text prompts rather than zeroing visual token embeddings into OOD inputs; verify calibration split size `n` satisfies finite-sample quantile feasibility (e.g., `alpha >= 1 / (n + 1)` in conformal calibration) so thresholds do not degenerate to `+inf`.
3. **Paper Metric Sanity Check**: Reproduce at least one headline number from each baseline's original paper on its native benchmark before cross-model evaluation.
4. **Six Technical Checks When Any Baseline Underperforms**:
   - *Temporal/Action Off-By-One*: Verify `obs[t] --(act[t])--> obs[t+1]` alignment and posterior/teacher-forced context warm-up.
   - *Latent Variance & Preconditioning*: Match target mean/std to schedule assumptions (e.g., ImageNet mean/std normalization, Karras EDM `sigma_data = 0.5`, or latent VAE scaling factor `0.18215`).
   - *Conditioning Signal Norm*: Prevent high-dimensional positional embeddings or residual skip-connections from bypassing low-dimensional conditioning vectors (verify with conditioning-swap or zero-conditioning sensitivity probes).
   - *Query & Rollout State Alignment*: Refresh target queries, masks, or pose conditioning at every autoregressive step rather than reusing stale step-0 context states.
   - *Coordinate, Channel & Aspect Conventions*: Match `RGB` vs. `BGR` channel order, camera handedness, degree/radian units, relative origin normalization, and native aspect ratios for pretrained checkpoints.
   - *Monotonicity & Structural Invariants*: Assert mathematical invariants in code (e.g., probability simplex sums to `1`, causal mask upper-triangle `= -inf`, monotonic quantile levels `q_low < q_high`) so silent numerical inversions fail fast.

### 3.2 Domain-General Trivial Floors (Mandatory Dual Clearance)
Both learned baselines (on their home regime) **and `"Ours"`** (on primary metrics, plus against its own simpler ablations) must cleanly beat all domain-relevant trivial bounds, paired with a **20-output inspection** ruling out identity pass-through (`output ≈ input`) or constant-action collapse:

| Domain | Mandatory Non-Learned / Trivial Reference Floors | Required Metric-Polarity Pairing |
| :--- | :--- | :--- |
| **Restoration & Generation** | `Raw Input (Identity)`, `Bicubic / Bilinear`, `Zero-Order Hold (CopyLast)` | Distortion (`PSNR`/`SSIM`) **+** Perceptual / Distributional (`LPIPS`/`FID`); never report smoothness-biased distortion metrics alone |
| **Sequential Prediction & Control** | `Zero-Order Hold (CopyLast)`, `Dataset-Mean`, `Random Policy` | Single-step + multi-step rollout error + downstream task return / success rate |
| **Selective Prediction & Safety** | `Always-Accept`, `Always-Reject`, `Random-Abstain`, `Max-Softmax Single-Threshold` **at matched coverage** | Selective risk / false-negative rate **+** benign task coverage (`AUROC` / `AURC`) |
| **Multimodal / Retrieval / NLP** | `Clean Native Text-Only`, `Vision-Only`, `BM25 / Dense Top-k / Recency Window` | Official benchmark metric **+** full-split + complementary-subgroup breakdown |

---

## 4. Gate 3: Pre-Registration Freeze & Capacity-Scaling Parity

1. **Split Hygiene & Freeze Spec**: Record `dev` (free iteration), `val` (logged gate checks), and `held-out` (frozen single-shot evaluation) splits in a concise project `EXPERIMENT_LEDGER.md`. Before running `held-out`, lock the immutable code commit/snapshot, thresholds, primary metrics, `>= 3` seeds, and a decision table containing `CATCH_ALL_UNRESOLVED` (*"Outcome outside preset cases: report UNRESOLVED and name the missing control; never invent post-hoc metrics, thresholds, or subgroup headlines on the inspected split"*).
2. **Three-Tier Capacity & Compute Scaling**: Report trainable parameters, runtime memory/state size (`MB` / tokens / slots), training budget, solver steps/NFE, FPS/latency, and peak VRAM. When `"Ours"` pairs a compact network with structured memory/priors, scale monolithic baselines across `>= 3` parameter tiers (e.g., `1x -> 4x -> 10x` plus official large checkpoints) and `>= 2x` compute/NFE budgets to rule out parametric starvation.

---

## 5. Gate 4: Negative Controls, Paired Bootstrap Statistics & Independent Audit

1. **Perturbation Negative Controls & Activity Counts**:
   - Test structural modules against **structure-destroying controls** at matched parameters/compute (e.g., shuffling neighbor frames for temporal adapters, shuffling retrieved slots for memory modules, randomizing routing scores at matched intervention rates).
   - Log exact **decision-flip / active-modification counts** (`N_flipped / N_total`) relative to the ablated variant (`0` flips = dead module). Keep training recipes (`dropout`, data mix, loss weights) identical across architectural ablations.
2. **Statistical Power & Subgroup Complementarity**:
   - Use `>= 3` seeds and compute **10,000-resample paired bootstrap 95% CIs** clustered at the independent clip/episode/document level (`0 in CI` = tie), applying **Holm–Bonferroni** or **Benjamini–Hochberg** correction across multiple comparisons.
   - Any non-pre-registered subgroup breakdown is strictly descriptive and **must display the complementary (`non-subgroup`) slice right beside it**.
   - For blind qualitative judging, randomize A/B order, use cross-family evaluators (never same-family self-judging alone), and run cluster-level permutation tests across independent clips/tasks.
3. **Single-Point Gate-4 Independent Audit**:
   Before finalizing headline tables or advancing to Gate 5, invoke a fresh-context `research` subagent (or an independent cross-model auditor such as `codex-collab`, if installed) with a neutral prompt to verify directly from disk: (a) freeze timestamp precedes held-out receipt timestamps, (b) zero label/metadata leaks or baseline mocks in code, (c) clean ancestor lineage and 20 valid raw/output samples, and (d) exact recomputed paired bootstrap CIs, trivial-floor clearances, and complementary slices.
