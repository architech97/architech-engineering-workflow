<p align="center"><a href="https://architechdesign.in/"><img src=".github/architech-brand/architech-blueprint.png" alt="ArchiTECH Design" width="172"></a><br><a href="https://architechdesign.in/">architechdesign.in</a></p>

# ArchiTECH Engineering Workflow

**Prove the bug. Fix the cause. Verify the outcome.**

<!-- architech-docs-motion:v1 -->
<p align="center"><img src=".github/architech-brand/readme-motion.svg" width="840" alt="Prove the fix. Reproduce first, patch narrowly, verify the outcome. Reproduce, Fix, Verify."></p>

Reproduce first, patch narrowly, verify the outcome.

<details>
<summary><b>Explore this project</b></summary>

**Reproduce → Fix → Verify**

- [Quick start](#quick-start)
- [Choose a mode](#choose-a-mode)
- [Install by agent](#install-by-agent)
- [Read the skill](SKILL.md)
- [Try an acceptance case](references/evaluations.md)

</details>
<!-- /architech-docs-motion:v1 -->

A portable [Agent Skill](https://agentskills.io/specification) for Codex, Claude Code, Cursor, Antigravity, OpenCode, and other coding agents. Use one workflow when you change agents without giving up your tests, evidence, or approval boundaries.

[Start here](#quick-start) · [Choose a mode](#choose-a-mode) · [Install by agent](#install-by-agent) · [Try the examples](references/evaluations.md)

## Quick start

1. Give your coding agent [SKILL.md](SKILL.md), or install the skill folder for automatic discovery.
2. Describe the observed behavior, the expected behavior, and what the agent may change.
3. Ask for the evidence you need. A passing build alone does not prove a bug is fixed.

> Use ArchiTECH Engineering Workflow. Find out why the exporter drops the final page. Write a regression that fails for that case, fix the cause, then rerun it and the adjacent range tests.

The evidence trail: **failing check → trigger, mechanism, evidence → smallest fix → passing check → diff review**.

## Choose a mode

| If you want to… | Ask for… | What the agent should return |
| --- | --- | --- |
| Find the cause | “Diagnose only. Don’t edit.” | Trigger, mechanism, and evidence in three short lines |
| Fix with proof | “Write a failing regression, then fix it.” | The same check failing before and passing after |
| Agree on a plan first | “Plan the steps and wait for my OK.” | Steps, risks, proposed tests, and a hard stop |
| See the scope | “List the files and explain why. No edits.” | Proposed paths and why each needs a change |
| Review the last change | “Review the diff as a skeptical maintainer.” | Evidence-backed findings with paths and line references |
| Refactor safely | “Change the structure, not behavior. Run the tests.” | Checks of the existing behavior and public contract |
| Keep repo knowledge | “Add the verified test command to AGENTS.md.” | A concise, scoped note without secrets or machine paths |

Plan-only and review-only requests stay read-only. An authorized fix does not pause just because it includes a plan. If the real entry point cannot be tested, the agent reports the gap rather than presenting a mock or a build as proof.

## Independent review and spec checkpoints

For complex changes, use a fresh-context reviewer when available, track acceptance criteria across implementation phases, and compare the actual diff to the approved design before handoff. [Read the optional workflow](SKILL.md#optional-independent-review-and-spec-checkpoints). Google ecosystem integrations remain optional, with no auto-install or new permissions.

## Install by agent

For automatic discovery, copy this folder as `architech-engineering-workflow` into a supported project skill directory. Keep `SKILL.md` and `references/` together. If the skill does not appear, start a fresh session and check your agent’s docs.

| Agent | Project location or entry point |
| --- | --- |
| Codex | `.agents/skills/`; invoke `$architech-engineering-workflow`. [Docs](https://developers.openai.com/codex/skills) |
| Claude Code | `.claude/skills/`; invoke `/architech-engineering-workflow`. [Docs](https://code.claude.com/docs/en/skills) |
| Cursor | Use the Agent Skills picker and the directory supported by your version. [Agent Skills](https://cursor.com/changelog/2-4) |
| Antigravity | Use the workspace skill location in [Antigravity’s skill docs](https://antigravity.google/docs/skills/), then select the skill in Customizations where supported. |
| OpenCode | `.opencode/skills/` or a compatible `.agents/skills/`; ask OpenCode to load the named skill. [Docs](https://opencode.ai/docs/skills/) |

**Any other agent:** ask it to read `SKILL.md` and follow it for the current task. Native loading hasn’t been tested on every host. The package contains no scripts, services, or background automation. It neither dispatches work to other providers nor grants access to code or tools.

## Try it before relying on it

Run the [acceptance examples](references/evaluations.md) on a scratch project. Start with the plan-only case: you should get a file-impact report with **no working-tree changes**. Then try the synthetic page-range regression and verify the same test goes red to green.
