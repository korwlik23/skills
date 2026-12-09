---
name: project-blueprint
description: >
  Use this skill when starting a new website, app, or product from a business idea, before
  any code exists. Produces six linked planning documents: product requirements (PRD),
  technical requirements (TRD), app flow, design brief, backend schema with access rules,
  and implementation plan. Triggers on "new project", "I want a website/app for my
  business", "write a PRD", "TRD", "app flow", "user flow", "design brief", "plan the
  database and who can see what", "project blueprint", "เอกสาร 6 อย่าง", "วางแผนโปรเจกต์",
  "เริ่มโปรเจกต์ใหม่", "อยากทำเว็บ", or "อยากทำแอป". Also use it to create or update just
  one of the six. For a single feature in an existing product, use brainstorming instead.
---

# Project Blueprint

Turn a business description into six short documents that agree with each other, so the
build starts from decisions the user has approved.

## Production-Grade Operating Contract

- Read `../../../RULES.md` first and apply it as the behavior, safety, validation, and
  communication baseline.
- For a new product, this skill satisfies the **Design Before Code** and **Structure
  Before Code** HARD GATES in place of `brainstorming`. Do not run both for the same scope.
- Do not write implementation code, scaffold, or install packages while using this skill.
- Read existing blueprint files before changing them. Update in place; never overwrite
  them wholesale without the user's confirmation.

## Which Skill to Use

| Situation | Use |
|-----------|-----|
| New product, website, or app | This skill, all six documents |
| User asks for one document (e.g. only a PRD) | This skill, that document only; list what it assumes from the missing ones |
| One feature or behavior change in an existing product | `brainstorming`; update affected blueprint files if they exist |
| Documenting code that already exists | `project-documentation` or `project-sitemap` |

## The Six Documents

Write to `docs/blueprint/`, or the project's existing planning location. Read the matching
template section just before writing each document.

| File | Answers | How |
|------|---------|-----|
| `01-prd.md` | What can each kind of user do? What is out of scope? | Template |
| `02-trd.md` | What is it built with, why, and what does it cost to run? | Template; `backend-architecture` for module boundaries |
| `03-app-flow.md` | Where does each action lead, including when it fails? | Template; `site-architecture` if public pages need SEO structure |
| `04-design-brief.md` | What do the product and every screen look like? | `ui-ux-pro-max` for visual direction, then the template |
| `05-backend-schema.md` | What data is stored, where, and who can see or change it? | Template; `database-performance` for schema rules, `security-hardening` for access control |
| `06-implementation-plan.md` | What gets built first, and how do we know each step works? | Template; milestones only |

Templates: `references/document-templates.md`.

## Process

1. **Read what exists**: the user's description, repository, brand assets, earlier docs.
2. **Ask only what changes the plan**, one question at a time, in plain language. Cover
   who uses it, the one thing it must do well, whether it takes payments or stores
   personal data, and budget, deadline, or existing tools. Skip anything already answered.
   Choose sensible defaults for the rest and record them as assumptions.
3. **Write `01-prd.md` and get approval.** Everything else depends on its scope. If the
   idea is several products, propose which one to build first.
4. **Present 2–3 technical approaches** with trade-offs and a recommendation. Once the
   user picks one, write `02-trd.md`, including the file/module layout.
5. **Write `03-app-flow.md`**, then `04-design-brief.md` and `05-backend-schema.md` from
   its screen list. Show the visual direction and the access table to the user; those are
   the parts they are best placed to correct.
6. **Write `06-implementation-plan.md`** as ordered milestones.
7. **Run the consistency check** below and fix what it finds.
8. **Get approval of the full set**, then hand the first milestone to `writing-plans`,
   which breaks it into small tasks. Plan later milestones when they are reached.

If the user asks for all six in one go, draft them all with assumptions marked, then ask
for one review at the end. Approval is still required before code.

## Linking the Documents

Use stable IDs: features `F-01`, screens `S-01`, data entities `D-01`, milestones `M-1`.
Define each ID once, in its own document, and refer to it elsewhere. Never reuse the ID
of something removed.

### Consistency Check

- Every in-scope feature appears in at least one flow and exactly one milestone.
- Every screen in the flow has an entry in the design brief, and the reverse.
- Every feature that saves or shows data names its entities; every entity serves a feature.
- Every role in the PRD has a column in the access table, including visitors who are not
  signed in.
- Every external service a feature needs is in the TRD, with its cost and failure behavior.
- Nothing listed as out of scope appears in documents 02–06.

Report gaps you cannot resolve as open questions. Do not invent an answer to close one.

## Writing Rules

- Write in the user's language. Explain technical choices by what they mean for the
  business; the reader may not be an engineer.
- Keep each document as short as the product allows. Omit template sections that do not
  apply.
- Separate what the user said from what you assumed.
- Check prices, limits, and versions against current official sources, or mark them
  unverified.
- Never put real credentials or real customer data in a document.
- Flag legal duties around personal data (such as PDPA or GDPR) for the user to confirm.
  Do not present them as legal advice.

## When Plans Change

Change the document that owns the decision first, then those that refer to its IDs, then
rerun the consistency check. If code and blueprint disagree, report it and ask which is
right.

## L5 Acceptance Gates

- The requested documents exist, with no unfilled placeholders.
- Each feature has acceptance criteria that someone could check by using the product.
- Flows cover failure, empty, and no-permission cases as well as success.
- Access rules state who can read, create, change, and delete each entity, and where the
  server or database enforces it.
- The TRD contains a file/module layout with one responsibility per file.
- The consistency check was run and its result reported.
- The user approved the blueprint before any implementation began.

## Output Format

```markdown
## Blueprint: <product>

### Documents
Paths written or updated.

### Key Decisions
The few choices that shape the build, and why.

### Assumptions to Confirm
What was decided without the user, and what changes if it is wrong.

### Consistency Check
Passed, or the gaps that remain.

### Next Step
Approval needed, then `writing-plans` for M-1.
```
