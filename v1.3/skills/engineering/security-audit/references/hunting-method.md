# Hunting Method Reference

Loaded on demand by the `security-audit` skill. Reconnaissance, the hunting method,
the candidate gate, and coverage tracking. Adapted from Cloudflare's security-audit
skill (MIT, see `../LICENSE`): the method and the gate are carried as written; the
multi-agent fleet, the JSON coverage ledger, and its validators are replaced by a
single-agent workflow that runs on any platform. What was dropped and why is listed
at the end.

## 1. Reconnaissance — answer these before hunting

Read the target. Do not use the network and do not run anything yet. Answer each set
with repository-relative `file:line` references, and mark every answer that depends on
something the repository cannot show.

**Product and stack.**
1. Product type, users, operators, and the ordinary trust-sensitive actions.
2. Languages, frameworks, build system, runtimes, and the deployment models visible in
   the repository.
3. Entry points and subsystem boundaries.
4. Build and test commands that run offline with dependencies already present, and the
   inputs they process.
5. Comparable software, only where the repository makes the comparison concrete.

**Principals, authority, and controls.**
1. Each lower-trust principal and the actions it has by design.
2. Authentication or peer identity at each entry surface.
3. Per-resource authorization and tenant/owner scope.
4. Background, job, webhook, plugin, model/tool, or CI authority.
5. Privilege changes, confirmation, revocation, recovery, and fallback paths.
6. Which controls are visible in source and which depend on a deployment fact.

**Entry surfaces, copies, and sinks.** Inventory every place external or lower-trust
input enters — HTTP/browser, RPC/message/webhook, files and archives, CLI/env/config,
plugins/dependencies/CI, model context and tool arguments. For each, follow the major
transformations, stored or derived copies, and security-relevant sinks. Note parallel
paths to the same effect: they are where controls go missing.

**What can be checked locally.** Existing tests or fixtures that can show a boundary
with dummy data; commands that would fetch, publish, contact paid APIs, or touch shared
state (mark these prohibited); and deployed controls the repository cannot establish,
which make a decisive lead `needs_validation`.

Summarize in about a page: principals and protected resources, entry surfaces, trust
boundaries with the strongest control on each, starting paths, and which companion
references apply. Select a companion because reconnaissance found the boundary its
"When to load this file" section describes — not because a framework name appears.

## 2. The method

Your goal is to find source-grounded security invariant failures and the smallest fix,
not to expand harm beyond the boundary result.

**Read the code at depth.** Follow each input through parsing, identity, authorization,
normalization, state, derived copies, and the final sink. Read sibling, legacy, batch,
retry, cancellation, migration, and error paths that produce the same effect. Compare
sibling controls for *equivalence*, not only presence, and compare what one component
guarantees with what the next component assumes.

**Work from a concrete invariant.**
1. Name the lower-trust principal and starting capability.
2. Name the accepted value, action, state transition, or resource selector.
3. Locate the control that should reject, bind, isolate, limit, or revoke it.
4. Trace the exact source path after that decision.
5. Stop at the smallest affected dummy record, wrong return value, or locally
   observable effect.
6. State a source-level change and a regression case that enforce the invariant.

**Depth bound.** Trace only paths that reach the boundary under review or whose
guarantees it relies on. Stop as soon as the invariant is settled either way and
record the result — covered, candidate, or blocked — instead of continuing to search.

**Test sad paths and disagreements.** Check absent, empty, zero, negative, maximum,
over-limit, duplicate, mixed encoding, stale, revoked, reordered, concurrent, partially
migrated, failed-dependency, and rollback state, only where the interface accepts them.
Compare canonicalization and units at every parser or policy handoff. For multi-step
issues, treat each output as a prerequisite; if any prerequisite is not established,
record a blocker rather than assuming the later step.

**Search for variants.** When a high or critical candidate reveals a reusable root
cause, search the code under review for lexical, structural, and logical variants.
Consolidate the same root cause, but establish each variant's conditions and impact on
its own.

## 3. The candidate gate — apply before reporting anything

1. A candidate needs a complete repository-relative source trace and evidence for the
   claimed root cause, including the strongest source-visible control.
2. A proposed `confirmed` record needs a bounded local observed result, meaningful
   impact across a stated boundary, complete conditions, and no visible preventing
   layer.
3. Do not strengthen a crash into code execution, ordinary work into shared
   availability, or a same-principal action into privilege gain.
4. If a required fact is not visible in source or locally observable, use
   `needs_validation`. Name the exact blocker; give it no severity and no speculative
   completion.
5. A missing best practice with no affected principal or resource is a hardening note,
   not a finding. A candidate disproved by source is `rejected`, not `needs_validation`.
6. Use the same source-derived fingerprint for the same root cause in every state — a
   stable slug such as `authz:invoice-export:missing-tenant-scope`. Never include a
   line number, severity, or verdict in it.
7. If nothing survives these gates, report that. Do not invent low findings to fill the
   report.

## 4. Bounded local evidence

The usual target is your own repository. The strongest evidence is **a failing test in
the project's own test suite** that shows the boundary failure with dummy data — it
proves the finding and becomes the regression test once the fix lands.

- **Allowed:** the project's existing test runner; a new focused test or minimal
  harness; small fixtures; dummy principals and two dummy tenants; locally rendered
  configuration; mocked external, paid, or provider calls.
- **Not allowed:** live, staging, or production endpoints; real accounts or
  credentials; production data; shared queues, cloud resources, registries, or signing
  services; publishing; stress or load; spending paid API quota; anything after the
  minimum dummy-data boundary result.
- **Untrusted or third-party code:** read it, do not execute it without OS isolation
  (no network, empty environment, read-only source, scratch-only writes, resource
  limits). If that isolation is unavailable, keep the lead as `needs_validation` with
  the missing capability as its blocker.
- **Do not install or fetch** tools or dependencies to run a check.
- **Engine and environment mismatch is not evidence.** A test that passes on SQLite
  does not establish MySQL or PostgreSQL behavior — SQLite stores datetimes as text and
  does not range-check them, among other differences. When the decisive behavior is
  engine-, OS-, or version-specific and the test does not run on that engine, keep it
  `needs_validation`.

Record the exact input, command, and minimum result. Never capture the ambient
environment, credentials, or session state in the record.

A deployment, browser, provider, proxy, broker, OS, package, secret, or identity fact
outside source is not proof either way. If one is decisive, return `needs_validation`
with the exact missing observation and a safe owner-observed check.

## 5. Coverage tracking for a full audit

One pass is never complete; say so. Track coverage as a table, one row per material
combination of entry surface × trust boundary × attack class:

| Surface | Boundary | Class | Status | Paths reviewed | Result |
|---|---|---|---|---|---|
| `POST /invoices/{id}/export` | `InvoicePolicy::export` | Access control | covered | `app/Http/…` | per-item check present |

Statuses: `planned` · `covered` (reviewed, nothing survived the gate) · `candidate`
(produced a fingerprint) · `blocked` (partial review, named blocker) · `deferred` (not
reached, with reason) · `out_of_scope`.

Rules that carry over unchanged:
- A row is `covered` only with the paths actually read. "Auth reviewed" is not
  coverage.
- After the first pass, re-read the table as a critic: unmapped entry points, unchecked
  parallel paths, missing lifecycle modes (retry, migration, restore, deletion), and
  rows closed without paths. Add what is missing before calling the pass done.
- A scoped or time-limited pass states that it is partial, and lists what it did not
  reach as `deferred` or `out_of_scope` — never as `covered`.
- With a prior audit of the same code, compare current source against each prior
  finding. Carry a prior `confirmed` finding only if its source and conditions are
  unchanged; changed source means re-validate. Prior `needs_validation`, `deferred`, and
  `blocked` rows are current work, never proof of coverage.

## What was not ported, and why

- **The multi-agent fleet** (parallel hunters, coverage-critic waves, budget gates).
  It assumes parallel sub-agents and a cost budget. In a single session, the same
  discipline is applied by one agent and the critic re-read in section 5.
- **The JSON coverage ledger and its validators** (`validate-coverage-ledger.cjs`,
  `validate-findings.cjs`, `report-schema.json`). Both validators refuse to run on
  Windows — they require POSIX no-follow file opens and exit 1 even on an empty
  document — and their CLI tests are skipped there rather than passed. The coverage
  table above carries the same discipline in a form any platform can use.
- **The artifact-promotion procedure** (descriptor-relative, no-follow copy of sandbox
  output). It exists to stop untrusted target code from planting files in retained
  evidence, which matters when auditing third-party code inside a sandbox. For your own
  repository, a test in the project's suite is the evidence.
- **Native/binary/kernel and desktop/mobile/local-IPC companions.** Out of scope for the
  stacks this pack targets. They remain in the upstream skill if a target needs them.
