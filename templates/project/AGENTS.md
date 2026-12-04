# [PROJECT_NAME] instructions

Before changing files, read the complete
[portable invariants](AGENT_INVARIANTS.md). Project policy may tighten those
rules but must not silently weaken them.

## Product boundary

[One paragraph: who uses this project, the decision or job they complete, what
the system may do, and what it must never do.]

## Invariants

- [The most important truth the implementation must preserve.]
- [The authorization or data-integrity boundary.]
- [The observable rendering or API contract.]

## Run it

```bash
[INSTALL_COMMAND]
[START_COMMAND]
```

## Verification

```bash
[FAST_OFFLINE_TEST]
[FULL_TEST]
[FORMAT_OR_TYPECHECK]
```

Tests use realistic personas and cover happy, rejected, degraded, adversarial,
burst, and sustained-use paths in proportion to risk.

## Repository map

```text
[PATH]/    [RESPONSIBILITY]
[PATH]/    [RESPONSIBILITY]
```

## Change rules

- Trace the observed symptom to its earliest owned cause before editing.
- Keep the change proportional: patch, feature, or system change.
- Preserve unrelated work in a dirty worktree.
- Put credentials in environment variables or a secret manager.
- Document any new dependency, public API, configuration knob, or authority.
- Verify user-visible changes in the running product at declared viewports.
- Do not call a remote change published until its public content is observed.
- Register each accepted request with its source, owner, scope and acceptance
  in the outcome ledger before work. Preserve it across host switches.
- Append decisions and before/after changes; corrections supersede earlier
  decisions. Complete a request only against a current independent review.
- Bind source-control evidence to the canonical repository and candidate SHA.
  Re-check forge head, required checks and reviews before the existing merge
  gate; later commits invalidate earlier revision claims. Preserve recovery
  evidence with a corrective commit and verify the actual consumer afterward.

## Human-facing briefs

Use this format for substantial status reports, handoffs, and decision briefs.
Keep routine acknowledgments and simple results short.

1. **Bottom line:** One sentence naming the outcome, decision, or blocker.
2. **30-second overview:** What changed, why it matters, and what happens next.
   Include just enough context for a reader who did not follow the work.
3. **Key topics:** One line per topic, with its status or next step.
4. **Details:** Group under the same topic names. Nest evidence, caveats, and
   owner or deadline only where they help the reader verify or act.

Use plain English and define unfamiliar terms on first use. Each layer should
add information, not repeat an earlier layer. State whether an outcome is
confirmed, estimated, or still unknown. Preserve technical receipts, exact
error messages, and source links in the details where relevant. This changes
presentation only; proof, approval, and handoff gates still apply.

## Definition of done

[Name one user journey and the exact observable proof required for promotion.]
