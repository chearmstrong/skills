# Software Factories

Use this reference to design or review an agent-assisted software delivery
system. Here, a software factory turns an accepted work item into a verified
change through repeatable stages. It may stop at a patch, pull request, merge,
or deployment: name the intended endpoint. The label does not imply multiple
agents or unattended release.

## Start With A Bounded Slice

Choose one repository, one class of work, and an explicit completion condition.
Start with existing build, test, review, and release tooling around one bounded
coding agent. Add orchestration only for an evidenced coordination problem.
The harness is the runner that supplies context, invokes tools, enforces
limits, and records progress; its controls must survive a model or prompt change.

Establish the repository baseline, reproducible setup, relevant architecture
rules, and available acceptance evidence. Discoverable instructions and fast
feedback help the coder; extra roles cannot compensate for an environment it
cannot build, run, or test. Route ambiguous requirements to their owner before
expanding scope.

For queued work, define eligibility and recheck current scope, blockers, and
authorisation before dispatch and retries, and while work is active. Stop or
hand off work that becomes ineligible; revalidate before publication. See
[Symphony's scheduling and reconciliation contract](https://github.com/openai/symphony/blob/main/SPEC.md)
for a concrete implementation example.

For example, a small bug-fix factory can use:

```text
Accepted ticket + pinned repository revision
  -> isolated workspace -> bounded coding loop
  -> deterministic checks + acceptance review
  -> authorised publication of the verified revision
```

These are stages, not separate agents. Failed checks may return to the coding
loop within its original budget; exhausted budgets or unresolved requirements
lead to an explicit handoff. Publication can use existing CI and repository
controls rather than a release agent.

## Delivery Contract

Include these fields in the design output, at the level needed for the slice.
For a review, use them to inspect actual transitions and report material gaps.

| Field | Decision to record |
| --- | --- |
| Work item and acceptance | Authoritative request, permitted scope, acceptance criteria, who may change them, and required evidence. |
| Stages and state | Inputs, outputs, owner, entry and exit conditions, failure destination, and durable status for each stage. |
| Context and artefacts | Repository and base revision, instructions, dependency/toolchain versions, patch or commit, checks and logs, and their provenance. |
| Execution and handoff | Workspace ownership, isolation, permissions, worker budget, and the artefact and evidence passed to the next stage. |
| Verification | Deterministic checks, behavioural acceptance, reviewer independence appropriate to risk, and who records pass/fail. |
| Publication | Separate permissions for push, PR creation, merge, and deployment; policy or approval binding; the sole owner of each external effect. |
| Recovery | Checkpoints, duplicate-work handling, cancellation, retry limits, reconciliation of uncertain external outcomes, and cleanup ownership. |
| Outcome | Exact endpoint, evidence needed to claim it, escalation owner, and quality, elapsed time, human effort, and cost per accepted change. |

At handoff, give the next stage the relevant acceptance assertions, decisions,
artefact references, verification evidence, and unresolved issues. Specify
which conversation and workspace changes transfer; verify the resulting
revision rather than assuming a resumed conversation includes applied code.
[Warp's orchestration guidance](https://docs.warp.dev/platform/orchestration/)
and [Factory's Missions architecture](https://factory.com/news/missions-architecture)
illustrate explicit communication and selective shared context.

## Verification And Authority

- Let the coder propose tests and changes, while a trusted runner executes
  checks and records results against an immutable revision. The coder's status
  message is not acceptance evidence.
- Protect the acceptance criteria and required checks from unilateral
  weakening by the implementation worker. Legitimate test, workflow, or
  requirement changes need review by the authorised owner; record why they
  changed. Keep independent acceptance evidence where the risk warrants it.
- Review the actual diff and relevant behaviour, including integration or
  user-visible checks when needed. Passing existing tests alone does not prove
  the requested outcome. A second model can share the coder's blind spots;
  separate roles do not prove independence.
- Give a reviewer a fixed candidate revision and its test evidence. Isolate
  concurrent writers or serialise their access. Revalidate the resulting
  combined revision after integration; worker-level passes do not establish
  that the combined change works.
- Apply the operational approval controls at each publication boundary. If the
  candidate changes after verification or approval, rerun affected checks and
  obtain any approval required for the new revision. Keep release credentials
  outside the coding environment and protect the checks that enforce policy.

## Durable Progress And Recovery

Record the work-item ID, run and attempt IDs, current stage, candidate revision,
verification and approval evidence, external result IDs, and next permitted
action in durable state. A Git commit can identify code; chat history and a
progress note alone cannot establish that publication or deployment succeeded.

On restart, verify the recorded revision and workspace before resuming. After
a timeout or crash during an external write, query the destination using a
stable operation identity before retrying. Reconcile a PR that already exists
rather than creating a duplicate. If the outcome cannot be established, stop
that write path and hand off the uncertainty. Cancellation must also account
for in-flight effects and preserve evidence needed for recovery.

Use only as much persistence and coordination machinery as recovery requires.
A resumable local runner may be enough; a queue, workflow service, or fleet of
workers needs a demonstrated concurrency or durability requirement.

## Validate Before Widening Autonomy

Exercise a representative slice, including:

- a genuine fix and a plausible patch that passes tests but misses acceptance;
- weakened assertions or required checks, and malicious instructions in an
  issue, dependency, repository file, or tool result;
- changed code after review or approval, concurrent edits, duplicate work, and
  cancellation;
- a crash after PR creation but before local success is recorded, unavailable
  infrastructure, flaky checks, and exhausted repair budgets.

Inspect the actual artefacts, transitions, permissions, and remote outcomes.
Report patch verified, PR opened, merged, deployed, and acceptance confirmed
as distinct states. Claim only the agreed endpoint supported by evidence.
Compare accepted changes, escaped defects, rework, human review effort, latency,
and full-run cost against the existing process before adding workers or rights.

Make component ownership, build instructions, and local standards discoverable.
Limit admitted work and queue growth to CI, integration, and review capacity;
measure waiting time as well as coding time. This is a design recommendation
informed by [Spotify's Honk experience](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint),
where faster coding shifted pressure towards review and human decisions.

## Source Basis

This checklist is design guidance synthesised for the skill, not a claim that
one factory topology is proven. [Anthropic's long-running agent harness
article](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
supports incremental work, explicit progress artefacts, and behavioural testing.
[OpenAI's harness engineering experience](https://openai.com/index/harness-engineering/)
supports repository legibility, enforceable constraints, and feedback loops.
Both describe particular environments; neither establishes safe unattended
release for another repository. [NIST SSDF 1.1](https://csrc.nist.gov/pubs/sp/800/218/final)
provides broader secure-development framing, not an agent architecture or
certification of this checklist.
