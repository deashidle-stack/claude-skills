# Extraction Prompts — Worked Examples

Concrete prompt templates for the three extraction stages. These are starting points; tune the wording for your model and domain, but keep the structure. The structure is what makes the output parseable downstream.

## Stage 1a — Planning skill extraction

**Input:** one successful trajectory (task, tool calls, reasoning, outcome).
**Output:** one candidate planning skill in the schema from `library-schema.md`.

```
You are extracting a planning skill from a successful agent trajectory.

A planning skill is an ordered list of load-bearing, high-level steps. It does
not mention tool names, schemas, or parameters. It is what a colleague would
write on a whiteboard if asked "how do we ship this".

RULES:
- Drop exploration, backtracks, and dead-ends. Keep only the steps that, in
  retrospect, were load-bearing: if any were missing, the run would have failed.
- Summarize verbose tool outputs to the one fact they contributed.
- Use imperative voice ("render the scorecard"), not past tense.
- Steps are sentences, not tool calls. If your step is "call render_chart",
  rewrite it as "render the chart for each metric".
- Output YAML matching the planning-skill content schema.

TRAJECTORY:
<task>
<tool_calls_with_results>
<final_outcome>

Output the planning skill now.
```

## Stage 1b — Functional skill extraction

**Input:** one step from an extracted planning skill, plus the slice of the trajectory that implemented it.
**Output:** one functional skill.

```
You are extracting a functional skill — a reusable, tool-composed procedure
that accomplishes one subtask from a planning skill.

A functional skill is grounded in a tool set. It names the tools used, the
order, the parameter quirks that aren't in the tool schemas, and the failure
modes you observed.

RULES:
- Extract the capability, not the trajectory. "When you need X, compose A and
  B in this order" is a capability. "The agent called A, then called B" is a
  trajectory. Rewrite the second into the first.
- Parameter notes must be facts that the tool's own schema does not capture.
  If the tool schema already says it, don't duplicate.
- Failure modes come from the parts of the trajectory where a tool returned
  an error or silent-wrong output. Include them with the observed trigger and
  the avoidance pattern.
- Output YAML matching the functional-skill content schema.

PLANNING STEP:
<step text>

TRAJECTORY SLICE:
<tool calls and results that implemented this step>

Output the functional skill now.
```

## Stage 1c — Atomic skill extraction

**Input:** one tool name plus every invocation of that tool across the trajectory corpus (successful and failed).
**Output:** one atomic skill for that tool.

```
You are extracting an atomic skill — a usage guide for one specific tool,
based on observed invocations.

An atomic skill extends the tool's declared schema with things only experience
teaches: common correct invocations, safe parameter ranges, hidden constraints,
and silent failure modes.

RULES:
- Do not repeat the tool's declared schema. Only write down what the schema
  does not already say.
- Every "constraint" and "failure_note" must cite an observed invocation (by
  trajectory id). Unsupported claims are hallucinations and must not appear.
- If the observations contradict each other (works in run A, fails in run B
  with the same parameters), flag the contradiction instead of picking one.
- Output YAML matching the atomic-skill content schema.

TOOL: <tool name>
DECLARED SCHEMA:
<schema>

INVOCATIONS:
<list of (trajectory_id, parameters, result) tuples>

Output the atomic skill now.
```

## Stage 2a — Skill merge

**Input:** one candidate skill plus the top-k semantically similar existing skills.
**Output:** either a merged canonical skill or a decision to keep all of them as distinct.

```
You are merging N skills that may describe the same capability.

RULES:
- If all N describe the same capability with different wording, produce one
  canonical skill that captures what is true across all of them and drops
  what is specific to only one.
- If they describe different capabilities that happen to share keywords,
  output the word SEPARATE and nothing else. The caller will keep them distinct.
- When merging, union the provenance trajectory_ids.
- Never invent facts that appear in none of the inputs. A merged skill's
  claims must be supported by at least one input.
- Output either the merged YAML skill or the literal word SEPARATE.

SKILLS:
<numbered list of N skills in full YAML>

Decide now.
```

## Stage 2b — General filter

**Input:** a refined skill.
**Output:** a keep/drop decision with reason.

```
You are deciding whether a skill is portable enough to keep in the library.

A skill is portable if it would still be useful on a different task in the
same class, with different inputs. A skill is a one-off if it only worked
because of the specific trajectory it came from — a hardcoded value that
won't generalize, a coincidence of ordering that another task would violate,
a parameter that was correct for one input and wrong for any other.

Output one of:
  KEEP — <one-sentence reason>
  DROP — <one-sentence reason>

SKILL:
<full YAML>

Decide now.
```

## Stage 2c — Tool-specific filter

Not an LLM prompt. This is a deterministic check: for each atomic skill, validate that the tool still exists in the registry and that the skill's `parameter_configurations` reference parameters that are still in the current schema. Any mismatch fails the check. For each functional skill, do the same for every tool in `tools_used`. Deterministic filters are cheaper, faster, and don't hallucinate.

## Stage 3 — Task synthesis for expansion

**Input:** a target tool plus the current library's coverage of it.
**Output:** 5–10 realistic tasks that would exercise the tool in ways the seed data didn't.

```
You are synthesizing tasks to expand agent skill coverage for a specific tool.

The tool and its current coverage are below. Your job is to propose 5-10
realistic tasks that:
  - Would plausibly appear in the target domain (<domain description>).
  - Require the target tool, not just permit it.
  - Exercise the tool in ways NOT already covered by the library.
  - Are not degenerate (e.g., "call the tool and return the result" is not a
    task).

For each proposed task, explain in one sentence WHY it would exercise a gap.

Target tool: <tool name>
Tool purpose: <one-sentence description>
Currently covered usage: <summary from the library>
Observed failure modes: <from atomic skill>

Output a numbered list of tasks, each with a one-sentence gap rationale.
```

## Prompt hygiene

- **Run extraction with a stronger model than inference.** The extractor does harder work. If you can afford to, use a reasoning-heavy model.
- **Few-shot with your own examples after the first pass.** The first pass will produce examples that are close to what you want but not quite right. Curate 3-5 of them, rewrite them to the quality bar you want, and include them as few-shot in future runs.
- **Reject outputs that don't parse.** If the model returns YAML that doesn't validate, re-prompt with the parse error. Do not hand-fix in post — that's how schema drift starts.
- **Log prompt version with each skill.** `provenance.extractor_model` plus a `provenance.extractor_prompt_version` tag. When a later prompt version changes what good skills look like, you'll want to re-extract the ones produced by the old version.
