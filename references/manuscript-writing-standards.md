# Universal Academic Paper-Writing Methodology & Standards

> **Pre-Writing Readiness Prerequisite**: Enforce this manual when drafting, revising, formatting tables, or plotting figures **after** Gates 0–4 in `../SKILL.md` pass (or directly enforce Sections 5 and 6.4 whenever generating standalone scientific plots or tables). All claims must remain strictly faithful to objective, verified experimental outcomes.

Architect every manuscript as a **tightly coupled, non-overlapping deductive chain**, never a collection of loosely connected sections or an engineering lab report. Apply every structural, rhetorical, experimental, and visual rule below strictly without domain-specific shortcuts.

---

## 1. Hierarchical Single-Responsibility & Cross-Section Deductive Architecture

### 1.1 Universal Single-Responsibility & Zero Bulk Overlap (`\section` / `\subsection` / `\subsubsection`)
Every structural unit at **every granularity** (`\section`, `\subsection`, `\subsubsection`, and `Appendix`) must own **one unique, mutually exclusive responsibility**:

1. **Parent–Child Isolation (`\section` $\leftrightarrow$ `\subsection` $\leftrightarrow$ `\subsubsection`)**:
   - A parent unit's lead-in paragraph defines **only the high-level decomposition roadmap and interface contract** among its child units. It must never pre-summarize the detailed derivations, mechanisms, protocols, or empirical numbers that belong inside its child `\subsection`s or `\subsubsection`s.
2. **Sibling Orthogonality Across All Levels**:
   - **Across `\section`s**: Eliminate bulk overlap across `Abstract`, `Introduction`, `Related Work`, `Problem Formulation`, `Methodology`, `Experiments`, `Conclusion`, and `Appendix`. Specifically: `Introduction` critiques high-level paradigms to derive the core tension whereas `Related Work` situates broader technical lineages without re-telling `Introduction`'s motivation; `Methodology` defines symbolic mechanisms once, `Experimental Setup` binds benchmark protocols and constants once, and `Appendix` houses exhaustive implementation specs without duplicating main-text paragraphs; `Conclusion` synthesizes insights and open frontiers without repeating `Abstract` or `Introduction` sentences verbatim.
   - **Across sibling `\subsection`s and `\subsubsection`s**: Partition sibling units along orthogonal dimensions (distinct pipeline stages, distinct evaluation hypotheses, or distinct scaling/boundary axes). Once a notation, experimental setup, module mechanism, or baseline failure cause is established in one unit, later units must **reference it via a concise 3–5 word anchor phrase rather than re-explaining it**.
3. **Logical Hand-Off (Required) vs. Bulk Overlap (Forbidden)**:
   - *Valid Logical Bridge*: A brief, single-clause interface link (`Following the decomposition in Eq.~(X)...`, `To satisfy the non-degeneracy condition above...`) that connects the output of one unit to the premise of the next.
   - *Forbidden Bulk Overlap*: Repeating motivational preambles, re-defining notation or evaluation protocols, re-diagnosing the same baseline flaw from scratch across multiple subsections, or duplicating multi-sentence takeaways across parent and child blocks.

### 1.2 Layer Partitioning (`Introduction` $\to$ `Problem Formulation` $\to$ `Methodology`)

Each of the three core conceptual sections operates at a **distinct abstraction layer** with **explicit bidirectional logical anchors**:

| Functional Section | Abstraction Layer | Core Responsibility | Strictly Forbidden (Zero Overlap) |
| :--- | :--- | :--- | :--- |
| **`Introduction`** | Phenomenon, Paradigm & Tension Layer | Task significance & competing desiderata $\to$ paradigm-level critique $\to$ **one unified root gap/tension** (derived step-by-step) $\to$ 1-to-1 solution overview & Contributions. | Heavy mathematical notation, detailed operator equations, or low-level implementation mechanics. |
| **`Problem Formulation`** | Formal Operator & Constraint Layer | Self-contained domains & objective $\to$ intermediate state/representation $\to$ factored operator equations $\to$ **formal well-posedness / non-degeneracy anchors for `Methodology`**. | Repeating `Introduction`'s literature narrative **or** leaking `Methodology`'s concrete architectures, prompts, algorithms, or numeric constants. |
| **`Methodology`** | Mechanistic Instantiation Layer | End-to-end I/O mapping $\to$ per-component deductive instantiation answering `Problem Formulation`'s anchors $\to$ formal `Definition` / `Invariants` / `Algorithm` blocks $\to$ symbolic parameters. | Chronological code-walkthrough ("lab report" prose) or hardcoded engineering magic numbers. |

### 1.3 `Introduction`: Deductive Tension & 1-to-1 Decomposition
1. **Establish Competing Desiderata**: Open with the problem's real-world or scientific stakes and articulate the multiple competing properties a faithful solution must satisfy simultaneously (or why existing resources/pipelines face a structural bottleneck).
2. **Synthesize Prior Paradigms into One Root Flaw**: Group existing approaches into 2–3 structural paradigms, expose each paradigm's inherent trade-off, and trace those failures to **a single underlying structural tension or conceptual gap** rather than an unorganized list of complaints.
3. **Maintain Deductive Completeness**: Every concluded design requirement must be **explicitly derived** immediately beforehand by showing what breaks when any part of that requirement is violated; never introduce multi-part design criteria without derivation.
4. **Align Framework & Contributions 1-to-1**: Introduce each core component of our method as the direct answer to one facet of the root gap, summarize headline empirical findings at a high level, and state 3–4 tightly scoped Contributions that match the exact claims validated in `Experiments`.

### 1.4 `Problem Formulation`: Internal Closure + Non-Overlap + Forward Anchors
`Problem Formulation` must simultaneously satisfy **three strict criteria**:
1. **Internal Mathematical Closure (Self-Consistency)**:
   - Define every input/output space, index set, intermediate representation, and optimization or probabilistic objective so all equations are dimensionally consistent and logically self-contained.
   - Specify boundary conditions and domain constraints explicitly so zero undefined symbols or informal hand-waving remain.
2. **Bidirectional Information Isolation**:
   - **Zero backward overlap**: Do not repeat motivational storytelling or re-review prior literature already covered in `Introduction`.
   - **Zero forward leakage**: Express the formulation strictly through **implementation-agnostic operators, mappings, or formal constraints**; defer concrete module architectures, graph/data schemas, procedural steps, and numeric settings to `Methodology` and `Experimental Setup`.
3. **Mandatory Forward Anchoring (Self-Consistency Alone Is Insufficient)**:
   - `Problem Formulation` must culminate in **explicit mathematical anchors for `Methodology`**: either factorize the global objective into coupled sub-problems corresponding 1-to-1 to the stages of `Methodology`, or derive the formal **well-posedness / non-degeneracy conditions** that any valid instantiation must satisfy, explicitly binding each condition to the `Methodology` subsection that resolves it.

### 1.5 `Methodology`: Requirement-Driven Deduction (No "Lab Report" Prose)
Never write `Methodology` as a chronological implementation log describing code execution step by step. Follow this exact architecture:
1. **Section Lead-In (Unbolded Overview Paragraphs)**:
   - State the system's end-to-end inputs, outputs, and high-level execution stages.
   - Explicitly map each component subsection back to the formal decomposition and anchor conditions established at the end of `Problem Formulation`, deferring low-level engineering specifications to the `Appendix`.
2. **Four-Beat Deductive Arc Within Every Component Subsection**:
   - **Beat 1 (Unbolded Opening — Formal Role & Naive Failure)**: State the component's exact operator signature in the notation of `Problem Formulation` and explain **why a naive or unconstrained design violates the corresponding formal anchor condition**.
   - **Beat 2 (Formal Abstractions & Mechanism Derivation)**: Elevate system logic into formal `Definition` environments, explicit structural **Invariants**, and concise `Algorithm` pseudocode. Present every pivotal mechanism in the order **`[Design Requirement] -> [Algebraic / Structural Construction] -> [Guaranteed Property]`**.
   - **Beat 3 (Symbolic Parameterization)**: Represent all operational constants (thresholds, weights, capacities, horizons, retry budgets) as **mathematical symbols** throughout `Methodology` so the exposition teaches pure mechanism; instantiate concrete numeric values once in `Experimental Setup` and an `Appendix` table.
   - **Beat 4 (Unbolded Closing — Guarantee & Hand-Off)**: Close every subsection with a **normal unbolded paragraph** stating the exact invariant or output property guaranteed by this stage and how it interfaces with the next stage.

---

## 2. Paragraphing Rhythm, Plain Expression & Punctuation

### 2.1 Paragraphing & Narrative Pacing
Paragraph structure governs the reading cadence and intellectual weight of the entire manuscript:
1. **One Paragraph = One Complete Logical Unit**: Every paragraph must form a self-contained logical unit comprising a clear premise or claim, complete internal reasoning or empirical substantiation, and local closure or hand-off.
2. **Principled Break Triggers (Closure or Pivot Only)**: Start a new paragraph **strictly** at either (a) **logical completion** (an argument, derivation, or analytical point has reached full closure) or (b) **logical pivot** (a deliberate shift in perspective, regime, or contrast). Never slice continuous reasoning into arbitrary fragments.
3. **Adaptive Consolidation vs. Splitting (Zero Stub Paragraphs)**:
   - **Ban ultra-short stub paragraphs**: Never leave 1–2 sentence micro-paragraphs (such as standalone transition sentences, bare float pointers, or half-developed remarks) standing alone. When a logical point is simple, **consolidate its entire complete chain into one cohesive paragraph**.
   - **Split overloaded multi-stage blocks**: Conversely, when a complex derivation or multi-faceted analysis spans multiple distinct sub-arguments and becomes excessively long, **split it cleanly along internal completion or pivot boundaries** so each resulting paragraph remains a focused, complete logical unit.
4. **Modulated Cadence & Visual Weight**: Reject flat, monotonous stacks of uniform short paragraphs. Modulate paragraph density deliberately to match intellectual weight: pair brisk, self-contained framing or closing paragraphs with substantial, deeply argued core paragraphs carrying primary derivations, pivotal mechanisms, or multi-metric causal attributions.

### 2.2 Plain Sentence Expression, Vocabulary Restraint & Punctuation
1. **Plain, Direct Syntax ("One Sentence, One Idea")**:
   - Every sentence must express **exactly one core idea** in plain, direct prose (`subject -> active verb -> object`). Never pack multiple distinct claims, stacked participial tails (`..., thereby enabling ..., while simultaneously mitigating ...`), or nested subordinate clauses into a single overloaded sentence; split multi-idea chains into clean sequential sentences within the same cohesive paragraph.
   - Prefer plain, concrete English verbs and nouns over ornate syntactic inflation. Scientific depth comes from clear logic and equations, never from convoluted sentence structure.
2. **Drastic Reduction of Self-Coined Compound Words**:
   - Strictly minimize self-invented compound nouns, multi-hyphenated modifier chains (e.g., `cross-scale uncertainty-calibrated structure-preserving fusion`), and stacked noun clusters. Express mechanisms using plain prepositional or verbal phrases and standard community terms (e.g., *"a linear projection that aligns patch features with text embeddings"* rather than *"a cross-granularity semantic-alignment projector"*), reserving coined names strictly for the top-level method identifier (and at most 1–2 essential modules when no standard term exists).
3. **Precise Technical Grounding (Zero Slang, Zero Defensive Buzzwords)**:
   - Avoid informal colloquialisms, visual slang, defensive self-serving buzzwords, and mundane hardware-resource excuses. Frame challenges around genuine algorithmic or theoretical tensions, and anchor all claims and evaluation concepts in peer-accepted community frameworks with proper citations.
4. **Zero Em-Dashes**: Never use em-dashes (`---` in LaTeX or `—` in Unicode) for parenthetical remarks, appositives, or clause breaks anywhere in prose. Rewrite using commas, semicolons, colons, or crisp separate sentences.
5. **Minimal Parentheses**: Avoid parentheses `(...)` in running prose except where strictly required for mathematical notation, citations, subfigure identifiers `(a)`, or defining an essential acronym once. Never attach parenthetical configuration specs to method names in figure legends or axis labels.
6. **Strict `\paragraph{}` Restraint**:
   - Reserve `\paragraph{}` **exclusively** for truly pivotal design mechanisms inside a subsection; write transitions, elaborations, and secondary analyses as standard unbolded paragraphs. Never turn a section into a wall of bold `\paragraph{}` headers.
   - **Never end any `\section`, `\subsection`, or `\subsubsection` with a `\paragraph{}` block.**

---

## 3. Experimental System Architecture & Persuasive Execution

### 3.1 Top-Down Experimental System Design (Before Writing Prose)
Design the entire `Experiments` section upfront as a **simple, self-contained logical system** before drafting individual paragraphs:

1. **Two-Pillar Proof Architecture**: For any method or framework paper, organize `Experiments` cleanly around two complementary pillars:
   - **Main Comparison Experiments (External Effectiveness)**: Compare against representative baselines across primary benchmarks and generalization settings to establish clear end-to-end superiority.
   - **Deep Analysis (Internal Mechanisms & Properties)**: Probe *why* our method works and how its intrinsic properties behave, covering component ablations, characteristic behavior curves, scaling/efficiency trade-offs, hyperparameter sensitivity, and honest operational boundaries.
2. **Cross-Experiment Orthogonality & Near-Zero Overlap**: Partition individual experiments so **each experiment isolates and tests exactly one distinct independent variable or research question**, achieving near-zero information overlap across three levels:
   - *Question orthogonality*: Never run or narrate two experiments that merely re-prove the same claim.
   - *Visual/data non-redundancy*: Each Table or Figure reports a distinct evaluation slice rather than duplicating numbers already shown in an earlier main-text float.
   - *Attribution non-repetition*: Once a baseline paradigm's failure mechanism or a module's core behavior is explained in an earlier experiment, subsequent experiments analyze **only the marginal causal effect of their newly varied factor**, referencing prior conclusions in at most a few words rather than re-explaining them.
3. **Paradigm-Aligned Baseline Selection**: Choose comparison baselines systematically to represent the exact competing paradigms critiqued in `Introduction`, so winning the main comparison empirically closes the central theoretical tension posed at the start of the paper.
4. **Strict One-Experiment–One-Float Visual Anchor Rule**: Every distinct experiment in the main text **must have its own dedicated Table or Figure (or explicit composite sub-panel) in the main text** as its visual anchor, cited sequentially. Never write standalone main-text experiments full of floating numbers without a main-text visual anchor; auxiliary checks without a main-text float belong in the `Appendix`.
5. **Section Roadmap & Lean `Experimental Setup`**:
   - Open `Experiments` with a concise roadmap stating the role of each experimental block without pre-telling child results.
   - Keep `Experimental Setup` compact, factual, and non-boastful: state only (i) benchmarks and **full-lineage anti-leakage / clean-split protocols**, (ii) paradigm-grouped official baselines (segregating privileged/oracle-input reference rows from blind competitors), (iii) complementary community-standard metrics (pairing fidelity/safety with perceptual quality or intervention utility), and (iv) the **single concrete numeric instantiation of `Methodology`'s symbolic parameters**.
6. **Full-Paper Protocol Unification & Receipt Traceability**: Maintain a **unified model roster, random-seed count (`>= 3`), and evaluation protocol** across main comparisons, generalization tables, and multi-panel deep-dive plots; ensure every reported number traces directly to an audited receipt without cross-run splicing, report the **complementary (`non-subgroup`) slice** alongside any subgroup breakdown, and synchronize all component/ablation names **100%** across prose, tables, and figures.

### 3.2 Persuasive Execution Within Each Experiment
1. **Three-Beat Persuasive Arc (`Intent -> Scoped Superiority -> Innovation Return`)**:
   - **Beat 1 (Explicit Evaluation Intent)**: Open every experiment with a direct `We evaluate...` / `We first/next/further evaluate...` / `We isolate...` topic sentence stating the exact question under test and anchoring to its main-text Table or Figure.
   - **Beat 2 (Maximize Scoped Superiority via Effect Synthesis)**: Within the strictly verified scope of the protocol (never overclaiming beyond tested settings), **highlight our method's superiority forcefully and unmistakably**. Never read out table cells mechanically from left to right; synthesize **relative margins, error-reduction multiples, cost/scale inflection thresholds, and differential gains across easy versus hard subsets** (e.g., showing in ablations that removing a module degrades the exact hard regime targeted by its design far more than simple regimes, proving mechanistic necessity rather than mere capacity). Report metric trade-offs candidly when they occur to isolate the exact tension our full design resolves.
   - **Beat 3 (Return to Innovations & Contributions)**: Never stop at raw numbers. Explain *why* the empirical pattern arises using peer-accepted principles and **explicitly tie every finding back to our core innovations, stated Contributions, and `Problem Formulation` anchors**.
2. **Qualitative Figures as Mechanistic Scalpels**: Use main-text qualitative figures or case analyses not as decoration, but to expose the structural failure mode of prior paradigms and visually demonstrate how our specific innovation eliminates it.
3. **Keep Verified Sanity Diagnostics Subordinate (Never Rationalize Unverified Bugs)**: Never use prose to excuse a baseline that failed Gate 2 trivial floors (`CopyLast` / `Random`) on its intended regime; fix the reproduction in code before writing. Once all baselines are verified on their home turf, dedicate **90%+ of main-text experimental prose** to analyzing our method's scoped superiority and intrinsic properties; treat baseline convergence curves, non-learned reference floors/ceilings, capacity-scaling diagnostics, and succinct 1–2 sentence explanations of genuine paradigm trade-offs (e.g., perception–distortion or precision–recall trade-offs) as concise **credibility backstops**, keeping detailed diagnostic curves and tables in the `Appendix`.
4. **End-of-Experiment Consolidation of Significance & Full Results**: Never clutter main-text sentences with inline statistical-significance strings or mid-paragraph `Appendix` float jumps. Mention exhaustive breakdowns and statistical significance tests **only once in a single closing sentence at the end of each experiment** when needed (e.g., *"Complete experimental results and statistical significance tests are provided in Appendix~X."*).
5. **Stand-Alone Skim Rule**: Reading only the ordered sequence of main-text Figures, Tables, and purely objective Captions (covering the body prose) must still convey the complete experimental proof from external effectiveness to deep analysis.

---

## 4. `Abstract`, `Related Work` & `Conclusion` Structure

1. **`Abstract`**: Present the task, the root structural flaw of prior paradigms, our principled decomposition, and high-level empirical capabilities and scope boundaries without packing fine-grained per-benchmark numbers or narrow exceptions.
2. **`Related Work`**: Organize prior work along the core conceptual axes bridged by our framework using standard unbolded paragraphs with sharp thematic topic sentences (zero trailing `\paragraph{}`). Contrast prior lines mechanistically (showing why each addresses only one side or relies on stronger assumptions) rather than listing works chronologically.
3. **`Conclusion`**: Write two concise unbolded paragraphs free of micro-number repetition and boilerplate clichés:
   - *Paragraph 1*: Synthesize how the proposed formulation and coupled mechanisms resolve the central tension and what the unified evaluations establish.
   - *Paragraph 2*: Delineate concrete theoretical, algorithmic, or domain frontiers directly motivated by the method's honest boundary conditions.

---

## 5. Tables, Scientific Figures (De-AI Print-Ink Style) & Captions

1. **Tables**:
   - **Single-Column Priority**: Strip redundant metadata columns or tangential metrics where we neither claim nor test an advantage so main-text tables fit cleanly inside `\columnwidth` whenever possible.
   - **Alignment, Reference Rows & Highlighting**: Center-align (`c`) all numerical value columns; place non-learned trivial baselines (`CopyLast`, `Random`, `Mean`) as unranked reference rows excluded from 1st/2nd highlighting and explicitly tag privileged/oracle baselines; among comparable learned models, mark **best in `\textbf{bold}`** and **second-best in `\underline{underline}`**; in ablation tables, if an ablated variant ties the Full Model, **bold only the Full Model**.
2. **Figures (Print-Ink Aesthetics, Zero "AI Slop")**:
   - **Compact Layout & Axis Polarity**: Prefer compact **single-column composites** for multi-panel quantitative plots; transpose qualitative comparison grids when appropriate (models as rows, rotated `45°–50°` clean sans-serif labels without parameter clutter) to compress vertical height and maximize horizontal image area; audit axis scales against outlier distortion and orient side-by-side panels consistently so **"higher on Y = better performance"**.
   - **Single-Protagonist Print-Ink Palette**: Only our method receives a chromatic accent: **deep Oxford print ink `#1F4E78`** with **hollow white-filled markers** (`markerfacecolor="white"`, `markeredgecolor="#1F4E78"`). Render all baselines in **pure neutral charcoal-to-graphite grays (`#2B2B2B`–`#A3A3A3`)** differentiated by line styles and markers, and render bar charts with `#1F4E78` for Ours versus **warm matte paper-stone gray `#E6E4E0`** (`#595959` thin edge) for baselines with exact numerical labels centered above every bar. Ban bright cyan `#0072B2`, cool Tailwind slate grays, colored background zones, and glowing white marker halos. Use `#1F1F1F` spines, **inward ticks** (`direction="in"`), subtle dashed `#E5E5E5` gridlines, and **frameless (`frameon=False`) two-tier split legends** (Ours centered on top row, shared baselines below).
3. **Captions & Footnotes**:
   - **Ultra-Concise, Purely Objective Captions**: State only what is plotted or tabulated (task, benchmark, protocol, metric, seed count). **Delete all analytical, interpretive, or boastful sentences** from captions.
   - **Zero Verbose Table Footnotes**: Do not attach multi-line explanatory footnotes beneath tables.

---

## 6. Mandatory Post-Edit Verification Checklist

1. **Full-Hierarchy Single-Responsibility & Information-Overlap Audit**:
   - Inspect **every `\section`, `\subsection`, and `\subsubsection`** (plus `Abstract` and `Appendix`): verify each unit owns a distinct single responsibility, parent lead-ins do not pre-tell child details, and sibling units do not re-explain shared setups, baseline flaws, or mechanisms already established earlier; replace any bulk duplication with a concise anchor bridge.
2. **Paragraph Unit, Plain Sentence & Vocabulary Check**:
   - Scan every section for paragraph granularity: confirm zero 1–2 sentence stub/orphan paragraphs exist, simple reasoning chains are consolidated into single complete paragraphs, overloaded multi-stage blocks are split cleanly at logical completions or pivots, and paragraph weights exhibit modulated pacing rather than flat stacks of uniform micro-paragraphs.
   - Audit sentence simplicity and jargon restraint: verify every sentence expresses **one single idea in plain, direct syntax** (splitting multi-clause or stacked-participial run-ons into sequential sentences) and replace self-coined compound nouns or multi-hyphenated modifier chains with plain English or standard community terminology.
3. **Experimental System & Structural Hygiene Scan**:
   - Grep `.tex` prose for `---` (em-dashes) -> must be `0`.
   - Verify every `\section`, `\subsection`, and `\subsubsection` closes with a normal unbolded paragraph -> zero trailing `\paragraph{}`.
   - Audit `Introduction` $\leftrightarrow$ `Problem Formulation` $\leftrightarrow$ `Methodology` -> explicit forward anchors into every `Methodology` component, zero implementation leakage into `Problem Formulation`, and symbolic parameters throughout `Methodology`.
   - Audit `Experiments` -> clear two-pillar logic (`Main Comparison` + `Deep Analysis`), **near-zero overlap across individual experiments in tested variables, float data, and causal explanations**, **every main-text experiment anchored to its own main-text Table or Figure** (zero floating number dumps), forceful scoped superiority synthesis tied back to Contributions, defensive sanity details subordinated to `Appendix`, and significance/full-data pointers consolidated solely in end-of-experiment sentences.
   - Audit Receipt & Statistical Integrity -> verify every table/figure value matches frozen audited receipts, privileged-input methods are separated from blind competitors, subgroup analyses include complementary slices, and paired bootstrap CIs / multiple-comparison corrections back all significance claims.
   - Audit all Captions -> purely descriptive, zero comparative or self-congratulatory clauses.
4. **Compilation & Visual Page Inspection**:
   - Compile PDF cleanly and verify `main.log` / `main.blg` report `0` undefined citations/references and `0` `Overfull \hbox` / `\vbox` warnings.
   - Render modified PDF pages via `pdftoppm -png -r 200` and visually inspect every updated figure, table, and paragraph ending to eliminate text collisions, clipped curves, and single-word widow lines.
