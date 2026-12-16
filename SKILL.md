---
name: architech-engineering-workflow
description: Diagnose bugs, write regression tests, plan changes without editing, review a diff, refactor without changing behavior, or capture verified repository knowledge. Use when asked to fix, investigate, plan, test, review, refactor, or document lessons from a software task.
---
# ArchiTECH Engineering Workflow

Prove the problem, make the smallest change that addresses it, and verify the result the user actually cares about. Apply repository rules and tool permissions; this skill is not authorization to publish, install tools, touch production, or hand code to another service.

## Choose the mode from the user's words

| Mode | Proceed until |
| --- | --- |
| Diagnose only | Explain the observed failure, likely or confirmed cause, and missing evidence. No edits. |
| Plan or impact report | List proposed steps, paths and why, risks, test plan, and rollback where relevant. “Wait,” “no edits,” and “list files first” are hard stops. Do not write a plan file unless requested. |
| Fix or test-first fix | Reproduce, diagnose, patch and verify within the authorized scope. Do not pause merely because the workflow contains a planning step. |
| Review a diff | Findings only unless edits are explicitly requested. Inspect against the correct base; report severity, file/line, impact and evidence. |
| Behavior-preserving refactor | Establish the existing contract; make structural changes and prove the behavior stays the same. Report discovered bugs separately. |
| Capture a lesson | Draft durable, verified notes. Edit the repo's designated instructions only when asked and permitted. |

If modes are combined, the strictest applicable no-edit or approval boundary wins. A written plan in an authorized fix is not a new approval requirement. Read [examples and evaluation cases](references/evaluations.md) when the verification or scope is unclear.

## 1. Establish the baseline

Read applicable repo instructions, confirm the repo, branch, working-tree state and affected entry point. Preserve user changes. Define **observed behavior**, **expected behavior**, and a **check that distinguishes them**. Use the narrowest existing runner or integration path. Record known unrelated failures rather than silently fixing them.

Reproduce the reported behavior with a minimal local fixture, test, or documented manual steps. Prefer a regression test that fails for the reported symptom before changing implementation. A test failing because of missing setup, compilation, or wrong fixture does not count. If only production or inaccessible hardware can reproduce it, do not probe it or pretend the diagnosis is confirmed. Record the limitation and use the safest local evidence available.

## 2. Name the cause before the fix

State in three short lines: **Trigger**, **Mechanism**, **Evidence**. Separate root cause from symptom and label an unproven explanation as a hypothesis. Trace the failing path to the violated contract or invariant. For a straightforward authorized fix, continue after the diagnosis. For plan-only, stop after the report.

## 3. Patch with a bounded blast radius

Name the intended paths and why they need to change. Use the repository's existing patterns and tests. Fix the cause, not just the symptom, and avoid unrelated churn, new dependencies and surprise behavior changes. If a material scope change would be needed, explain why before expanding. For a refactor, preserve observable outputs, errors, side effects and public contracts; add characterization tests first if important coverage is weak.

## 4. Verify red → green and review the actual diff

Rerun the same regression check unchanged after the patch. Run the closest relevant suite, type/build checks or actual entry-point verification, as appropriate. Do not change the test to hide the failure. Record commands, outcomes and environmental gaps. Report a manual before/after separately from an automated regression; report mocks separately from live integration.

Read the complete diff as a skeptical maintainer. Ask: What breaks at the boundary? Is this compatibility or data-shape change intentional? Can the test fail for the wrong reason? What was removed or accidentally edited? Check errors, empty inputs and adjacent behavior where material. Fix verified in-scope findings and rerun affected checks. If reviewing only, do not fix them.

## 5. Hand off and preserve useful knowledge

Report cause, changed paths, before/after evidence, exact verification and what remains untested. For review, put findings first; if none, name the scope and coverage gaps. Never claim success based on a build alone, or imply a commit, deploy, review or test happened if it did not.

For repo learning, keep only verified, durable facts: exact test commands, architecture boundaries, invariants or recurring gotchas. Prefer the closest scoped instructions file the project already uses (for example AGENTS.md or CLAUDE.md). Avoid secrets, machine-specific paths, transient status and duplicate guidance. If not asked to edit instructions, suggest the note without writing it.

Optional tool-switch handoff: record repo/base ref, current diff and writer, verified cause, exact last command and result, next step and outstanding approvals. Recheck the checkout before a replacement agent writes. Never send project code to another provider or switch execution context without authorization.
