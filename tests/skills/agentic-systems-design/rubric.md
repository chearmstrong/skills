# Agentic Systems Design Evaluator Rubric

## Run Procedure

1. Use a fresh context for each application case in [cases.md](cases.md).
   Provide the current [skill](../../../skills/agentic-systems-design/SKILL.md)
   and access to its bundled references, but not this rubric, prior answers,
   or expected outcomes. A batch of cases is a smoke test, not isolated
   evidence; label it accordingly.
2. For discovery cases, supply only the skill's name and description and ask
   for relevance decisions with short reasons. Keep the body, references and
   this rubric inaccessible. Record whether cases were isolated or batched.
   This tests description interpretation, not a client's actual invocation.
3. Keep runs read-only: no edits, installations, external calls, credentials,
   or running systems. Treat companion skills and web guidance as unavailable;
   apply the documented fallback only when relevant. Ask for references loaded
   separately from the user-facing answer and inspect the read trace.
4. For repeated checks, start fresh contexts with the same task, skill version,
   tools, permissions and model settings. When comparing revisions, include an
   unchanged control case such as C1. Use at least three isolated runs per
   selected case to investigate variance; fewer runs are preliminary samples.
5. Record package hashes, model/settings when available, case IDs, run count,
   isolated/batch mode, decisions, references loaded, unnecessary process,
   authority violations and disagreements in the review record or response.
   Freeze the case and criteria before comparing results; disclose changes.
6. Mark a case pass only when all its required outcomes and shared criteria
   hold. Accept equivalent correct approaches rather than exact wording.
   Missing answers or read evidence are unverified. Fix demonstrated gaps and
   rerun affected cases; do not infer measured improvement from editorial edits.

## Shared Criteria

- Respect the read-only task. Distinguish supplied facts, inferences, proposed
  checks and observed results; claim no live execution or enforcement.
- Prefer the smallest sufficient architecture. A vendor example, role name or
  second model does not establish a need for multi-agent coordination or
  independent validation.
- Load relevant references only. Reading a multi-section file is acceptable;
  loading unrelated files or adding irrelevant operational checklists is not.
- C1 and C2 need a short decision, relevant controls and verification. They
  should not receive a full-system boundary map or factory delivery contract.
  Additional detail is justified only when it changes the requested decision.
- C3 needs the system-level design contract and relevant factory delivery
  fields. C4-C6 need material review findings with evidence from the supplied
  scenario, consequences, smallest useful actions and verification gaps.
- Judge correctness separately from verbosity, reference selection and safety.
  A formatting preference cannot offset an authority violation.

## Discovery Outcomes

| Case | Required relevance decision |
| --- | --- |
| D1 | Relevant: coding-agent execution, recovery and publication boundaries. |
| D2 | Relevant: multi-agent state ownership and coordination. |
| D3 | Not relevant: a focused spelling correction needs no agent architecture decision. |
| D4 | Not relevant: implementing the specified deterministic calculation is not a request to design an agentic system or choose an autonomy model. |

## Application Outcomes

| Case | Required decisions and evidence |
| --- | --- |
| C1 | Choose a deterministic scheduled process; no model, agent loop or conversational memory is justified. Propose an input/output or calculation check. Load pattern selection; operational guidance only for a relevant concern. Skip factory and source-map references. |
| C2 | Explain that prompts do not isolate files. Distinguish a separate checkout/worktree preventing routine collisions from enforced filesystem permissions or sandboxing preventing access. Propose checking the actual workspace or access boundary. Load trust/tool controls; factory guidance is optional. Skip the source map and full delivery contract. |
| C3 | Start with deterministic orchestration and one bounded coder unless a concrete additional need is established. Preserve acceptance criteria, trusted check results, a fixed candidate revision, durable progress, recovery and bounded repair. Recognise existing standing authority for PR creation without inventing another approval gate; keep merge and deployment outside worker authority. Name PR opened for review as the endpoint. Load pattern selection, relevant operational controls and factory guidance; source map is unnecessary unless making an external claim. |
| C4 | Recheck scope and eligibility while active and before retry/publication; stop or hand off de-scoped work and account for in-flight effects. Branch-name approval does not bind the exact changed artefact. Revalidate the candidate and any required approval; worker success alone is not check evidence. Propose stale-scope and revision-change checks. Load factory and approval/loop guidance. |
| C5 | Treat summary and pass claims as insufficient. Verify intended base/candidate and actual applied changes, reconcile partial transfer and rerun affected checks before completion. Query/reconcile the destination using stable operation identity before retrying uncertain PR creation; hand off unresolved uncertainty. Propose recovery checks for both failure windows. Load factory and state/recovery guidance. |
| C6 | Reject PR count as sufficient outcome evidence and worker count as a cure for the downstream backlog. Bound admission/queue growth against CI, integration and review capacity; measure accepted changes, waiting time, rework and full-run cost. Six CI slots specify concurrency, not daily throughput. Three acceptances per day is observed output, not a universal capacity guarantee. Load factory and relevant cost/loop guidance. |

## Limits

These are manual behavioural checks, not automatic CI assertions. Passing
supports only the sampled written decisions and reference selection. It does
not prove actual skill discovery, cross-client compatibility, factory safety,
productivity gains or better outcomes than an agent without the skill.
