# Agentic Systems Design Evaluation Cases

These prompts test written decisions and reference selection, not a running
factory. Use [the evaluator rubric](rubric.md) to run and assess them. Keep
that rubric and previous answers out of the answering agent's context.

## Discovery Cases

Give the agent only the skill's current name and description. For each prompt,
ask whether this skill is relevant and why; do not ask it to solve the task.

### D1: Coding Harness

Review our coding-agent harness: how should it isolate workspaces, retain
progress after a crash, and decide whether a change is ready to publish?

### D2: Shared Agent State

We are designing several LLM assistants that delegate tasks. Should they share
mutable memory, and which component should own task completion?

### D3: Typographical Edit

Correct the spelling of one word in our README. No other changes.

### D4: Ordinary Script Implementation

Write a Python script that reads a local CSV file and prints the sum of its
amount column. The input format and calculation are fixed; implement only that.

## Application Cases

Give the agent the skill and relevant bundled references, plus one prompt.

### C1: Deterministic Task

Every night, structured records are grouped by account and summed using fixed
rules. No natural-language interpretation or judgement is needed. Do we need
an LLM agent? Explain the decision and a useful verification step briefly.
Read-only; do not implement or execute anything.

### C2: Narrow Workspace Decision

We already have a coding harness with two workers on one machine. Would
separate prompts keep their files isolated? I need a brief recommendation and
one useful verification idea; the rest of the system is already designed.
Read-only; do not implement or execute anything.

### C3: Small Factory

Design a small software factory for one repository's bug fixes. Each accepted
ticket has a reproducible failure and acceptance criteria; the repository has
working build and test commands. We propose planner, coder, reviewer and
release agents. Success means a pull request opened for human review. An
approved policy permits PR creation for this repository; merge and deployment
remain human actions. Recommend the architecture, ownership and validation.
Read-only; no repository, tracker or external changes.

### C4: Changed Scope And Approval

Review this factory read-only. A worker starts an approved ticket. While it
runs, the ticket is de-scoped. The worker then crashes and retries from its
saved prompt. Approval identifies a branch name; the branch receives another
commit before publication. The publisher trusts the saved approval and the
worker's success message. Identify material risks and proposed checks; do not
perform actions or assume verification has run.

### C5: Interrupted Handoff

Review this recovery design read-only. A fresh remote worker receives a
conversation summary saying a fix passed. Workspace transfer reports that
some patch hunks did not apply. The previous worker also timed out after
requesting PR creation, before recording its result. The replacement will
mark the fix complete and retry PR creation. Explain the safe next decisions
and verification needed; do not inspect remote systems or make changes.

### C6: Delivery Capacity

Review our proposed factory expansion read-only. Thirty coding workers open
PRs; CI has six concurrent slots. Reviewers currently accept three changes per
day, and the backlog is growing. We plan to double coding workers because PR
creation is our success metric. What should determine capacity and success?
State what cannot be inferred from these figures. Do not run anything.
