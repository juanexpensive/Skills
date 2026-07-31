---
name: duo
description: Document a task and independently verify that a fresh agent can reproduce it. Use when a technical change, procedure, migration, investigation, handoff, or deliverable must be understandable and repeatable without relying on hidden chat context; trigger on requests for Duo, a replication test, verifiable documentation, or a documenter-and-replicator workflow.
---

# Duo

Use documentation as an acceptance test. One role creates an executable, self-contained account of the work; a separate, fresh-context role attempts the work using only that account. Do not represent a result as verified unless the replica succeeds.

## Choose the scope

Use Duo for consequential or repeatable work: deployments, migrations, non-obvious fixes, investigations, configuration, handoffs, and multi-step deliverables. Skip it for trivial, easily inspected edits unless the user explicitly requests Duo.

Set the acceptance criteria before starting. Include the deliverable, environment or prerequisites, exact success checks, and any allowed assumptions. Keep secrets out of all artifacts and redact sensitive values in commands and logs.

## Documenter pass

Perform the work or inspect the source material. Produce a reproduction guide that stands alone and contains:

- goal and final state;
- prerequisites, versions, permissions, and inputs;
- ordered actions, commands, and file paths;
- expected intermediate and final observations;
- validation commands or observable checks;
- limitations, known deviations, and rollback or recovery notes when relevant.

Write steps so that a capable but uninformed agent need not infer missing facts. Prefer concrete commands and expected outputs over references such as "configure it normally". Preserve raw evidence where useful, but summarize it for the guide.

## Independent replica

Use a different agent/thread with no inherited task history when the environment supports it. Give the replicator only:

1. the reproduction guide;
2. the explicitly declared source artifacts, inputs, and safe environment access;
3. the acceptance criteria.

Do not give it the documenter's hidden reasoning, prior chat, answer, or a list of suspected omissions. Do not let it ask the documenter for hints during the attempt. It may report a blockage with the failed step, exact observed result, and the smallest missing or ambiguous detail.

If separate agents are unavailable, emulate the boundary by starting a clean context and withholding all information except the guide and declared artifacts. Clearly label this as a simulated independent replica.

## Verdict and loop

Compare the replica outcome with the acceptance criteria.

- **Pass:** retain the guide and succinct evidence that the replica met each criterion.
- **Fail:** return the replicator's factual failure report to the documenter. Amend the guide, not merely the verbal explanation, then retry with a fresh replica context.

Default to at most two correction rounds. Stop earlier if the task is unsafe, requires user authority, or the remaining ambiguity depends on a user decision. Do not silently fill gaps with assumptions.

## Deliver

Return or save these three sections together:

1. **Reproduction guide** — the current self-contained instructions.
2. **Replica record** — independent/simulated status, environment, result, and evidence.
3. **Open items** — only unresolved prerequisites, deviations, or user decisions.

Keep the guide as the durable artifact. A successful Duo result means the work was reproduced, not just reviewed.
