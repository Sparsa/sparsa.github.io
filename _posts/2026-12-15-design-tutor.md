---
title: "design-tutor: Learning AI-Written Hardware Designs You Have to Own"
date: 2026-12-15
description: "An agent skill that teaches how RTL and verification benches actually behave via source-checked maps, cycle-by-cycle walkthroughs, source-graded quizzes, and opt-in directed simulations."
categories: [hardware-verification]
tags: [rtl, verification, agent-skills, systemverilog]
mermaid: true
---

AI coding agents now write and review a growing share of RTL and verification bench code, yet human engineers still have to understand that code well enough to sign off on it. Reading unfamiliar SystemVerilog and testbenches cold is slow, and accepting a fluent AI summary on faith is how subtle off-by-one cycles, stale comments, and wrong mental models slip into sign-off.

[`design-tutor`](https://github.com/Sparsa/design-tutor) (Apache License 2.0) is an agent skill (`SKILL.md`) built for this gap. It follows the [Agent Skills](https://agentskills.io) format and works with any coding agent or LLM harness—Claude Code, Codex, Gemini CLI, Antigravity, Cursor, OpenCode, or loading `SKILL.md` directly with any model. Instead of generating another unverified overview, it forces every claim through a citation checker and makes the engineer do the reasoning.

---

## Two Rules That Keep It Honest

Everything in `design-tutor` serves two core rules:

1. **Every claim is checked against the source before you see it.** Every claim cites a `path:line` location alongside a required whole-word code identifier anchor (at least 3 characters, matched outside comments), such as `` `dcache.sv:66` [DRAIN_WRITE] ``. Before displaying maps, walkthroughs, or grading verdicts, the skill writes the output and runs its bundled `scripts/check_citations.py` checker—only showing the answer once the checker exits `0`, or explicitly marking any broken citation as `"not verified"`. After writing an area map, it also re-reads three randomly chosen claims cold against the source to confirm the cited lines genuinely support them.
2. **You do the thinking in grill mode.** In quiz/grill mode, questions are presented without hints, recommended answers, or pointers to where to look. Answer keys are written privately under `.design-tutor/answer-keys/` and kept out of the conversation, and user answers are graded against the source code rather than against an earlier AI summary.

Every explanation also separates claims into three explicit evidence levels: **verified in source** (with a checked citation), **verified by simulation** (with the directed test), and **from documentation only**. Whenever comments or design notes disagree with executable RTL or bench logic, the logic is treated as ground truth and comments are cited only to record intent via `[comment: text]`.

---

## Four Composable Modes

The workflow chains naturally from high-level orientation down to signal-level proof:

```mermaid
flowchart LR
    M["map<br/>(area overview + cited claims)"] --> E["explain<br/>(cycle-by-cycle walkthrough)"]
    E --> G["grill<br/>(source-graded quiz rounds)"]
    G --> S["show<br/>(opt-in directed simulation)"]
    S -.->|"corrects stale assumptions"| M
```

| Mode | Example prompt | What it produces |
|---|---|---|
| **map** | *"map the store buffer"*, *"where do I start?"* | One file per configured area under `.design-tutor/map/` covering purpose, interfaces, state and timing, numbered cited claims, easy/medium/hard newcomer questions, and open points—stamped with `git rev-parse HEAD` (or a drop manifest/hash) to detect staleness later. |
| **explain** | *"walk me through a store draining into the L1D"* | One concrete scenario walked cycle by cycle (typically as a signal-value cycle table), naming every condition, stall, hazard, arbitration choice, and which verification bench check catches a bug there. |
| **grill** | *"grill me on the LR/SC reservations"* | Rounds of 2–4 gradable questions (at most ~8 answerable items) across a 5-level ladder: (1) recall, (2) mechanism, (3) scenario, (4) counterfactual, and (5) verification. Grades with code evidence, names misconceptions for targeted follow-ups, and logs progress in `.design-tutor/progress.md`. |
| **show** | *"show me the waveform for that"* | A minimal directed simulation in an isolated scratch directory when words alone cannot settle a timing or ordering question, returning a compact cycle table or waveform path. |

---

## The Citation Checker

Citations use a backticked file and line specification followed by a square-bracketed code anchor:

```markdown
`dcache.sv:66` [DRAIN_WRITE]
`rtl:store_buffer.sv:27` [head_q]
`dcache.sv:10` [comment: Reservation model]
`dcache.sv#L66-L68` [DRAIN_POP]
```

- **Source prefixes** (like `rtl:`) disambiguate filenames across multiple configured source trees.
- **Line formats** accept `:12`, `:12-15`, `:12,40-42`, `:12:5` (column), `:L12-L15`, and `#L12-L15`.
- **Comment stripping** prevents an anchor appearing only in a comment from passing as code evidence; it handles SystemVerilog, C/C++, assembly, `.f` filelists, Python, shell, TOML, YAML, `Makefile`, `Dockerfile`, and VHDL.

You can run the checker directly on any map or markdown file:

```bash
python3 ~/src/design-tutor/skills/design-tutor/scripts/check_citations.py \
  --config .design-tutor.toml .design-tutor/map/*.md
```

It requires Python 3.11+ (`tomllib`) or Python 3.9+ with `tomli`, and exits with `0` when all citations hold, `1` when any citation is broken (or when warnings exist under `--strict`), and `2` on configuration or usage errors.

---

## Safety Guardrails in Show Mode

Running RTL simulators touches licensed tools, shared regression builds, and compute, so `show` mode is strictly opt-in and guarded:

- **Explicit opt-in:** Requires a `[show]` section in `.design-tutor.toml`. If `[show]` is missing or the simulator fails to start, the skill declines honestly, never fabricates signal values, and falls back to `explain` mode.
- **Confirmation before launch:** Displays the resolved `setup` and `command` to the user and runs them only after confirmation.
- **Isolated scratch runs:** Writes generated tests and simulator build artifacts only to a fresh `<scratch>/<area>-<short-scenario>-<timestamp>/` directory. `scratch` must lie outside every source root, and live regression build directories (`sim_build`, `work/`) are never shared or copied.
- **Busy checks and clean trees:** Runs the configured `busy_check` command before launching (stopping on any non-zero exit or timeout), enforces `timeout_seconds`, and checks `git status --porcelain` before and after to verify source trees were untouched.

---

## Installing and Configuring

Clone the repository and symlink `skills/design-tutor` into the skills directory used by your agent:

```bash
git clone git@github.com:Sparsa/design-tutor.git ~/src/design-tutor
```

| Agent / Harness | Global skills path | Project skills path |
|---|---|---|
| Cross-agent / Codex / OpenCode / Cursor | `~/.agents/skills/design-tutor` | `.agents/skills/design-tutor` |
| Claude Code | `~/.claude/skills/design-tutor` | `.claude/skills/design-tutor` |
| Gemini CLI / Antigravity | `~/.gemini/skills/design-tutor` | `.gemini/skills/design-tutor` |

For any other model or custom harness, load `skills/design-tutor/SKILL.md` (and `skills/design-tutor/references/*.md` as needed) as instructions and invoke `scripts/check_citations.py` directly from the cloned repo.

In the hardware repository you want to learn, copy the example configuration to `.design-tutor.toml` at the repository root and configure `[[sources]]` (including `read_only = true` for drops), `[[docs]]`, `[[areas]]`, and optionally `[show]`:

```bash
cp ~/src/design-tutor/skills/design-tutor/assets/design-tutor.example.toml .design-tutor.toml
```

Keep personal learning state out of git while sharing `.design-tutor/map/` with your team:

```gitignore
.design-tutor/progress.md
.design-tutor/answer-keys/
.design-tutor/tmp/
```

---

## Scope and Evaluation

`design-tutor` is strictly read-only on design sources: it does **not** review diffs for bugs, write or modify RTL or testbenches, run regressions, or stress-test architectural plans.

The repository ships with 41 `pytest` unit tests for `check_citations.py` (`scripts/test_check_citations.py`) and 7 self-contained behavioral evaluation cases under `evals/` running against a Verilator-clean SystemVerilog fixture (`store_buffer.sv` and `dcache.sv`, including a deliberate stale header comment trap). The eval cases follow the `claude plugin eval` layout and use plain shell scaffolding (`place-files.sh`), Markdown prompts (`prompt.md`), and graders (`graders/*.md`) so they can also be driven with any model or evaluation harness.
