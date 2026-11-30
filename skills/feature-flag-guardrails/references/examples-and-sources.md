# Examples and sources

## A new API response field

An optional field can ship independently once existing clients are shown to tolerate it. Use existing contract tests or representative client decoders, including strict decoders where they are supported. If a client rejects the field, preserve the original response for that client and resolve compatibility before exposing the new shape.

## A migration runs with the release flag off

A new feature is disabled at deploy time, but a startup migration renames a column that the previous version still reads. Treat mixed-version compatibility as a deployment requirement. Use a compatible migration sequence or defer the breaking step until the old version is no longer running and is no longer a rollback target. Check representative old and new reads and writes during the overlap, including any supported rollback. Turning the flag off cannot restore a renamed column.

## A pilot rollout

Deploy a verified build with existing behaviour preserved. Check the enabled path and targeting before enabling it for the pilot group. Use signals appropriate to the feature, such as errors or completion rates, to decide when to widen exposure. If the new path writes data or starts external work, check what recovery is needed after disabling it. Set the temporary flag's removal condition when planning the rollout, for example completion of rollout and the agreed observation period.

## Testing is queued

A team proposes a flag because acceptance testing for a new workflow is queued. Identify what the queued check covers. If it verifies an existing workflow or a side effect that runs during deployment, get that evidence before treating the build as deployable. Try a focused regression check in CI or a temporary environment. If the queued check covers only the new workflow, a verified flag-off build can deploy where project rules allow it. Keep the new workflow hidden until its acceptance checks pass.

## Flag evaluation fails

A release flag is off for general users, but the application defaults to showing the feature when evaluation times out. Reproduce the timeout and a missing flag, then verify that the application keeps the feature hidden from users outside the rollout. If the flag also restricts access, verify that the restriction holds when evaluation fails and that normal authorisation checks still apply.

## Source notes

- DORA recommends integrating small, releasable changes and describes adding compatible API work and using feature toggles while a larger feature is still being built. [Working in small batches](https://dora.dev/capabilities/working-in-small-batches/)
- DORA recommends testing throughout delivery and using fast automated checks for feedback. The skill applies this to repeated testing delays by identifying where feedback can happen earlier. [Test automation](https://dora.dev/capabilities/test-automation/)
- Pete Hodgson describes release, experiment, operational and permissioning toggles, recommends validating expected live and fallback configurations, and explains the cost of carrying flags. The skill applies these ideas by checking flag scope, rollout evidence and removal conditions. [Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)
- OpenFeature specifies a caller-supplied default on evaluation errors. That is one example of why the application should verify the effective behaviour when evaluation fails. Check the implementation in use for its actual defaults, caching and error handling. [OpenFeature — Flag Evaluation API](https://openfeature.dev/specification/sections/flag-evaluation/#requirement-1410)

The examples apply these principles to common engineering decisions. Set project-specific checks and rollout criteria using local evidence and requirements.
