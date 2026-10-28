# Validation and Reporting Reference

Loaded on demand by the `security-audit` skill. How a candidate becomes a verdict, what
each verdict must contain, and the shape of the report. Adapted from Cloudflare's
security-audit skill (MIT, see `../LICENSE`); the verdict contracts and the refutation
discipline are carried as written, and the JSON schema and validators are replaced by
markdown records.

## 1. Refute every candidate before keeping it

The rule upstream is that the agent that checks a finding is never the agent that found
it. Honor it as far as the session allows:

- **Full audit, sub-agents permitted by the user:** give each unique candidate to a
  fresh agent that did not hunt it. Send only the candidate, the source paths it cites,
  the relevant companion's validation rules, and the evidence boundary — never another
  verifier's conclusion.
- **Otherwise:** run a deliberate refutation pass after hunting is finished, re-reading
  every cited line cold. Say in the report that verification was a self-review. It is
  weaker than independent review; do not present it as equivalent.

The refutation pass, either way:

1. Verify every trace and evidence location, line, scope, and description. Confirm the
   first entry is a real lower-trust entry point and the last is the claimed sink or
   boundary effect.
2. Reconstruct the strongest validation, identity, authorization, normalization,
   lifecycle, framework, and containment controls on the path. Framework defaults count
   as controls — check them for the pinned version.
3. For a proposed `confirmed` record, reproduce the minimum observed result yourself
   when possible: inputs, interface shape, conditions, and the affected dummy principal
   or resource. Do not infer a stronger result or continue past it.
4. Check that likelihood, impact, and the proposed fix match only what the evidence
   establishes.
5. For a proposed `needs_validation` record, decide whether the blocker is genuinely
   outside source and local observation. If source refutes the trace, reject it. If the
   missing fact remains decisive, keep it and make the plans exact and non-destructive.
6. Keep the fingerprint for the same root cause across every state.

Promote `needs_validation` to `confirmed` only after establishing the complete path and
a bounded observed result. Demote a proposed confirmation to `needs_validation` when a
specific deployment or runtime fact is still unknown. Use `rejected` when source, local
behavior, a visible control, missing meaningful impact, or an impossible prerequisite
refutes the claim. `needs_validation` is never a parking place for a speculative idea.

## 2. The three verdicts

Every record has a stable fingerprint, a title, a description, and repository-relative
source paths. A multi-step trace begins at the entry point, ends at the sink, and lists
propagation steps between them.

**`confirmed`** — a real boundary failure with a complete trace and a bounded observed
result.
- Root cause, and the intended behavior the code should enforce.
- Ordered trace with `file:line` evidence.
- Conditions required for it to happen.
- Execution: the target's native interface (HTTP request, CLI call, library call,
  message, file fixture, browser action, or test) and the exact bounded local input.
- Observed result, stated factually.
- Severity: likelihood, impact, and overall — overall never above demonstrated impact.
- Remediation: the smallest source change at the last trusted decision point, plus the
  regression test.
- Confidence.

**`needs_validation`** — a specific, source-grounded boundary hypothesis blocked by a
fact you cannot observe.
- Claimed root cause, trace, and evidence.
- Blockers: each exact unresolved fact.
- Validation plan: a bounded local next step, an owner-observed deployment check, or
  both when they resolve different facts. A deployment check asks the owner to look at
  a configuration, identity, route, or policy — never to send audit traffic.
- **No severity, no execution, no remediation.** It is not a low-confidence finding.

**`rejected`** — a candidate disproved during validation, kept so the claim is not
re-raised without new evidence.
- Claimed root cause, trace, evidence, and the reason it fails.
- No severity, execution, remediation, blockers, or plan.

## 3. Final check of each kept record

Before writing the report, check each record once more against its verdict.

For `confirmed`:
1. Every trace and evidence path, line, scope, and described operation.
2. The real entry interface and exact local input shape.
3. Every condition, parser or policy step, visible preventing layer, and the observed
   result.
4. The affected principal or resource and the demonstrated impact.
5. Severity: realistic likelihood, demonstrated impact, overall no greater than impact.
6. The fix enforces the invariant rather than moving trust somewhere else.

For `needs_validation`:
1. The source path is real and supports only the root cause claimed.
2. Every blocker is decisive and not already answerable locally.
3. It names a boundary and a possible concrete result, not a generic concern.
4. The plan is exact and applicable; nothing in it is a live probe.

Do not check only the confirmed records. A misleading `needs_validation` handoff wastes
the owner's time and can preserve a false premise.

## 4. Report shape

In guidance mode, answer inline with the same verdict discipline and only the sections
that apply. In a full audit, write the report in this order:

1. **Scope and limits.** What was reviewed, the source ref, that evidence was
   source-and-local only, whether verification was independent or a self-review, and
   what was `deferred` or `out_of_scope`. A scoped or time-limited pass says plainly
   that it is partial.
2. **Posture.** One short paragraph.
3. **Confirmed findings table:** severity, title, affected boundary, one-line observed
   result.
4. **Each confirmed finding:** source location, lower-trust principal, bounded
   reproduction in the target's native interface, conditions, actual result, impact,
   priority rationale, smallest source fix, and regression test.
5. **Needs validation table:** title, trace, exact blocker, local next step, and
   owner-observed check. No severity, and never called a confirmed vulnerability.
6. **Hardening notes and positive patterns,** kept separate from findings.
7. **Coverage summary:** covered, candidate, blocked, and deferred counts from the
   coverage table, with the important exclusions.

Do not describe rejected records as findings. Mention their fingerprints only when they
explain a prior disagreement or a coverage decision.

HTTP is one possible native interface, not the default. A library finding may use a
function call, a parser a fixture, a CLI a command, and infrastructure a rendered
policy. Do not require an endpoint or live environment the target does not have.

Keep the report proportional to the evidence. A clean run may have zero confirmed
findings — state that, with the remaining coverage and validation limits, and do not
invent low findings.
