---
name: council
description: "Use when the user requests council or a council review. Get independent reviews from the newest GPT Sol and the newest Claude Opus, reconcile evidence-backed findings, and bound follow-up rounds."
---

# Council

Read [runtime compatibility](references/runtime.md). The panel has two members: the newest **OpenAI GPT Sol** and the newest **Anthropic Claude Opus** that the host can run. If the user names a version, use exactly that one. If the user asks for a single reviewer, use only that member under the same rules. This skill reviews; it does not authorize publishing or merging.

## Scope

State the goal, what is out of scope, the base SHA, the reviewed head and the check results. Fetch the base first and use one diff command for every round, including untracked files. Leave unrelated changes alone: if they do not separate cleanly by path, stop and ask. Fix known in-scope issues and run the covering checks before review. For a design question, give both reviewers the same requirements and constraints instead of a diff.

## Pick the models

In T3 call `orchestrator_capabilities` and choose the highest version listed for each family, using `search` when the short list omits some. Use the exact catalog ID, never a guessed one, and a high reasoning option. Another family from the same provider is not a substitute. If one member cannot run, report it and offer a single review; do not call that a complete council. Outside T3 use a harness that can run both, or report the limitation.

## Review

Start one read-only delegate per member in parallel with the same brief:

```
Review only. Do not edit, commit, push, comment on PRs, start subagents, or watch PRs.
Repo: <abs path>  Base: <sha>  Head: <sha>  Intent: <intent>  Out of scope: <scope>  Checks: <results>
See: git diff <base> [-- <paths>]; git status --short (read untracked files).
Read the surrounding code and callers. Find bugs, broken callers and mismatches with the intent.
Flag code, tests or guards the intent does not need. Skip style unless it hides a bug.
blocker = the intended case is wrong. should = a real bug callers will hit. nit = everything else.
Reply:
VERDICT: APPROVE or CHANGES
S1 [blocker|should|nit] <file>:<line> <claim and evidence>. Fix: <smallest fix> (keep ids stable)
```

Do not edit reviewed files while a review runs. Follow each delegate's returned instructions; do not poll.

## Reconcile

Check every finding and its severity against the code yourself.

- Real and in scope: make the smallest fix, and prove it with a focused test when the intent needs one.
- Wrong: say why, with evidence such as file and line, a test or output.
- Nit or out of scope: decline in one line and list it as a follow-up.

Keep a ledger of ids, severity, decisions and reviewed heads. Agreement between reviewers is not proof. If review is growing the diff, cut first.

## Rounds

Default to at most **three rounds** unless the user sets another budget. Start another only when a blocker or should is open, or behavior changed after approval. Send fresh reviews on the new head with the original brief, the ledger and the change since the last round, and ask for a check of open ids and changed code only. Stop early when both approve the current behavior and nothing substantiated remains.

If a finding is still disputed after two exchanges, or the budget ends, give both positions and let the user decide. A timeout, failed delegate or exhausted budget is not approval. Cancel delegates you no longer need.

## Report

Give the reviewed head, the actual models used, the round count, verdicts, accepted and declined findings with reasons, verification and remaining gaps. When updating a PR is authorized, put this in its description rather than a comment, and link the PR through the host. Otherwise report in the conversation.
