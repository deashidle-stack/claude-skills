# Skill Library Schema

The canonical YAML schema for skills at each tier. Use these exact field names so libraries are portable across agents and the retrieval code can be tier-agnostic.

## Common fields (all tiers)

| Field | Type | Required | Purpose |
|---|---|---|---|
| `id` | string (ULID) | yes | Stable identifier. Never reused. |
| `name` | string (snake_case) | yes | Human-readable handle. |
| `tier` | enum `planning\|functional\|atomic` | yes | Which index this skill lives in. |
| `document` | string (markdown) | yes | Natural-language description. What it does, when to use it. Used by the retriever's embedding model. |
| `content` | object | yes | The structured payload. Shape depends on tier. |
| `version` | integer | yes | Incremented on every edit. |
| `status` | enum `active\|staging\|deprecated` | yes | Promotion state. |
| `provenance` | object | yes | How this skill was derived. |
| `provenance.trajectory_ids` | array of strings | yes | The trajectories that contributed. |
| `provenance.extracted_at` | ISO-8601 datetime | yes | When Stage 1 ran. |
| `provenance.extractor_model` | string | yes | Which model did the extraction. |
| `provenance.refined_at` | ISO-8601 datetime | no | Last Stage 2 run that touched this skill. |
| `metrics` | object | no | Observed success/failure stats. |
| `metrics.used_count` | integer | no | How many runs retrieved this skill. |
| `metrics.success_rate` | float | no | Fraction of runs that succeeded when this skill was retrieved. |
| `deprecation_reason` | string | no | Populated only when `status == deprecated`. |

## Planning skill `content`

```yaml
content:
  task_pattern: |
    One-sentence description of the task class this plan solves.
  preconditions:
    - bulleted list of facts that must hold before running the plan
  steps:
    - ordered list of high-level steps
    - each step is one imperative sentence
    - steps do not mention tool names or schemas
  postconditions:
    - bulleted list of facts that hold after the plan completes
  out_of_scope:
    - explicit list of tasks this plan is NOT for
```

Planning skills deliberately omit tool names. The retrieval step pairs them with functional skills at query time, which keeps plans portable across tool versions.

## Functional skill `content`

```yaml
content:
  subtask: |
    One-sentence description of the subtask this procedure solves.
  inputs:
    - name: string
      type: string
      description: string
  outputs:
    - name: string
      type: string
      description: string
  tools_used:
    - tool name (matches atomic skill names)
  pattern: |
    Ordered, numbered procedure.
    Each step is one tool call plus a brief rationale.
  parameter_notes: |
    Things that are true about parameter choices and are not in the tool schema.
  failure_modes: |
    Observed failure patterns and how to avoid them.
  when_to_use: |
    Which planning-skill steps this functional skill implements.
```

## Atomic skill `content`

```yaml
content:
  tool: string  # exact tool name, matches the tool registry
  schema_version: string  # which tool version this skill was validated against
  invocation_patterns:
    - short bullets describing common correct invocations
  parameter_configurations:
    - parameter name and safe value ranges or required shapes
  constraints:
    - hard constraints the tool enforces but does not document
  failure_notes:
    - observed silent-failure modes and how to detect them
  cost_notes: |
    Latency, token, or dollar cost observations. Used by the planner.
```

## Referential integrity

- A functional skill's `tools_used` entries must each have a matching atomic skill. The tool-specific filter in Stage 2 enforces this.
- A planning skill's steps are paired at retrieval time to functional skills; no hard foreign key, but Stage 2 may warn if no functional skill plausibly implements a step.
- Deprecated skills are kept in the library for audit but excluded from retrieval.

## Retrieval indexes

Build three indexes, one per tier. For each skill, the embedded text is the concatenation of `name`, `document`, and the human-readable portion of `content`. Do **not** embed the full structured `content` — the YAML noise dilutes the signal.

- **Planning index.** Queried with the full task description. Returns top-k plans.
- **Functional index.** Queried with each step of the retrieved/rewritten plan. Returns top-k functional skills per step. Apply the 0.45 similarity threshold and the LLM self-filter.
- **Atomic index.** Keyed by tool name. Direct lookup, no semantic search.

## Invariants the library must preserve

1. Every `id` is globally unique and never reused, even after deprecation.
2. `version` is monotonically increasing per `id`.
3. `status` transitions: `staging → active → deprecated`. No other transitions.
4. A production retrieval query never returns `staging` or `deprecated` skills.
5. `provenance.trajectory_ids` never shrinks; merging two skills unions their provenance.
6. Every atomic skill references a tool that exists in the current tool registry. Violations fail the tool-specific filter in Stage 2.
