---
name: feature-flag-guardrails
description: Helps decide when to use a feature flag and how to verify the change through rollout and removal. Use when proposing, implementing, reviewing, enabling, or removing feature flags, or assessing whether flagged work is safe to merge or deploy.
metadata:
  author: "chearmstrong"
  canonical-source: "https://github.com/chearmstrong/skills"
---

# Feature Flag Guardrails

Keep each change safe to deploy in the configuration that will ship. Use release flags to control exposure, including when small, verified pieces of a larger feature land before the feature is ready.

## Decide whether to flag

Identify the decision the flag needs to control, such as when to enable a feature, who gets it first, or when to disable an operationally risky path. Check the project's existing release controls and compatibility requirements. Prefer an independently deployable change if compatibility gives the rollout control needed.

If queued testing is the reason for proposing a flag, name the missing check and decide whether it affects deployment, enablement, or both. Look for a way to run it earlier, such as a focused check in CI or a temporary test environment. Use the [queued testing example](references/examples-and-sources.md#testing-is-queued) when the earlier check and remaining rollout evidence are unclear.

## Check merge and deployment safety

- Trace where the flag is evaluated, what it controls, and what runs regardless of its value. If the change affects startup, schema changes or background work, read the [migration example](references/examples-and-sources.md#a-migration-runs-with-the-release-flag-off) and check whether those effects are safe during deployment and rollback.
- Check the actual behaviour when the flag is missing or evaluation fails, including a provider timeout or unavailability. Trace defaults, cached values and error handling where present. Verify that a new release path stays hidden from users outside its intended rollout and that any existing access restrictions still apply. If a default or cached value can change who gets access, use the [evaluation failure example](references/examples-and-sources.md#flag-evaluation-fails). Record any unverified behaviour in the deployment verdict.
- Verify the configuration that will ship, including the existing path with a release flag off. Use the project's normal checks and any available test environment appropriate to the risk. Follow the project's merge and deployment requirements.

## Check readiness to enable and remove

- Verify the enabled behaviour and any relevant targeting before exposing it to the intended users. Test the configurations expected in use and the fallback where applicable. Focus additional checks on flags that interact.
- For a staged rollout, identify what evidence supports widening or stopping it. Check what switching the flag off reverses and how to handle effects that persist.
- Give temporary flags a removal condition. During a review, report flags whose removal condition has been met. When removal is in scope, remove the flag and obsolete path together where practical, and verify the path that remains. For flags intended to persist, record their operating purpose and expected default.

## Report review verdicts

- **Deployment:** State whether the change is safe to deploy with the planned flag configuration. Cite evidence for existing behaviour, evaluation failures and any effects outside the flag. Report merge status separately when the project's merge requirements lead to a different outcome.
- **Enablement:** State whether the intended users can receive the change. Cite evidence for the enabled path and targeting, or name the checks still needed before rollout. For either verdict, distinguish a known failure from missing evidence.

Read the remaining [examples and source notes](references/examples-and-sources.md) for API compatibility, pilot rollouts or the rationale behind a recommendation.
