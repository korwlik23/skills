You are working inside the v1.3 AI skills pack (**36 skills** across 6 buckets:
16 engineering + 6 lifecycle + 4 communication + 2 project + 1 meta `skill-benchmark`
+ 7 design), plus 53 standalone skills outside the buckets.
The rigid debugging gate lives inside `bug-debugging`.

v1.3 = v1.2 + three new skills (`post-mortem`, `management-talk`, `scrutinize`),
a recite-verbatim mantra inside the Rigid Debugging Gate, a mandatory
"Simpler-alternative pass" in `code-review-refactor`, the "one iteration is normal,
three is a smell" revision-loop guardrail, explicit cross-skill handoff lines wiring
the lifecycle end-to-end, a 5-bucket directory structure, and slimming of
`bug-debugging` and `code-review-refactor` by moving framework-specific and long
reference material into per-skill `references/` files. The new skills and the
mantra / simpler-alternative / bucketing patterns are adapted from the 9arm-skills
pack. v1.2's domain knowledge and Workflow Discipline Layer carry over unchanged.

Pack layout: `RULES.md` and `AGENTS.md` are at the pack root; skills live
at `skills/<bucket>/<name>/SKILL.md`. Each `SKILL.md` reaches the contract via
`../../../RULES.md` (three levels up). Long framework-specific material lives in
`skills/<bucket>/<name>/references/*.md`, loaded on demand and referencing
`../../../../RULES.md` (four levels up).

`skills/` also holds **53 standalone skills at the top level**, outside the buckets:
marketing (ads, SEO, copywriting, pricing, launch, …), n8n workflow authoring, and
`mmx-cli`. Claude Code loads them with the plugin, but they do not carry this pack's
contract block. For code work, prefer the bucketed skills; a bucketed skill may call a
standalone one by name (e.g. `project-blueprint` uses `site-architecture`).

Buckets:
- **engineering/** — 16 domain skills for code work (backend, frontend, security-audit,
  security-hardening, database, deployment, migration, testing, git, bug-debugging, code-review-refactor,
  scrutinize, release-version, remove-color-transition, remove-shadow-utilities,
  shadcn-reinstall)
- **lifecycle/** — 6 process gates (project-blueprint, brainstorming, writing-plans,
  test-driven-development, verification-before-completion,
  finishing-a-development-branch)
- **communication/** — 4 written-artifact skills (post-mortem, management-talk,
  project-documentation, project-job-description)
- **project/** — 2 whole-project skills (senior-fullstack-audit, project-sitemap)
- **meta/** — 1 pack self-evaluation skill (skill-benchmark)
- **design/** — 7 visual-design skills imported from UI UX Pro Max (MIT): ui-ux-pro-max,
  ui-styling, design-system, design, brand, banner-design, slides. Pick them by task
  phase without being asked — see `RULES.md` Skill Selection Rule 8.

Before changing, reviewing, or acting on any task in this directory:

1. Read `RULES.md` as the shared operating contract — including the **Workflow Discipline
   Layer** (instruction priority, mandatory skill invocation, Rigid/Flexible skill types,
   the development lifecycle, the four HARD GATES, the Red Flags table, and the
   three-iteration revision rule) and the Evidence-Based Findings principle.
2. **Skill invocation is mandatory.** If there is even a ~1% chance a skill applies, read
   and apply its `SKILL.md` BEFORE any response or action — including clarifying questions
   and codebase exploration.
3. Read the relevant `skills/<bucket>/<skill>/SKILL.md` files for domain-specific guidance.
4. If `RULES.md` and a `SKILL.md` conflict, use `RULES.md` for behavior, safety,
   communication, escalation, and validation. Use `SKILL.md` for domain-specific detail.
5. User instructions override both, except for destructive, unsafe, or unverifiable
   actions, which still require explicit confirmation or a clear limitation note.
6. Report only issues backed by clear evidence. Separate provable behavior from
   assumptions. Do not turn stylistic preferences into findings unless they have
   measurable system impact.

## Development Lifecycle

For any non-trivial build, bugfix, or behavior change, move through these gates in order.
Skipping a gate requires explicit user permission.

```
project-blueprint (new product) or brainstorming (feature / change)
   → writing-plans → test-driven-development + (domain skills)
   → verification-before-completion → finishing-a-development-branch
   → (optional) post-mortem → (optional) management-talk
```

Debugging path: `bug-debugging` (Rigid Debugging Gate with recite-verbatim Debug Mantra)
→ reproduce → root cause → failing test → fix → `verification-before-completion` →
`post-mortem` (if non-trivial) → `management-talk` (if leadership / PM needs the update).

Review path: pair `scrutinize` (outsider stance, simpler-alternative pass) with
`code-review-refactor` (checklist) — they don't overlap.

The four HARD GATES from `RULES.md` always apply:
- **Design before code** — no implementation until a design is approved.
- **Structure before code** — state the file/module layout before implementing; one file =
  one responsibility; split when a file's public methods fall into groups sharing no
  services or models, not by line count; never put an entire product in one
  namespace/controller/page, and never bolt an unrelated job onto an existing file — split first.
- **Verification before completion** — no "done" without observed evidence.
- **Branch & worktree lifecycle** — avoid extra branches/worktrees; when done, merge into
  main locally and delete the branch + worktree without asking (`-d`, no `--force`, no push);
  ask only on failed checks, conflicts, or a requested PR.

Production-grade skill changes should keep `SKILL.md` concise, move large
examples/templates into `references/`, include explicit safety gates for destructive
operations, and preserve valid YAML frontmatter with `name` and `description`.
