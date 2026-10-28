---
name: security-audit
description: >
  Use this skill to find vulnerabilities in code that already exists: security audits,
  "find security holes", "is this exploitable", "pen-test the code", vulnerability
  research, triage of a reported issue, or a security review of AI-generated code.
  It is a source-first hunting method with an evidence gate — a candidate becomes a
  finding only when it crosses a real trust boundary with an observed result.
  For making code secure (headers, configs, OWASP checklists, framework hardening),
  use security-hardening instead.
---

# Security Audit Skill

Find vulnerabilities that violate a real trust boundary, then give the owner the source
evidence, a safe reproduction, a priority, and the smallest effective fix. Defensive and
source-first. A candidate without a concrete affected principal, resource, or security
outcome is not a finding.

Adapted from Cloudflare's security-audit skill (MIT — see `LICENSE`). The method, the
evidence gate, the severity anchors, and the attack classes are carried over; the
multi-agent fleet and its Windows-incompatible validators are not. See the end of
`references/hunting-method.md` for exactly what was left out and why.

## Production-Grade Operating Contract

- Before starting, read `../../../RULES.md` when available and apply it as the behavior, safety, validation, and communication baseline.
- If shared rules are unavailable, stay read-only against anything live, never probe deployed or shared systems, expose no secrets, and report only evidence-backed findings.
- Use this skill for audit depth; do not let it override user instructions, repository guidance, or legal/authorization boundaries.
- Keep responses proportional. Use the full report shape for audits; answer inline for a single question or one suspected issue.

## This skill or security-hardening?

| Request | Skill |
|---|---|
| "Is this secure?", "find vulnerabilities", "audit this", "can a user do X they shouldn't" | **security-audit** |
| "Harden this", "add security headers", "set up CSRF/CORS", "OWASP checklist", "secure this upload" | `security-hardening` |
| A finding needs a fix pattern | find it here, fix it with `security-hardening` |

## Operating modes

This skill is guidance by default. Loading it does not authorize a full audit or file
creation.

- **Guidance mode** — a security question, a focused review, triage of one finding, or
  methodology. Use only the parts that apply and answer inline.
- **Full audit mode** — only when the user asks to audit or pen-test the codebase, asks
  for a full or end-to-end security review, or asks for a report. Run the whole workflow
  below and write the report.

If the request could mean either, ask one focused question before starting a full audit.

## Evidence boundary

Source review is read-only. Local evidence comes from the project's own test suite with
dummy principals and tenants — a failing test is the best proof, because it becomes the
regression test. Never probe live, staging, or production systems, use real accounts or
data, publish anything, spend paid quota, or stress a service. Do not run untrusted
third-party code without OS isolation. Detail: `references/hunting-method.md` section 4.

If a decisive fact lives outside the repository — proxy, provider, browser, identity,
or deployment configuration — do not assume it either way. Record `needs_validation`
with the exact missing fact.

## Core principles

### Require a boundary and a result

For every candidate, name: the lower-trust principal, the accepted input or action, the
intended control, the crossed boundary, the affected principal or resource, and the
concrete observed result. A missing best practice, a guessed deployment behavior, a
generic parser crash, or self-impact is not a finding.

### Separate priority from certainty

Only `confirmed` findings get severity, and overall severity never exceeds demonstrated
impact. `needs_validation` is a blocked hypothesis, not a low-confidence finding — it
gets no severity.

- **critical** — an unauthenticated actor gains code execution, full data-store access,
  or takeover of arbitrary accounts.
- **high** — an actor fully defeats an explicit security control with real consequences:
  authentication bypass, cross-tenant read or write, stored script execution affecting
  other users, authenticated code execution, or unauthenticated remote stop of a shared
  service.
- **medium** — a real boundary violation with limited blast radius, uncommon
  preconditions, or consequences confined to a narrow resource set.
- **low** — disclosure of non-secret internals, or an effect needing sustained effort
  for minimal gain.
- **informational** — confirmed but minimal impact, mainly a prerequisite inside a
  larger finding.

High or medium? Ask whether the demonstrated result *fully defeats* an explicit control
for an action with real consequences, or only weakens it. If you cannot state the
concrete damage, the severity is lower than it feels.

### Recommend the smallest effective source fix

Name the invariant the code must enforce and the narrowest change that enforces it at
the last trusted decision point, with a regression test. Prefer a specific file change
over generic hardening advice. An audit describes fixes; it does not apply them unless
asked.

## Where AI-written code breaks — look here first

Generated code usually gets the checklist items right: it adds CSRF tokens and uses the
ORM. It goes wrong at boundaries and in logic, where the model fills the main path and
writes the siblings separately. Start the hunt here; each row names the class to apply.

| Start with | Class |
|---|---|
| Routes that check *who is logged in* but load the record by ID without checking *whose it is* | Access control |
| The second path to the same effect — bulk, export, import, API, queued job, admin screen | Access control · Feature abuse |
| Fields the UI never sends but the API accepts — role, owner, tenant, price, status | Wildcard · Access control |
| Queries that run outside the web request — jobs, commands, raw SQL, caches, search — where request-scoped tenant filtering does not apply | `data-isolation-and-lifecycle.md` |
| Half-finished, stubbed, or experimental features | Wildcard |
| Leftover scaffolding — secrets, debug flags, seed accounts, `TODO: add auth` | Obvious things |
| Webhooks and callbacks — signature checked late, or not at all | `protocols-rpc-and-messaging.md` |
| LLM features — model output or tool arguments reaching a sink, or acting with a broader credential | `ai-and-llm.md` |
| Money, quantities, and multi-step flows — negative or zero values, replay, double submit, skipped steps | Business logic |

This is a starting order, not a substitute for the full method. A finding found here
still has to pass the gate.

## Workflow

1. **Reconnaissance** — map principals, controls, entry surfaces, and sinks; pick the
   companions that apply. `references/hunting-method.md` section 1.
2. **Hunt** — work from a concrete invariant, at depth, including sibling and error
   paths. `references/hunting-method.md` section 2, with `references/attack-classes.md`
   and the selected companions.
3. **Gate** — drop or downgrade anything that does not survive the candidate gate.
   `references/hunting-method.md` section 3.
4. **Refute** — try to disprove each surviving candidate. `references/validation-and-reporting.md`
   section 1.
5. **Report** — `confirmed`, `needs_validation`, and `rejected` kept separate.
   `references/validation-and-reporting.md` sections 2–4.

In a full audit, track coverage in the table described in `references/hunting-method.md`
section 5, and state plainly that one pass is never complete.

## Companion references

Load only the ones reconnaissance found a boundary for.

| Load | When the target has |
|---|---|
| `references/attack-classes.md` | Always — injection, access control, files, crypto, business logic, feature abuse, chained, wildcard, obvious things |
| `references/web-protocol-and-auth.md` | Sessions, CSRF, cookies, JWT, OAuth/OIDC, SAML, MFA, passkeys, password reset, API keys, proxies and caches |
| `references/data-isolation-and-lifecycle.md` | Multiple tenants or owners, caches, search, exports, backups, migrations, deletion, restore |
| `references/client-side.md` | SPAs, DOM rendering, `postMessage`, CORS, WebSockets, service workers, browser storage |
| `references/ai-and-llm.md` | Chatbots, RAG, agent memory, tool calling, MCP, model output used by code |
| `references/protocols-rpc-and-messaging.md` | Webhooks, queues, brokers, pub/sub, gRPC, GraphQL transports, streaming |
| `references/resource-exhaustion-and-availability.md` | Untrusted work that consumes shared CPU, memory, workers, queues, quotas, or paid API spend |
| `references/supply-chain-and-release.md` | Dependencies, CI workflows, release and signing, plugins, updates |
| `references/cloud-and-deployment.md` | IAM, containers, Kubernetes, serverless, ingress, environment configuration |
| `references/hunting-method.md` | Every audit — reconnaissance, method, gate, evidence, coverage |
| `references/validation-and-reporting.md` | Every audit — refutation, verdicts, report shape |

## Anti-patterns

1. Checklist deviations presented as vulnerabilities.
2. Defense-in-depth advice with no reachable boundary violation — if layer A stops the
   attack, the absence of layer B is a hardening note.
3. Live or shared-environment testing where local evidence is insufficient.
4. Guessing provider, proxy, browser, identity, or deployment behavior not in source.
5. Treating intended same-principal authority or self-impact as a cross-boundary result.
6. Reporting a stronger effect than the one observed.
7. Prose-only findings that cannot be checked against source.
8. Severity on `needs_validation` records.
9. Writing the report before the refutation pass, or letting the summary and the
   records disagree.
10. A test on a different database or runtime than production offered as proof of
    engine-specific behavior.

## Output Format

Guidance mode: answer the question with the verdict that applies and its evidence.

Full audit:

```markdown
# Security Audit — <target> @ <ref>

## Scope and Limits
What was reviewed, evidence boundary, independent or self-review, deferred and out of scope.

## Posture
One paragraph.

## Confirmed Findings
| Severity | Title | Boundary | Observed result |
Then per finding: location, principal, bounded reproduction, conditions, result, impact,
priority rationale, smallest fix, regression test.

## Needs Validation
| Title | Trace | Blocker | Local next step | Owner-observed check |
No severity.

## Hardening Notes
Not vulnerabilities. Kept separate.

## Coverage
Covered / candidate / blocked / deferred counts and important exclusions.
```

## L5 Acceptance Gates

- Every confirmed finding names principal, input, control, crossed boundary, affected
  resource, and observed result, with `file:line` evidence.
- Severity follows the anchors above and never exceeds demonstrated impact.
- No severity on `needs_validation`; every one names its exact blocker and a safe plan.
- Each confirmed finding has the smallest source fix and a regression test.
- Verification is stated as independent or self-review, honestly.
- A partial pass says it is partial.

## Handoffs

- Fix patterns, secure configuration, and framework hardening → `security-hardening`.
- Writing the failing test that proves a finding → `test-driven-development`, `testing-qa`.
- Whole-project review that needs a security layer → `senior-fullstack-audit` calls this skill.
- Before reporting an audit as complete → `verification-before-completion`.

## Example Trigger Phrases

- "Find security vulnerabilities in this codebase"
- "Audit this for security holes before launch"
- "Can a user see another tenant's data?"
- "Is this endpoint exploitable?"
- "I used AI to write this — what did it get wrong security-wise?"
- "Triage this vulnerability report"

## Usage Limitations

- Do not probe, scan, or send traffic to any deployed, staging, or shared system.
- Do not develop exploit chains beyond the minimum dummy-data boundary result.
- Do not report a finding without a trace in source.
- Do not expose real secrets, tokens, or personal data in findings.
- Do not modify the code under audit unless the user asks for fixes.
