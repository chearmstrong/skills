---
name: review-pr
description: Use when reviewing another person's pull request, stacked PRs, PR URL or number, or branch diff and the user wants a read-only review with line-anchored draft comments; do not use for self-review.
metadata:
  author: "chearmstrong"
  canonical-source: "https://github.com/chearmstrong/skills"
---

# Review PR

Explain what another author's changes do, then review them for material correctness, security, reliability, performance, and maintainability risks. Work read-only and report only evidence-backed findings worth the author's attention.

Argument hint: optional branch, PR number, or file scope.

Expected tools: shell access to `git` and `gh` where available.

## Boundaries

- Use this skill for a colleague's or external contributor's PR, PR URL or number, or branch.
- If authorship is unclear, ask whether this is a colleague review or self-review before proceeding.
- Do not use it for self-review, work the agent just implemented, CI diagnosis, review-comment handling, or a dedicated security review when a more specific workflow applies.
- Do not edit files, stage, commit, push, post comments, or resolve review threads.

## Establish the Review Scope

- Use explicitly requested base and head commits. For a PR URL or number, obtain its base and head from the hosting service; if they cannot be established, report the limit rather than substituting another comparison. For a branch review without a specified base, compare the branch with `origin/main`.
- Use the hosting service's read-only PR diff or existing refs. Check ref freshness against remote evidence; disclose when it cannot be established. If fresh refs are needed, obtain approval before a targeted fetch; do not prune refs as part of the review.
- Resolve the base and head to explicit commits. For a PR-style branch review, compare their merge base to the head (`git diff --stat BASE...HEAD`, `git diff --name-only BASE...HEAD`, and `git diff --unified=0 BASE...HEAD`). If the requested scope is a direct comparison of two snapshots, use `BASE HEAD` instead. Use the same endpoints for every diff; if they cannot be resolved, disclose the limit and use the hosting service's PR diff when available.
- Start with diff hunks. Use five targeted lookups per changed file as a starting budget; expand the context when needed to prove or disprove a concern.
- Treat a diff of **more than 400 lines** or **more than 20 files** as oversized. Use the workflow below rather than asking the user to narrow the scope solely because of size.

## Stacked PR Reviews

When asked to review a stack, or a PR whose safety depends on another layer, establish the intended merge plan before assessing readiness. Record each PR's current base and head, its own review diff, and whether the layers are expected to merge separately or as one combined change. Verify ancestry or construct a read-only combined comparison from the actual commits; stack position alone does not prove that the top head contains every layer. If the combined tree cannot be established, state that limit.

Review each requested layer against its own base, then inspect the combined result for contracts that cross layers: an API accepting work before its processor can handle it, migrations and configuration needed by another layer, shared authorization or data invariants, and deployment or rollback assumptions. Check the repository's actual deployment path when a finding depends on rollout order. Do not treat a defect in an intermediate state as a blocker when that state cannot ship under the agreed merge plan; do not assume a squash merge fixes a gap that remains in the combined tree.

Anchor actionable comments to changed lines in the layer that owns the fix. In the assessment, distinguish layer-specific findings, combined-result findings, and risks that depend on an unverified merge or deployment plan. If layers may merge separately, assess each independently deployable state as well as the final result.

For an oversized stack, apply the workflow below to each comparison that needs subdivision, then reconcile findings across layers. Keep reviewer endpoints consistent within each comparison.

## Oversized Review Workflow

1. Inventory the complete changed-file list and diff statistics against one explicit base and head for the comparison being reviewed.
2. Split the diff into **2-4 non-overlapping logical areas** when coherent boundaries exist. Prefer application behaviour, persistence, infrastructure, tests, or documentation. Keep one area when the change is genuinely inseparable; never create equal-sized but incoherent batches.
3. If the host supports subagents, assign one read-only reviewer to each area. Start each without parent conversation history when supported; inherit it if materially useful. Run independent areas in parallel when supported. Give every reviewer:
   - the same base and head for their assigned comparison;
   - an explicit list of files or diff paths;
   - the reasoning and gatekeeping criteria below;
   - relevant decisions and evidence needed for the review;
   - instructions to return only actionable, line-anchored findings with evidence, or state that there are none;
   - instructions not to edit, stage, commit, push, post comments, or expand its scope.
4. Subdivide an oversized area only where another coherent boundary exists. Keep tightly coupled changes together even when they remain above the numeric threshold.
5. The main agent owns cross-area analysis, including shared types, API contracts, migrations, configuration, and end-to-end coverage.
6. The main agent validates every candidate finding against the diff and necessary local context. Deduplicate overlaps and reject unsupported findings; reviewer agreement is not proof.
7. Consolidate the validated results into the output contract below. Its limits apply to the combined review, not to each reviewer.

If delegation is unavailable, review the coherent areas sequentially, then perform the same cross-area analysis and consolidation. State any areas that could not be reviewed and the resulting coverage limit.

## Review Reasoning

Before drafting a comment, establish all four points:

1. **Cause:** The changed code introduces the issue, makes it worse, or newly depends on it.
2. **Reachability:** A current input, state, actor, or execution path can trigger it.
3. **Impact:** The consequence is material enough for the author to act on.
4. **Action:** A specific clarification or smallest safe change can resolve it.

If evidence is missing, ask for that evidence or record a bounded risk instead of asserting a defect.

| Concern | Draft a comment when | Withhold it when |
| --- | --- | --- |
| Correctness or reliability | The diff supports a concrete failing path, including retry, timeout, error-handling, data-loss, or compatibility behaviour. | The state is impossible, unchanged, or merely conceivable. |
| Security | The trust boundary, reachable actor, and impact are identifiable. | It is generic hardening without a plausible path. |
| Performance or cost | The changed path is hot, unbounded, or materially more expensive. | The cost is theoretical, negligible, or outside the changed path. |
| Tests | Changed public behaviour lacks coverage and that gap materially reduces confidence. | Existing behavioural tests cover it, or the proposed test would lock in implementation detail. |
| Maintainability | The change violates a visible local convention, hides an invariant, or creates risky coupling. | It is a naming, formatting, or personal-style preference. |

Comment on changed lines unless unchanged context is essential evidence. If the safe fix is larger than the PR's apparent intent, ask whether it should become follow-up work. Put non-blocking observations in **RISKS** or **NICE TO HAVE**.

## Anti-Patterns

Never:

- Leave comments to demonstrate review thoroughness; low-signal comments hide material findings.
- Turn a proven defect into a vague discovery question; question framing should invite a response, not obscure the evidence.
- Flag a hypothetical future failure; the author needs a reachable present-day path or a clearly bounded risk.
- Flag unchanged code unless the diff newly depends on it; otherwise the review expands beyond the author's change.
- Require tests of private implementation details; they make harmless refactoring unnecessarily expensive.
- Request a broad abstraction for isolated duplication; the redesign risk can exceed the local benefit.
- Hide a blocker under **NICE TO HAVE**; severity should reflect impact rather than tone.

## Output Contract

Return Markdown only:

- **PR SUMMARY** — always start with a concise, plain-English explanation of what the PR does, including when there are no findings. Cover the problem or purpose, the main behaviour changes (before and after where useful), and how the key parts fit together. Scale the detail to the change; avoid a file-by-file inventory. Ground the explanation in the diff and relevant code, distinguish the author's stated intent from verified behaviour, and say when the purpose is unclear.
- **REVIEW ASSESSMENT** — a short overall assessment of readiness to merge, deploy or enable under the agreed delivery plan, including what was checked and any verification or coverage limits. Keep review findings here and in the sections below so the PR summary remains focused on understanding the change.
- **DRAFT PR COMMENTS (maximum 5)** — ordered by severity and framed as questions without weakening known evidence. Each contains:
  - **File:** `path/to/file.ext:line`
  - **Question:** the requested clarification or change
  - **Context:** the reachable failing path and supporting evidence
  - **Impact:** the material consequence
  - **Readiness:** which of merge, deployment or enablement the finding blocks, or why it is a non-blocking follow-up. Give a brief reason grounded in the agreed delivery plan; state when missing evidence prevents a decision.
  - **Suggestion:** optional smallest safe change
- **RISKS (maximum 3)** — important uncertainties or cross-cutting concerns that do not meet the comment gate.
- **NICE TO HAVE** — optional, explicitly non-blocking follow-up improvements.

If there are no actionable comments, say so clearly rather than filling the output quota.

## Example Comment

```markdown
**File:** `src/workers/create-run.ts:48`

**Question:** Could we make this write idempotent before merging?

**Context:** This queue can redeliver a message, while the changed handler generates a new ID and performs an unconditional create on every attempt.

**Impact:** A retry can create duplicate runs and trigger the downstream work twice.

**Readiness:** Blocks merge: the changed handler is active on deployment, so ordinary redelivery can create duplicates.

**Suggestion:** Could the event ID become the record key with a conditional create, or can we point to an upstream deduplication guarantee?
```
