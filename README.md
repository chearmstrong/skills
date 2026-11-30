# Agent Skills

[![skills.sh](https://skills.sh/b/chearmstrong/skills)](https://skills.sh/chearmstrong/skills)

Portable personal coding-agent skills shared from `~/.agents`.

These skills are maintained as normal skill directories and can be installed,
copied, or symlinked into compatible agent skill folders.

## Recommended Install

```bash
npx skills add chearmstrong/skills
```

This installs the skills as normal user-level skills, which is the most
predictable setup for Codex Desktop and CLI users.

To install one selected skill:

```bash
npx skills add chearmstrong/skills --skill review-pr
```

## Repository Contents

- Individual portable skills under `skills/`.
- A Claude plugin bundle and marketplace at the repository root, described by
  `.claude-plugin/`.
- A GitHub Copilot agent plugin bundle and marketplace, described by
  `.github/plugin/`.

Use `npx skills add chearmstrong/skills` for the default direct install. Plugin
bundles remain secondary routes for agent surfaces that already support them.

Codex plugin/marketplace support has been removed for now because direct skill
installation is simpler and more predictable across Codex Desktop and CLI. The
skills themselves remain portable and can still be installed manually or via
`npx skills add`.

| Goal                 | Agents                                    | Method                                                                          |
| -------------------- | ----------------------------------------- | ------------------------------------------------------------------------------- |
| Use the whole bundle | Codex, Claude Code, Copilot CLI, OpenCode | Install through `skills.sh` with `npx skills add chearmstrong/skills`.          |
| Use selected skills  | Codex, Claude Code, Copilot CLI, OpenCode | Install through `skills.sh` with `npx skills add chearmstrong/skills --skill review-pr`. |
| Use plugin bundle    | Claude Code                               | Add this checkout as a Claude marketplace, then install `chearmstrong-skills`.  |
| Use plugin bundle    | GitHub Copilot CLI, VS Code Insiders      | Add this checkout as a Copilot marketplace, then install `chearmstrong-skills`. |
| Use selected skills  | Codex, Claude Code, Copilot CLI, OpenCode | Symlink or copy individual directories from `skills/`.                          |

## Skills

<!-- skills-table:start -->

### Review and code quality

| Skill | Description |
| --- | --- |
| [`bug-hunting`](skills/bug-hunting)                                   | Use when asked to find bugs, audit an existing repository or scoped path, review a branch or pull request for correctness, investigate a suspected defect, or assess security/data-integrity risks without making speculative findings.                                                                                                                                                                                                                             |
| [`design-plan-review`](skills/design-plan-review) | Use when a user wants independent Architect and Senior Engineer reviews of a proposed software design and implementation plan before implementation, including gaps, incorrect assumptions, feasibility and unnecessary complexity. For reviewing delivered code, use an implementation review instead. |
| [`feature-flag-guardrails`](skills/feature-flag-guardrails) | Helps decide when to use a feature flag and how to verify the change through rollout and removal. Use when proposing, implementing, reviewing, enabling, or removing feature flags, or assessing whether flagged work is safe to merge or deploy. |
| [`implementation-reassessment`](skills/implementation-reassessment) | Use when an implemented feature, branch or PR needs its decisions and assumptions revisited, its complexity challenged, or its actual behaviour checked against the user's expectations after implementation. |
| [`improve-codebase-maintainability`](skills/improve-codebase-maintainability) | Review a codebase for practical maintainability improvements: overly complex code, duplicated logic, large files, weak abstractions, unclear naming, poor locality, and refactoring opportunities. Use when the user wants to improve code quality without changing behaviour.                                                                                                                                                                                         |
| [`manual-review-comment-export`](skills/manual-review-comment-export)       | Use only when the user explicitly invokes this manual skill or asks for review feedback exported in the `- path:line` plus quoted-comment format for the review-comments skill. Do not use for ordinary code review, PR review, self-review, or completion checks unless this exact manual export format is requested.                                                                                                                                                 |
| [`review-comments`](skills/review-comments)                                 | Address PR or code review comments. Use when given review comments to verify before fixing, research best practices with available documentation tools or official sources, and document whether each comment was valid, partially valid, or invalid.                                                                                                                                                                                                                  |
| [`review-pr`](skills/review-pr)                                             | Review a colleague's pull request or branch diff read-only. Use only when the user is reviewing someone else's PR, a PR URL/number, or another author's branch, and wants draft review comments without editing code.                                                                                                                                                                                                                                                  |
| [`simplicity-review`](skills/simplicity-review) | Use when a user requests a simplicity review, asks whether an implementation is over-engineered, or wants independent Architect and Senior Engineer reviews of a completed change, branch, PR or stacked implementation. |
| [`skill-review`](skills/skill-review) | Use when reviewing an Agent Skill or SKILL.md package for quality, discoverability, instruction clarity, portability, or evidence of effectiveness, including comparisons between skill revisions. |
| [`test-writing-coverage`](skills/test-writing-coverage) | Use when writing or reviewing automated tests, adding regression coverage, simplifying duplicated test setup or fixtures, investigating flaky tests, assessing redundant or low-value tests, or checking testing best practice across unit, integration, contract and end-to-end suites. |

### Planning and architecture

| Skill | Description |
| --- | --- |
| [`agentic-systems-design`](skills/agentic-systems-design)                 | Use when designing or reviewing an LLM-based agentic system, agent workflow, autonomy model, deterministic flow, single-agent system, multi-agent system, or agent architecture. Helps select the lowest sufficient autonomy, map reasoning, orchestration, tool, state, memory, identity, approval, observability, evaluation, and cost boundaries, and produce evidence-backed designs or review findings. |
| [`architecture-compliance-check`](skills/architecture-compliance-check)       | Verify architecture and implementation against documented patterns, project rules, and authoritative evidence. Use when reviewing code, architecture spikes, reusable assets, delegated-workflow boundaries, or design documents; separates verified facts from proposals and checks contracts, assumptions, and cross-document consistency.                                                                                                                   |
| [`execute-plan-with-gates`](skills/execute-plan-with-gates)                 | Use only when the user explicitly asks to execute an implementation plan with gated or ungated phase controls, including whether to pause between phases, ask before commits, and ask before moving to the next phase. Do not use for generic plan execution unless the user mentions gates, gated mode, ungated mode, approvals, phase checkpoints, or commit permission.                                                                                             |
| [`governance-eval-designer`](skills/governance-eval-designer)               | Use when designing or reviewing the checks, evaluations, approval rules and rollout controls needed to operate an AI workflow safely. Covers launch readiness, increased agent autonomy, audit records, decision traces, structured-output validation and evaluation plans for assistants, agents and automations, grounded in project evidence.                                                                                                  |
| [`tool-vs-mcp-boundary-review`](skills/tool-vs-mcp-boundary-review)         | Use when deciding whether an AI assistant capability should be an inline helper, an agent-callable tool, a separate MCP-style server or tool boundary, or blocked from v1 because of trust, permissions, audit, ownership, blast radius, sensitive data, side effects, cost, or reuse concerns.                                                                                                             |

### GitHub and delivery

| Skill | Description |
| --- | --- |
| [`commit-message`](skills/commit-message)                                 | Generate a Conventional Commits message from uncommitted changes. Use when the user asks for a commit message, conventional commit, or summary of staged and unstaged changes without committing.                                                                                                                                                                                                                                                                      |
| [`gh-address-copilot-comments`](skills/gh-address-copilot-comments)         | Inspect, fix, and resolve GitHub Copilot automated pull request review comments. Use when the user asks to check, triage, fix, reply to, address, or resolve Copilot PR review comments, especially unresolved inline review threads that require GitHub GraphQL via the GitHub CLI.                                                                                                                                                                                   |
| [`split-pr`](skills/split-pr) | Assess a large PR and agree a coherent split before making changes. Prefer independent PRs, use verified native GitHub stacks for dependencies, and verify each layer and the combined result. Check and maintain the remaining stack after a lower PR merges. |

### Writing and communication

| Skill | Description |
| --- | --- |
| [`controlled-technical-language`](skills/controlled-technical-language) | Use when reviewing or rewriting operational documentation and technical instructions into controlled language or plain technical English, especially procedures, runbooks, troubleshooting steps, warnings, cautions, deployment instructions, and content for international readers where ambiguity could cause an incorrect action. |
| [`documentation-review`](skills/documentation-review)                       | Review documentation to ensure it matches implementation, is correct and up-to-date, clear and concise, follows the appropriate language or locale variant, and has no duplication or redundancy. Use when reviewing markdown, READMEs, code comments, docstrings, platform proposals, architecture spikes, ADRs, extraction inventories, or related documents that must represent an agreed architecture decision consistently. |
| [`simplify-explanation`](skills/simplify-explanation) | Use when the user asks to simplify an explanation, explain something in plain English, or says an answer is confusing, too technical, or has lost them. Applies to explanations rather than requests to simplify code, architecture, or processes. |
| [`slack-ui-ux`](skills/slack-ui-ux)                                         | Design, review, or improve generic Slack app user experiences, Slack UI/UX, Block Kit messages, modals, App Home views, shortcuts, buttons, select menus, approval flows, Assistant-style Slack interactions, Slack-facing copy, and interaction safety. Use when changing Slack surfaces or Slack product behaviour; verify against official Slack documentation for Block Kit limits, modals, interactivity, Events API retries, OAuth scopes, Web API methods, rate limits, manifests, or newly released Slack platform features. |
| [`technical-writing`](skills/technical-writing)                             | Use when reviewing, planning, editing, or drafting technical writing such as documentation, blog posts, READMEs, ADRs, release notes, tutorials, how-to guides, reference material, explanations, public engineering posts, or publication-safe technical content.                                                                          |

### Platforms and operations

| Skill | Description |
| --- | --- |
| [`agentcore-guardrails`](skills/agentcore-guardrails)                     | Use when designing, adding, changing, debugging, or reviewing Amazon Bedrock AgentCore architectures, Runtime, Harness, Gateway, MCP, A2A, Registry, Identity, Policy, Memory, Browser, browser profiles, Code Interpreter, code execution, Observability, Evaluations, IAM, credentials, sessions, tenancy, cost controls, or AgentCore CDK/IaC. Verifies current AWS behaviour, identifies trust-boundary and operational risks, and proposes minimal safe fixes. |
| [`cost-to-serve-estimator`](skills/cost-to-serve-estimator)                 | Estimate and document cost-to-serve for cloud-hosted AI, LLM, AWS Bedrock, agent workflow, serverless, container, or SaaS control-plane systems. Use when the user asks for rough or granular service run-rate costs, infrastructure baseline estimates, sponsorship estimates, squad/team scaling projections, AWS cost breakdowns, Bedrock model cost analysis, or reusable documentation of cost assumptions.                                                     |
| [`dynamodb-guardrails`](skills/dynamodb-guardrails)                         | Use when adding, changing, debugging, or reviewing DynamoDB code, schemas, CDK/IaC, pagination, queries, scans, indexes, writes, retries, or tests. Ensures AWS-backed best practices, identifies anti-patterns, and proposes minimal safe fixes for DynamoDB usage.                                                                                                                                     |
| [`lambda-guardrails`](skills/lambda-guardrails)                             | Use when adding, changing, debugging, or reviewing AWS Lambda functions, handlers, event sources, async invocations, retries, timeouts, concurrency, IAM permissions, environment variables, VPC access, packaging, observability, or Lambda CDK/IaC. Ensures AWS-backed best practices, identifies Lambda anti-patterns, and proposes minimal safe fixes.                                               |
| [`litellm`](skills/litellm) | Use when developing, configuring, deploying, reviewing, or troubleshooting LiteLLM Python SDK usage or an LLM gateway/OpenAI-compatible proxy, including local development, routing, Bedrock, ECS/Fargate, CDK, virtual keys, identity mapping, SSO, SCIM, budgets, spend tracking, OpenTelemetry, Prisma migrations, and upgrades. |
| [`postgresql-guardrails`](skills/postgresql-guardrails) | Design, build and review PostgreSQL relational models, relationships, SQL, views, transactions, migrations, connections and performance with practical guardrails and brief explanations. Includes conditional AWS RDS guidance. |
| [`supply-chain-impact-check`](skills/supply-chain-impact-check)             | Triage external supply-chain advisories and compromise reports against a repository and, when relevant, deployed artefacts. Use when asked whether a project or running workload is affected by a dependency, lockfile, build tool, CI install path, container image, runtime trust store, or other software supply-chain incident, especially for read-only impact checks across npm, Docker, Python, and GitHub Actions.                                          |

<!-- skills-table:end -->

## Install

Clone the repository:

```bash
git clone https://github.com/chearmstrong/skills.git
cd skills
```

See [Install Skills](docs/install.md) for `skills.sh`, secondary plugin routes,
and manual install instructions.

## Validate Skills

Validate every skill directory in this repository:

```bash
./scripts/validate-skills.sh
```

Validate one skill directory:

```bash
./scripts/validate-skills.sh skills/review-pr
```

The script validates individual skill roots because `skills/` is a bundle
directory, not a skill directory with its own `SKILL.md`.

If npm registry access is unavailable, the script falls back to the local
portable validator when it exists at
`~/.agents/skills/skill-maintenance/scripts/validate_skills.py`. Set
`SKILLS_FALLBACK_VALIDATOR` to use a different fallback validator path.

## More Documentation

- [Install Skills](docs/install.md)
- [Working Style](docs/working-style.md)
- [Resources](docs/resources.md)

## Notes

- `SKILL.md` is the portable source of truth for each skill.
- Optional helper scripts live inside each skill's `scripts/` directory.
- Product-specific metadata is optional and should not be required to use a skill.
- `CLAUDE.md` is intentionally a symlink to `AGENTS.md` so agent instructions
  stay single-sourced.
