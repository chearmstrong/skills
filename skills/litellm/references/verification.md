# Troubleshooting and verification

Collect bounded, redacted evidence: image/version, config digest, route, request
ID, model alias, HTTP status, elapsed time, task exit reason and dependency state.
Start with the smallest failing synthetic request. Preserve the original error
before changing configuration. Error names are clues; verify whether the failure
occurred in the client, edge, proxy, credential chain or provider.

## Follow the failing boundary

| Symptom | First checks | Verification after a fix |
| --- | --- | --- |
| Container exits before listening | Architecture, entrypoint/flags, extension imports, config file, env references, writable paths, schema step | Start the exact image/config and inspect exit/startup evidence |
| Probe works, inference fails | Calling key's aliases/permissions, provider route, credential resolution, Bedrock model/profile/region | Restricted-key request reaches the intended provider |
| Config edit has no effect | Delivered artefact/digest, restart/reload behaviour, DB overlays | Inspect resolved settings and exercise the changed behaviour |
| Requests stop during streaming | Actual API/events, edge buffering, idle gaps, client/gateway timeout, task termination | Full stream, cancellation and rolling-deploy tests |
| Throttling persists | Provider quota, shared limits, cooldowns, retries at each layer | Bounded burst test and measured recovery |
| Spend missing or budgets bypassed | Key identity/role, user/team linkage, accounting buffer, dependency errors | Reconcile requests/spend; rejected requests at the applicable limit |
| Telemetry absent or includes content | Callback activation, protocol/endpoint, exporter deps, capture switches | Inspect exported synthetic traces and failure handling |

Use [health contracts](https://docs.litellm.ai/docs/proxy/health),
[exception mapping](https://docs.litellm.ai/docs/exception_mapping), and
[debugging guidance](https://docs.litellm.ai/docs/proxy/debugging).
Check the selected image has any executable used in an ECS container health
command; do not assume `curl` is installed. Avoid provider-calling health checks
as high-frequency liveness probes.

## Match the claim to its evidence

| Claim | Required evidence |
| --- | --- |
| Config/IaC is structurally valid | Relevant schema, build, assertions and synth checks |
| Process is alive | Proxy liveness probe on the actual container port |
| Configured dependencies are ready | Readiness plus explicit DB/Redis checks needed by this deployment |
| Inference works | Representative synthetic request, expected provider route and completed response |
| Coding client works | Client-specific streaming, continuation and tool round trip |
| Model access is enforced | Allowed request and denied model/key/identity cases |
| Budgets are enforced | Restricted identity reaches limit and subsequent requests are rejected; concurrency and failure cases tested |
| Spend is durable | Restart/outage recovery, reconciliation and duplicate/missing-record checks |
| Upgrade is safe for the tested scope | Migration, overlapping-version, streaming/draining and rollback rehearsal |

Current readiness can report success with no database configured; read the
payload and confirm required persistence exists. Neither readiness nor a
populated `/key/info` is an enforcement test. Never claim runtime verification
from documentation, mock tests or a successful CDK synth.

## Verify a prompt-caching pilot

Use the selected release's [prompt-caching guidance](https://docs.litellm.ai/docs/tutorials/prompt_caching)
and matching source to check the actual provider route, model, client API,
supported settings and cache eligibility. Separate provider prompt caching from
LiteLLM response caching; their controls and measurements differ.

1. **Establish the serving configuration.** Trace the setting to the process
   handling inference, including file/env/DB precedence and reload behaviour.
   In a split deployment, the management UI may describe its own backend's
   settings rather than the gateway's. If direct runtime inspection is
   unavailable, state what delivered configuration and observed behaviour
   establish, and leave effective settings unverified where necessary.
2. **Identify who adds cache markers.** Inspect synthetic client requests and
   the pinned gateway's handling of existing markers and injection points.
   A client may already add them; cache hits alone cannot attribute a benefit
   to gateway injection. Keep client behaviour fixed in the comparison and
   include an unmarked synthetic request when testing gateway injection itself.
3. **Bound exposure and measurement.** Record the authorised environment,
   configuration change, request/token/spend limits and rollback. A restricted
   test key bounds measurement; it does not isolate a gateway-wide setting or
   prove provider-cache isolation. Check the upstream credential/cache scope.
4. **Compare matched off/on runs.** Hold the route, client version, task,
   prompt prefix and cache lifetime constant. Account for minimum prefix size,
   cold writes, warm reads, expiry and cache state carried between runs. Check
   streaming, tool calls and task completion as well as latency and whole-session
   cost; record retries and fallbacks. Verify configuration rollback separately
   from provider cache expiry.
5. **Report attributable evidence.** Correlate request IDs, configuration state,
   cache write/read tokens and usage for each run. Treat missing usage as
   unknown. Include cache-write charges and label pricing-based estimates,
   dashboard totals and provider billing separately. An aggregate savings chart
   or one cache hit does not establish incremental savings from this change.

Report the tested release, route and scope, observed outcome, rollback result
and remaining uncertainty. Recheck behaviour in each target environment before
extending a local or dev finding to it.

## Check spend-reporting claims

Before designing a spend rollup, state the required time buckets, dimensions
(such as user, team and model), refresh interval and acceptable accounting
delay. For the selected LiteLLM release, inspect the endpoint's response,
pagination, filtering and retention against matching source or documentation;
then verify completeness and late-arriving or corrected spend with sample data.
Current [spend-tracking guidance](https://docs.litellm.ai/docs/proxy/cost_tracking)
describes daily activity and paginated individual spend logs, but their shape
and behaviour must be checked against the deployed version.

- A daily cumulative total refreshed every hour is still daily data. It can
  show the latest daily total, not exact hourly spend. Exact hourly reporting
  needs spend recorded at event time with a usable timestamp and complete
  coverage; differences between snapshots can include late or corrected data.
- Separate the number of aggregate rows from physical writes or transactions.
  Two model buckets imply two logical totals, but batching and upserts decide
  how many database operations occur. Measure that in the intended worker.
- Attribute spend using the identity and hierarchy valid when it occurred.
  Current team ownership cannot prove historical team spend. If the chosen
  aggregate lacks a required dimension, use an appropriate detailed source or
  explicitly leave that attribution unresolved.
- Make repeated polls idempotent and reconcile their totals with the source.
  Check page boundaries, delayed records, corrections and retention before
  treating the rollup as complete or as a billing ledger.

## Prove rate limits at the claimed scope

Record the exact image/version, edition, effective key/user/team/model limits,
Redis coordination settings, route and environment. Current LiteLLM
[rate-limit documentation](https://docs.litellm.ai/docs/proxy/rate_limits)
describes RPM and TPM limits at several identity scopes. It describes
`max_parallel_requests` enforcement at key scope; some other scopes accept
the field without enforcing it. Check the selected release and measure the
deployed behaviour before claiming a shared ceiling. Use a restricted virtual
key with fresh counters, synthetic traffic and known retries; the master key
does not exercise an unset key limit.

For multi-instance limits, test the Redis outage policy as well as normal
coordination. Current docs describe a default fallback to per-worker counters
when Redis is unreachable. From v1.105.0,
`fail_closed_rate_limit_enforcement` can reject limited requests with `503`
when Redis cannot verify counters. It does not affect requests without a limit,
has no effect without Redis, and is ignored by the legacy limiter. Verify these
boundaries in the selected release and deployment. A rate limit is not a hard
spend ceiling.

| Claim | Minimum proof | Boundary |
| --- | --- | --- |
| Limit is configured | Inspect the effective settings for the exact key, user, team or model and the delivered image/configuration | Configuration alone does not prove rejection |
| Key RPM or TPM works locally | In the exact image, exceed one limit with a controlled burst; capture successes, a gateway `429` with `rate_limit_type` of `requests` or `tokens`, then recovery after reset | Proves only that key, route and local runtime; test RPM and TPM separately |
| User or team limit is shared | Use distinct keys linked to the same user or team and show their combined traffic reaches that identity's limit | One key reaching its own limit proves nothing about the shared scope |
| Key concurrency is enforced | Hold the allowed number of requests in flight, then check the next request's rejection and subsequent recovery | Repeat through separate replicas before claiming a cluster-wide ceiling |
| Limit is shared across replicas | Send requests deliberately through each instance using the same restricted identity and Redis; observe the combined limit, reset and measured overshoot | Test the Redis-unavailable policy separately; one proxy's result is insufficient |
| Limit works in an environment | Repeat the relevant restricted-key test through that environment's public route and correlate edge and gateway evidence | Local proof does not establish dev or production behaviour |

Use the [error reference](https://docs.litellm.ai/docs/proxy/error_reference)
to distinguish a gateway limiter `429` from provider throttling. An edge `403`
or an authentication rejection occurs before a rate-limit check and cannot
prove whether the limiter works. For an explicitly zero-priced model, budget
checks can be skipped; verify its RPM/TPM or concurrency controls separately.
Zero recorded LiteLLM cost does not establish zero provider cost. Confirm the
zero-price and rate-limit behaviour in the selected release before relying on
it as an admission control.
