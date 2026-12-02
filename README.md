# academic-research

End-to-end **scientific objectivity, falsification stage-gates, experimental fairness, plain deductive manuscript architecture, and De-AI print-ink plotting** skill (`SKILL.md`) for AI coding and research agents.

Unlike prompt templates that optimize for rhetorical polish or confirmation bias, `academic-research` treats `"Ours"` and every baseline as blind hypotheses under an identical measurement apparatus—enforcing sequential empirical gates before a single line of paper prose is drafted.

---

## Key Capabilities

### 1. Progressive-Disclosure Structure (Context-Efficient)
The skill keeps its top-level charter compact and loads deep operational playbooks only when entering the corresponding research phase:

```text
academic-research/
├── SKILL.md                                        # Core Scientific Charter & Gates 0-5 routing
└── references/
    ├── experimental-rigor-and-fairness.md          # Gates 0-4: probes, hygiene, steelmanning & stats
    └── manuscript-writing-standards.md             # Gate 5: deductive prose, LaTeX tables & print-ink plots
```

### 2. Six Sequential Falsification Stage-Gates (`Gates 0-5`)
- **Gate 0 — Empirical Bottleneck Probe & Complexity Proportionality**: Run fast `dev` oracle upper-bound probes before building heavy architectures; pivot immediately when idealized upper bounds fail to beat trivial baselines, and hunt implementation bugs aggressively when oracle probes succeed.
- **Gate 1 — Literature Collision, 2-Year CCF-A Alignment & Data Hygiene**: Audit atomic sub-mechanisms using standard community terminology across recent CCF-A venues (`ICML`, `NeurIPS`, `ICLR`, `CVPR`, `ICCV`, `ACL`, `KDD`, `AAAI`, `TPAMI`, `IJCV`), verify train-eval disjointness across **all upstream pretrained/warm-start ancestor checkpoints**, probe dataset shortcuts, and inspect 20 raw multimodal samples before full sweeps.
- **Gate 2 — Official Baseline Reproduction & Trivial-Floor Dual Hard Stop**: Invoke real open-source repositories on native scaling conventions (zero toy mocks), reproduce at least one headline paper metric per baseline, and clear non-learned trivial bounds (`Identity`, `Bicubic`, `CopyLast`, `Always-Accept / Always-Reject at matched coverage`, `BM25`) on both baselines' home turf and `"Ours"`.
- **Gate 3 — Pre-Registration Freeze & Capacity-Scaling Parity**: Lock `held-out` evaluation snapshots, thresholds, `>= 3` seeds, and a `CATCH_ALL_UNRESOLVED` decision rule prior to final testing; scale monolithic baselines across `1x -> 4x -> 10x` parameter tiers to rule out capacity starvation.
- **Gate 4 — Negative Controls, Paired Bootstrap CIs & Independent Audit**: Pair structural modules with structure-destroying negative controls (logging active decision-flip rates), compute **10,000-resample paired bootstrap 95% CIs** with **Holm-Bonferroni / Benjamini-Hochberg** corrections, report complementary (`non-subgroup`) slices beside subgroup breakdowns, and pass a fresh-context `Builder != Referee` disk-receipt audit.
- **Gate 5 — Deductive Manuscript, Plain Prose & Print-Ink Figures**:
  - **Hierarchical Single-Responsibility**: Zero bulk overlap across `\section`, `\subsection`, and `\subsubsection`; bidirectional mathematical anchors across `Introduction -> Problem Formulation -> Methodology` with symbolic parameterization throughout `Methodology`.
  - **Plain Expression**: One core idea per sentence (`subject -> active verb -> object`), drastic reduction of self-coined hyphenated jargon, zero em-dashes, and zero 1-2 sentence stub paragraphs.
  - **De-AI Print-Ink Plotting (`#1F4E78`)**: Single-protagonist deep Oxford print ink (`#1F4E78`) with hollow white-filled markers against neutral charcoal-to-stone grays (`#2B2B2B`-`#E6E4E0`), inward ticks, frameless split legends, single-column LaTeX tables, purely objective captions, and `pdftoppm` visual page verification.

---

## Installation

Clone directly into your agent's skills directory:

### Google Antigravity
```bash
# Global (all workspaces)
git clone https://github.com/Zer0Echo/academic-research-skill.git ~/.gemini/config/skills/academic-research

# Or project-scoped
git clone https://github.com/Zer0Echo/academic-research-skill.git .agents/skills/academic-research
```

### Claude Code
```bash
git clone https://github.com/Zer0Echo/academic-research-skill.git ~/.claude/skills/academic-research
```

### OpenAI Codex CLI / Cursor
```bash
git clone https://github.com/Zer0Echo/academic-research-skill.git ~/.agents/skills/academic-research
```

---

## Related Ecosystem ([AI Research Agent Kit](https://github.com/Zer0Echo/ai-research-agent-kit))

Part of the modular [**AI Research Agent Kit**](https://github.com/Zer0Echo/ai-research-agent-kit) collection:

- [**`ai-research-agent-kit`**](https://github.com/Zer0Echo/ai-research-agent-kit) — Collection hub & one-command installer across Antigravity, Claude Code, Codex CLI, and Cursor.
- [**`codex_antigravity_collab`**](https://github.com/Zer0Echo/codex_antigravity_collab) — Cross-family `Builder != Referee` (`Gemini` + `Codex`) MCP bridge for Gate-4 receipt audits, theorem/proof checks, `Proven-by-Run` code review, and Reviewer #2 red-teaming.
- [**`google-colab-cli-skill`**](https://github.com/Zer0Echo/google-colab-cli-skill) — Headless `--auth=adc` authentication, `BUSY`-kernel GPU liveness, and compute-unit safety guardrails for remote Google Colab runtimes.

---

## License

Released under the [MIT License](./LICENSE).
