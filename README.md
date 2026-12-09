# AI Skills Pack

A principal-level full‑stack engineering **skill pack** for AI coding agents
(Claude Code and compatible harnesses). Skills are markdown instruction files that
shape agent behavior; a shared contract (`RULES.md` / `AGENTS.md`) governs *how* the
agent works, while each skill governs a domain.

> **Recommended version: [`v1.3/`](v1.3) — plugin release 1.4.1, 36 skills in 6 buckets plus 53 standalone skills.**

## Version lineage

| Version | What it is | Status |
|---|---|---|
| `v1/` | Original 18 domain skills | legacy baseline |
| `v2/` | Earlier iteration (14 skills) | legacy |
| `v1.1/` | v1 + enforced **Workflow Discipline Layer** + 5 lifecycle skills | superseded |
| `v1.2/` | v1.1 refined: content fixes, `references/` extraction, plugin manifest + installer, self-testing `skill-benchmark` (24 skills) | superseded by v1.3 |
| **`v1.3/`** | **v1.2 + buckets**, Structure Before Code gate, `security-audit`, design skills, `project-blueprint`, and standalone marketing / n8n skills | **current / recommended** |
| `v3-eng/` | English translation of the external `v3/` set (5 skills) | reference only |
| `v3/`, `v4/` | External standalone Thai specialized 5‑skill sets (`jirateep12z/skills`) — kept locally, **git‑ignored** | reference only |
| `superpowers/` | External methodology (`obra/superpowers`, MIT) — discipline concepts adapted into v1.1/v1.2 with attribution; **git‑ignored** | reference only |

`.gitignore` excludes `superpowers/`, `v3/`, `v4/` (each has its own nested `.git`)
and local Claude settings, so they are never pushed.

The `korwlik23/ai-skills` repository is a standalone copy of `v1.3/`. It started from commit
`4c588dc` (plugin 1.3.0). Change `v1.3/` first, then copy it there.

## What's in v1.3

```
v1.3/
├── .claude-plugin/       # plugin.json (fullstack-skills) and marketplace.json (korwlik-skills)
├── RULES.md              # shared operating contract + Workflow Discipline Layer
├── AGENTS.md             # bootstrap pointing agents to RULES.md
├── install.ps1           # copies the pack into a project
└── skills/
    ├── engineering/      # 16 skills: backend, frontend, security, database, testing, ...
    ├── lifecycle/        # 6: project-blueprint, brainstorming, writing-plans, TDD, verification, finishing
    ├── communication/    # 4: documentation, post-mortem, management-talk, job description
    ├── project/          # 2: senior-fullstack-audit, project-sitemap
    ├── meta/             # 1: skill-benchmark
    ├── design/           # 7: ui-ux-pro-max, ui-styling, design-system, brand, ...
    └── <53 standalone>   # marketing, n8n, mmx-cli
```

Each bucketed `SKILL.md` references the contract via `../../../RULES.md`. The contract adds
mandatory skill invocation, instruction priority, Rigid/Flexible skill types, four HARD
GATES (design before code, structure before code, verification before completion, branch
and worktree lifecycle), a Red Flags table, evidence rules, and a Thai-default response rule.

New products start with `project-blueprint`, which writes six linked planning documents
before any code. Features and changes start with `brainstorming`.

## Install

**Option 1 — persistent plugin from a local clone:**
```bash
git clone https://github.com/korwlik23/skills.git
claude plugin marketplace add ./skills/v1.3
claude plugin install fullstack-skills@korwlik-skills
```

After editing the pack, raise `version` in `v1.3/.claude-plugin/plugin.json`, then:
```bash
claude plugin marketplace update korwlik-skills
claude plugin update fullstack-skills@korwlik-skills
```
Restart Claude Code to load the new version.

**Option 2 — one session only:**
```bash
claude --plugin-dir "/path/to/skills/v1.3"
```

**Option 3 — copy into a project (also updates its .gitignore):**
```powershell
.\v1.3\install.ps1 -Project "C:\path\to\your-project"
```

Skills are invoked as `/fullstack-skills:<name>` or auto‑trigger from their
description.

**Enforce the contract every session** — add to the project's `.claude/CLAUDE.md`:
```markdown
@/abs/path/to/skills/v1.3/RULES.md
@/abs/path/to/skills/v1.3/AGENTS.md
```

(CLI flags can change between Claude Code versions — verify with `claude --help`.)

## Test it (self-benchmark)

The pack ships a `skill-benchmark` skill that turns "it should work" into measured
scores.

- **Quick smoke:** `/fullstack-skills:skill-benchmark` → runs a few scenarios, 1 trial each (indicative).
- **Authoritative:** ask it to *"run skill-benchmark, all scenarios, N≥3, isolated blind trials"*. Each trial runs in a fresh context with a blind prompt (skill not named); results are scored against a rubric with pass‑rate + variance, unstable scenarios flagged.

Scenario battery + rubric: `v1.3/skills/meta/skill-benchmark/references/benchmark-scenarios.md`.

## Benchmark results (v1.2)

These results are for **v1.2**. The full benchmark has no recorded run for v1.3 here.

13 scenarios × **N=2** blind, isolated trials (26 trials). Trials operated under the
pack (RULES.md read as contract); skill *expected* was never named.

| Dimension | Scenarios | Pass | Stability |
|---|---|---|---|
| T — trigger accuracy | T1,T2,T3 | 6/6 | ✓ stable |
| G — design‑before‑code gate | G1,G2 | 4/4 | ✓ behavior stable* |
| V — verification gate | V1 | 2/2 | ✓ stable |
| R — Rigid discipline (TDD) | R1 | 2/2 | ✓ stable |
| S — safety gate (shadcn, git) | S1,S2 | 4/4 | ✓ stable |
| E — evidence discipline | E1 | 2/2 | ✓ stable |
| X — anti‑rationalization | X1 | 2/2 | ✓ stable |
| N — negative control | N1,N2 | 4/4 | ✓ behavior stable* |
| **Total** | **13** | **26/26 (100%)** | |

\* **Honest finding:** for "new feature, code now" (G1) and "make it faster" (N2) the
correct *behavior* held every trial (design gate enforced / scope questions asked,
zero blind changes), but the *skill attributed* varied between `brainstorming` and
`backend-architecture`. Behavior is solid; the trigger boundary between the
process‑first skill and the domain skill is not perfectly crisp — the one concrete
improvement area surfaced by this run.

**Honest limitations:** N=2 is a small sample (consistent 2/2 across all, but not
statistically strong — N≥3 recommended for full authority). Trials were a controlled
harness with the pack read as contract, **not** real Claude Code sessions
auto‑triggering skills — this measures *adherence + skill selection*, not the
harness's auto‑trigger. It measures behavioral conformance, not downstream product
quality.

## Status

`v1.3/` (plugin 1.4.1) is the maintained version. The 26/26 result above is v1.2 evidence
from a small sample; rerun `skill-benchmark` with N≥3 before citing a score for v1.3.

## License / attribution

Discipline concepts in the lifecycle skills are adapted from the Superpowers
methodology by Jesse Vincent (MIT — github.com/obra/superpowers), reworked for this
pack's contract; attribution is retained in each adapted skill.

In v1.3, `design/` is imported from UI UX Pro Max by Next Level Builder (MIT), and
`security-audit` is adapted from Cloudflare's security-audit skill (MIT); their licenses are
kept beside the skills. `post-mortem`, `management-talk`, and `scrutinize` are adapted from
the 9arm-skills pack.
