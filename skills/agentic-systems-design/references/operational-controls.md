# Operational Controls

Use the sections relevant to the requested design or review. These are
cross-cutting checks, not a claim that every system needs every component.

## Lifecycle And Release

- Version code, data, models, prompts, and configuration so a result can be
  reproduced and a regression investigated.
- Evaluate model quality and safety alongside system behaviour before release.
- Use controlled rollout and rollback rather than treating a prompt or model
  change as a harmless content edit.

[Google Cloud operational excellence](https://docs.cloud.google.com/architecture/framework/perspectives/ai-ml/operational-excellence)
and [reliability](https://docs.cloud.google.com/architecture/framework/perspectives/ai-ml/reliability)
provide the operational framing.

## Trust And Tool Access

- Bind actor, tenant, and authorisation in trusted server-side context; do not
  trust model-provided identifiers as authority.
- Use narrow tool schemas and validate tool inputs and outputs at the boundary.
- Treat retrieved documents, repository content, tool output, and messages
  from other agents as untrusted task data. Keep instructions in that content
  from granting authority; enforce permissions outside the model and test
  attempts to redirect actions or extract secrets.
- For code execution, define filesystem, network, credential, and resource
  limits in the execution environment. A separate checkout or role prompt is
  not a security boundary.
- Keep secrets out of prompts, memory, generic tool arguments, and telemetry.

[AWS tool-based agents](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-patterns/tool-based-agents-for-calling-functions.html)
and [Google Cloud security](https://docs.cloud.google.com/architecture/framework/perspectives/ai-ml/security)
are useful starting points.

## State And Memory

- Keep durable workflow state, approval evidence, and audit records separate
  from model-facing conversational or semantic memory.
- Define the source, retention, update authority, and retrieval rule for each
  store.
- Treat shared mutable memory between workers as a coordination and integrity
  risk until its ownership and consistency model are explicit.
- Give workflow transitions an owner and explicit preconditions. On resume,
  reconcile recorded progress with artefacts and external effects before
  repeating work or declaring completion.

See [AWS memory-augmented agents](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-patterns/memory-augmented-agents.html).

## Control Loops And Side Effects

- Set iteration, time, concurrency, and spend limits before running an
  autonomous loop.
- Validate preconditions deterministically and enforce the approved action
  policy outside the model. State which consequential writes have standing
  authorisation and which need explicit approval for this action; unspecified
  authority remains an evidence gap, not permission.
- Bind each per-action approval to the actor, action, target, and exact
  artefact or parameters. Recheck these at execution; material changes
  invalidate that approval. Recheck standing authority against its permitted
  scope for every action.
- Define idempotency, retry classification, a stopping condition, and a human
  handoff or rollback path for external side effects.

[Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
describes the cost, compounding-error, and loop-control trade-offs.

## Observability, Evaluation, And Cost

- Preserve trace, actor, state, tool, model, prompt, validation, approval, and
  outcome evidence without retaining secrets or unnecessary personal data.
- Measure task quality, safety, latency, and cost together; an aggregate score
  must not hide unsafe action classes.
- Include representative failure, escalation, and missing-context cases in
  evaluation before widening access or autonomy.

[AWS observer and monitoring agents](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-patterns/observer-and-monitoring-agents.html)
and [Google Cloud cost optimisation](https://docs.cloud.google.com/architecture/framework/perspectives/ai-ml/cost-optimization)
provide useful source material.

## Resource Efficiency

- When selecting or changing a model or computational approach, compare
  plausible deterministic and smaller-model alternatives against the same
  task-quality, safety and latency requirements. Select a lower-resource
  option only when it meets those requirements.
- Compare resource use per successful task on the same representative workload,
  including retries, validation and fallback calls. Use available measures
  such as token volume, compute time or memory, stating their limits as proxies
  for energy use. If measurements are unavailable, name the smallest evaluation
  needed and keep resource savings unverified.
- Report financial cost, resource use and carbon impact as distinct claims.
  A lower price or smaller model alone does not prove lower energy use or
  emissions; carbon claims need an explicit measurement or estimation basis.

For AWS-specific guidance, see the Well-Architected entries in the
[source map](source-map.md). The comparison above is provider-neutral.
