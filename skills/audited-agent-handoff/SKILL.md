---
name: audited-agent-handoff
description: Design multi-agent workflows with deterministic validators and fail-stop audited handoffs placed in front of every irreversible action, so bad outputs from an LLM agent cannot reach production without an independent gate catching them. Use this skill whenever the user is building or reviewing a multi-agent pipeline that touches high-stakes side effects — data publication, DOI minting, deployments, financial commits, external API calls with consequences, credential issuance, bulk user-facing actions, or any operation that would be costly to undo. Trigger on explicit mentions of multi-agent handoff, fail-stop, deterministic validator, audited pipeline, "safe agent workflow", or agent observability — but also on implicit asks like "how do I stop the agent from shipping bad data", "what's a safe way to let an agent publish", "I want a checkpoint before the agent does X", or "my agent made a mistake in production and I want to prevent it next time". Do not apply to pure-chat or pure-read workflows with no side effects; recommend lighter logging instead.
---

# Audited Multi-Agent Handoffs

## What this skill does

This skill helps you design multi-agent systems that remain safe under the worst-case assumption that **any LLM in the chain can produce wrong output at any step**. It does that by externalizing knowledge into three orthogonal tracks, inserting a **deterministic validator** before every irreversible transition, and enforcing **fail-stop semantics** at those gates: if the validator rejects, the action does not happen, the chain pauses, and the failure is surfaced with enough context to fix it.

It codifies the architectural pattern from Guan, Liu, Wu, and Bahreini, *Exploring Robust Multi-Agent Workflows for Environmental Data Management* (arXiv:2604.01647, PEARC 2026). The paper's domain is environmental sensor data and DOI-backed dataset publication, but the pattern — three-track externalization plus audited fail-stop handoffs — generalizes to every high-stakes multi-agent workflow. Reframe it for the user's domain; don't leave the "environmental" framing in the output.

## The core idea

LLM agents are good at fluent intent and poor at enforcing invariants. Deterministic code is the opposite. Most production accidents happen when an LLM's fluent output flows through a pipeline where nothing deterministic re-checks it. The remedy is to build a system where:

1. **Knowledge is externalized into three tracks** so agents can reason over them without hardcoding logic into prompts.
2. **Every irreversible action sits behind a handoff** where an LLM's output is handed to a deterministic validator — not another LLM — that either approves or rejects.
3. **Rejection is fail-stop**: the pipeline halts, the bad output is returned to the originator with a structured correction directive, and no downstream consumer ever sees the bad value.

That architecture survives the failure mode where "the agent *usually* gets it right" turns into "the agent got it wrong once and published it to 2,452 stations" — the actual incident the EnviSmart paper analyzes (ISS-004).

## When to reach for this skill

Apply it whenever **at least one** is true:

- The workflow takes **side-effecting actions**: writes to production data stores, publishes externally, emails users, deploys code, issues credentials, mints DOIs, calls external APIs with consequences.
- The workflow involves **two or more agents** handing off to each other.
- Mistakes are **expensive or slow to reverse** (compliance exposure, data corruption, user-visible errors, reputational risk).
- The user is operating in a **regulated environment** (FAIR data, GxP, SOC 2, HIPAA, scientific publication).

If the workflow is an internal assistant with no side effects, don't add this machinery — it's overkill and obscures the actual flow. Say so and suggest a simpler monitoring approach.

## The three tracks

Externalize the agent's "environment" into three parallel stores. The agent consults them at reasoning time; they are not part of the prompt baked in at deploy time. This is what lets you update behavior without retraining and lets auditors see exactly what the agent was working from.

### Track 1 — Behaviors (governance)

What the agent is **allowed** to do, and under what conditions. This is the rules-of-the-road track.

Typical contents:
- Operational policies (e.g., "no publication may occur before 09:00 local time", "every dataset must have a DOI before external release").
- Decision constraints (e.g., "if `data_classification == restricted`, route to human").
- Escalation rules (e.g., "if validator has rejected the same output three times, pause the pipeline and notify on-call").

Store format: structured policy documents. Prefer a machine-checkable format (OPA Rego, JSON Logic, or a dedicated policy DSL) over free-text markdown. Free-text policies are how policies drift from behavior.

### Track 2 — Context (domain knowledge)

What the agent needs to **know** about the world to do its job. This is the reference-material track.

Typical contents:
- Domain facts, standards, reference values, acceptable ranges.
- Historical context retrieved on demand (prior outputs, past incidents, known-good baselines).
- Schemas for the data the agent is manipulating.

Store format: retrievable knowledge base — vector store, graph DB, or document store — queried by the agent during reasoning. Must have **source provenance** on every retrieval (which document, which section, when last updated) so validators can check whether the agent consulted the right source.

### Track 3 — Skills (execution / tool-use procedures)

What the agent can **do** — the concrete tools and procedures it has. This is the action track.

Typical contents:
- Tool definitions (name, input schema, output schema, side-effect description).
- Composable procedures (multi-step workflows built from tools).
- Preconditions and postconditions for each skill.

Store format: declarative skill definitions (YAML or JSON) with explicit preconditions the validator can check before execution, and explicit postconditions the validator can check after.

The three tracks are consulted in parallel at each agent turn, not sequentially. Agents load all three into reasoning context because a good decision typically requires all three: "*am I allowed* to do this (Track 1), *do I know enough* to do it safely (Track 2), and *what's the concrete action* I should take (Track 3)".

## The audited handoff

A handoff is the point where one agent's output becomes another agent's (or a terminal action's) input. In this pattern, every handoff that precedes an irreversible action goes through a validator.

### What triggers a handoff check

A handoff check fires whenever the pipeline is about to:

- Write to a production data store.
- Emit data to an external consumer (API, webhook, email, Slack, DOI minting, public release).
- Issue credentials or access tokens.
- Trigger a deployment, a PR merge, or a code push.
- Make any change the user would want to know about before it happens.

Read-only handoffs (agent A summarizes a doc, passes to agent B for further analysis) do not need validators. Save the machinery for where it matters.

### What the validator checks

The validator is **deterministic code**, not another LLM. If the validator is an LLM, you have not reduced risk — you've just added another failure mode. The validator runs the following checks, as relevant to the specific handoff:

1. **Schema validity** — does the output match the declared output schema of the upstream agent's skill?
2. **Invariant checks** — does the output satisfy domain invariants defined in Track 2 (value ranges, referential integrity, monotonicity where expected)?
3. **Policy compliance** — does the proposed action satisfy the policies in Track 1 (right time, right classification, required approvals in place)?
4. **Consistency with history** — does the output contradict recent prior outputs the system already committed to? (This is what would have caught ISS-004: a sensor reading wildly inconsistent with the station's history.)
5. **Resource safety** — is the action targeting a resource that's in the agent's authorized scope (hand-in-glove with HDP provenance — see the `human-delegation-provenance` skill).
6. **Reversibility check** — for actions that are "probably safe but reversible only with difficulty", the validator may require a staging pass first.

Fail-stop means: any check fails → the pipeline halts. Do not "log and continue". Do not "warn and proceed". Do not let a later stage clean up the mess. The whole point of the gate is that it stops things.

### What happens on failure

- **Correction directive.** The validator returns a structured error object: which check failed, which field was wrong, what the expected value was, what the actual value was. The upstream agent receives this and retries with the correction in context. Retries are bounded — typically 2 attempts, then escalation.
- **Escalation.** After the retry budget is exhausted, the pipeline notifies a human (on-call, the workflow owner, the consent-giver from HDP). The notification includes the full audit record: the agent's reasoning, the validator's rejection reason, the retries, and the final state.
- **Audit log.** Every validation attempt — pass or fail — is recorded with enough detail that a post-incident review can reconstruct the decision.

### Role separation

Validators must run in a **separate execution context** from the agents they validate. Minimum: separate process, separate prompt template, separate conversation state. Better: different model (so both halves don't share the same hallucination modes), or deterministic code (best). The paper's reference architecture uses role-separated agents for validators that need semantic judgment and pure-code validators for everything else — apply the same split.

## Implementation procedure

Follow these phases when adding audited handoffs to a new or existing agent workflow. Do not skip phases; each one closes a specific failure mode.

### Phase 1 — Map the irreversible frontier

Draw the workflow as a graph. Mark every node that takes an irreversible action. The set of edges leading into those nodes is your "irreversible frontier" — the set of places that need validators. A workflow with 20 agents and 3 irreversible actions needs 3 validators, not 20. Over-validating adds latency and doesn't buy safety.

### Phase 2 — Externalize into three tracks

For each track, migrate knowledge out of prompts and into the corresponding store. This is usually the biggest refactor and the most valuable; agents whose knowledge lives in prompts are impossible to audit and impossible to update safely.

- **Track 1 (Behaviors):** collect every rule currently in system prompts. Move them to a policy store. Write a function that queries the store at runtime and returns the applicable rules for the current context.
- **Track 2 (Context):** collect every fact, schema, or reference value hardcoded in prompts. Move to a retrievable knowledge store with provenance.
- **Track 3 (Skills):** collect every tool the agent can call. Give each a formal input/output schema, preconditions, and postconditions.

### Phase 3 — Specify the validator for each frontier edge

For each edge on the irreversible frontier, write a validator specification:

```
Validator: publish_scorecard_v3_2
Upstream agent: scorer-v2
Downstream action: db.write(scorecards/acme-corp/q2-2026)
Checks:
  - output matches schema `ScorecardV3.2`
  - all sub-scores in [0.0, 1.0]
  - `overall_score` is the weighted mean of sub-scores (weights from Track 2)
  - `client_id` matches the session's authorized resource
  - no sub-score has regressed > 0.15 vs. the last published scorecard for this client (consistency with history)
  - policy: `publication_time_utc in allowed_window`
On failure:
  - return structured error: `{check: str, expected, actual}`
  - retry budget: 2
  - escalate to: workflow.owner
```

Implement each check as testable code, ideally with its own unit tests that exercise the failure path.

### Phase 4 — Wire in the handoff plumbing

At every irreversible frontier edge, route the upstream agent's output through the validator before anything downstream sees it. The wiring should be structural, not advisory — it should be impossible for the upstream agent to emit output that bypasses the validator. If the architecture allows bypass "because it's faster", remove that path. Convenience and safety are fighting; safety wins.

### Phase 5 — Instrument and alert

- Every validator run is recorded with inputs, outputs, which checks ran, which passed, which failed.
- Rejection rates are tracked per validator per day — a rising rejection rate is a leading indicator of upstream agent drift.
- Human-visible alerts fire when the retry budget is exhausted, not only when the final outcome fails.

### Phase 6 — Run the chaos drill

After the system is live, periodically have a red team inject deliberately-wrong outputs upstream and verify the validators catch them. If the validators don't catch the injected errors, the validators are wrong; fix them before the next real error does the catching.

## Output format when asked to "design an audited handoff pattern for workflow X"

Produce a design document in exactly this shape:

```
## Audited Handoff Design — <workflow name>

### Irreversible frontier
| Node | Irreversible action | Why it matters |
|---|---|---|
| ... | ... | ... |

### Track contents
**Behaviors (Track 1):** <bulleted list of rules moved out of prompts>
**Context (Track 2):** <bulleted list of domain knowledge and schemas>
**Skills (Track 3):** <bulleted list of tools with input/output schemas>

### Validators
For each frontier edge, a validator spec in the format from Phase 3.

### Retry and escalation policy
<per-validator or global>

### Audit and alerting
<what is logged, who is notified, on what triggers>

### Open risks
<things this design cannot guarantee; where the user still needs to look>
```

## Common failure modes to flag

- **Validator-as-LLM.** The "validator" is another LLM call. Same failure modes as the agent it's validating. Move to deterministic code or at minimum a different model with a different prompt and explicit structured-output contract.
- **Non-fail-stop handoffs.** The pipeline "logs the warning and proceeds". That's a warning system, not a handoff. Rewire to halt.
- **Policies in prompts.** Track 1 lives in the agent's system prompt. Move it out; otherwise policy updates require re-testing every agent that embedded the old rules.
- **Implicit schemas.** Skills return unstructured text that downstream code parses heuristically. Make the schemas explicit and validate them.
- **Single validator model for everything.** One big validator that tries to check every invariant is a god object. Split by frontier edge.
- **Validators co-located with agents.** Same process, same memory, same context window. Move to a separate process (or at least separate conversation) so compromise of the agent doesn't silently compromise the validator.
- **No retry budget.** Either infinite retries (agent hammers the validator forever) or zero retries (one bad output escalates a human). Two is a good default.
- **History check missing.** The validator checks the current output in isolation but not against recent prior outputs. This is the most common gap and the one ISS-004 exploited.

## Output format when asked to "audit an existing pipeline for handoff safety"

Produce an audit report in this shape:

```
## Audited Handoff Audit — <system>

### Irreversible frontier identified
<table of irreversible actions>

### Gate coverage
| Action | Has validator? | Deterministic? | Fail-stop? | History-aware? |
|---|---|---|---|---|
| ... | Y/N | Y/N | Y/N | Y/N |

### Findings
1. [SEV-1 / SEV-2 / SEV-3] <finding> — <failure mode> — <fix>

### Recommendation
<ACCEPT | ACCEPT WITH FIXES | REJECT UNTIL REDESIGN>
```

Severity rubric:
- **SEV-1** — an irreversible action has no validator at all, OR the validator is bypassed by some path, OR failures are logged-and-continued.
- **SEV-2** — validator exists but is an LLM without structured-output contract, OR retry policy is absent, OR no history check.
- **SEV-3** — validators exist and are deterministic and fail-stop, but are missing instrumentation, alerting, or periodic chaos testing.

## Composition with other skills

This skill composes naturally with `human-delegation-provenance`: HDP provides the authorization chain, this pattern provides the correctness check. The validator in Phase 3 should include a "resource safety" check that verifies the action matches the current HDP-verified scope. A production-ready agent workflow typically uses both — HDP says "this action was authorized by a human" and audited handoffs say "and the content of the action is not broken".

## Further reading

See `references/validator-patterns.md` for worked examples of validator specifications across common domains (data publication, deployment, external API calls, email send).

## Primary source

Guan, B., Liu, J., Wu, Y., & Bahreini, K. (2026). *Exploring Robust Multi-Agent Workflows for Environmental Data Management.* arXiv:2604.01647. Proceedings of PEARC 2026.

The paper's domain framing is environmental sensor data; the architectural pattern generalizes. When citing work produced with this skill, cite the primary source — the architecture is Guan et al.'s contribution, not this skill's.
