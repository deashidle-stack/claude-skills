---
name: hierarchical-skill-extraction
description: Extract a reusable, three-tier skill library (planning skills → functional skills → atomic skills) from raw agent trajectories, demonstrations, or execution logs, so an agent can become progressively more capable across runs without retraining. Use this skill whenever the user is building an agent that learns from its own experience, building a knowledge base of reusable procedures from trajectory data, operationalizing a "skill library" pattern, turning successful runs into reusable playbooks, or facing the problem that their agent re-derives the same strategy from scratch every time. Trigger on explicit phrases like "skill library", "trajectory mining", "agent memory", "learn from execution", "SkillX", "hierarchical skills", "reusable procedures for agents" — but also on implicit asks like "how do I make my agent remember what works", "I have a bunch of successful runs, how do I reuse them", "my agent keeps re-solving the same subproblem", or "how do I turn execution history into something the agent can retrieve". Do not apply to single-turn chat or to prompt-engineering tasks where no execution history exists; in that case recommend prompt templates or few-shot examples instead.
---

# Hierarchical Skill Extraction for Agents

## What this skill does

This skill helps you turn raw agent trajectories — the ugly, verbose, trial-and-error execution traces that come out of a tool-using agent — into a **clean, three-tier skill library** that future runs can retrieve from. The library lives outside the model weights, is versioned like code, and is refined over time through execution feedback. Instead of expecting one giant prompt to carry every lesson the agent has ever learned, you externalize those lessons into a retrieval target the agent consults at reasoning time.

It codifies the method from Li et al., *SkillX: Automatically Constructing Skill Knowledge Bases for Agents* (arXiv:2604.04804, April 2026). The paper reports ~10-point gains on BFCL-v3 for Qwen3-32B and consistent improvements on AppWorld and τ²-Bench when SkillX is plugged into weaker base agents. The framework applies to any agent operating over a defined tool set with trajectory logging — not only the benchmarks in the paper.

## The core insight

Most "agent memory" systems store either **too little** (a flat list of strings the agent grep-retrieves over) or **too much** (entire raw trajectories that the agent has to re-read and re-interpret every time). Both fail for the same reason: the unit of reuse is wrong. The unit of reuse should match the granularity of the decision the agent is actually making:

- When choosing *what to do in this whole task*, the agent needs a **plan**.
- When choosing *how to accomplish a subtask*, the agent needs a **procedure** that composes tools.
- When choosing *how to call one specific tool correctly*, the agent needs a **usage pattern** for that tool.

Those are three different decisions, so they want three different levels of abstraction. A flat memory collapses them and forces the agent to re-derive the hierarchy on every lookup. The three-tier library pre-computes the hierarchy once and lets the agent retrieve at whichever level matches the decision in front of it.

## The three tiers

Use these names and shapes. They match the paper's formalism `𝒟 = S_plan ⊕ S_func ⊕ S_atomic` and make the library portable across agents.

### Tier 1 — Planning skills (strategic plans)

**What it captures:** an ordered sequence of high-level steps that solves a whole task class. Planning skills are not tool calls. They are the "here is the shape of the solution" layer.

**Shape:**
```yaml
name: publish_quarterly_scorecard
document: |
  Triggered for "publish the Q<n> <year> scorecard for <client>".
  Applies when a scorecard has been scored and approved internally.
content:
  steps:
    - verify scorecard draft exists and is approved
    - render scorecard to PDF and to HTML email body
    - write scorecard record to production store
    - notify client success lead via email
    - post announcement to client-specific Slack channel
    - archive the publication event with timestamps
```

Planning skills are derived by **compressing successful trajectories**: drop the exploratory dead-ends, drop the backtracks, drop the verbose tool feedback, keep only the ordered high-level moves that, in retrospect, were load-bearing. A good planning skill is what you would write on a whiteboard if a colleague asked "how do we ship this". It does not mention tool names or schemas.

### Tier 2 — Functional skills (macro-operations)

**What it captures:** a multi-tool procedure that accomplishes a specific subtask from a planning skill. Functional skills are grounded in a tool set and are the reusable building blocks that most agents already lack.

**Shape:**
```yaml
name: render_scorecard_to_email_body
document: |
  Inputs: scorecard record id, recipient locale
  Output: HTML email body with embedded charts and signed footer
  Use when: publishing a scorecard to an external audience
content:
  tools_used: [scorecard.fetch, chart.render, email.template.apply, email.sign]
  pattern: |
    1. scorecard.fetch(id) → record
    2. for each metric in record.metrics:
         chart.render(metric.series, style=client.brand) → chart_ref
    3. email.template.apply(template="scorecard-v3", record, charts) → body
    4. email.sign(body, key=outbound) → signed_body
  parameter_notes: |
    - chart.render must receive series, not aggregate; it re-aggregates internally
    - email.template.apply rejects records with null metrics; pre-filter
  failure_modes: |
    - chart.render times out on series > 10_000 points; downsample first
    - email.sign fails silently when the key is rotated; check signature non-empty
```

Functional skills are where the real leverage is. The paper finds they drive the largest fraction of the performance gain, because they compress *"this set of tools, in this order, with these parameter quirks, is how you accomplish X"* — a piece of knowledge that raw tool docs and individual trajectories both fail to surface.

### Tier 3 — Atomic skills (single-tool usage patterns)

**What it captures:** how to call *one specific tool* correctly, beyond what the tool's own schema says. Atomic skills are the "practical notes" layer — the things you learn only by watching the tool fail in weird ways.

**Shape:**
```yaml
name: chart_render__series_safety
document: |
  Tool: chart.render
  Extends original schema with observed usage constraints.
content:
  invocation_patterns:
    - "pass raw series, not aggregates; the tool re-aggregates internally"
    - "always set timezone explicitly; default floats from host locale"
  parameter_configurations:
    - series_length: <= 10_000 points; downsample beyond that
    - style: must reference a brand that exists in the brand registry
  constraints:
    - "fails with 422 if series is unsorted by time"
    - "returns empty chart_ref if series contains all nulls"
  failure_notes:
    - "timeouts on > 10_000 points are silent — wrap with a 30s deadline"
```

Atomic skills exist because tool documentation is almost always written by the tool's author (who knows how it's supposed to work) and almost never by the tool's users (who know how it actually behaves). When they are absent, the paper finds agents hallucinate parameters that look right but aren't.

## The three-stage pipeline

Follow these stages in order. Each one is a distinct pass over the data; don't try to collapse them.

### Stage 1 — Multi-level skills design and extraction

Start from a set of **successful trajectories** — runs that achieved the task goal. Failed trajectories are useful later, but this stage is about distilling what worked.

**1a. Extract planning skills first.** Compress each successful trajectory into its ordered high-level steps. Drop exploration, drop backtracks, summarize verbose tool feedback to the fact it carried. A practical recipe: prompt the model with the full trajectory and ask *"what are the load-bearing steps that, if any were missing, this run would have failed — in order?"* Cluster the resulting step-lists across trajectories; a cluster that repeats across runs is a planning skill worth keeping.

**1b. Use the planning skills to guide functional skill extraction.** For each step in each planning skill, go back to the trajectories and extract the tool-composition procedure that implemented that step. The planning skill tells you *what the subtask was*; the trajectory slice tells you *how tools were composed to accomplish it*. Record the tool set, the ordering, parameter quirks you observe, and any failure modes that appeared during extraction.

**1c. Extract atomic skills from tool call patterns.** For each tool that appears in the trajectories, gather every successful and unsuccessful invocation. Summarize: what parameter shapes worked, what didn't, what constraints the tool imposes that aren't in its declared schema, what its silent-failure modes are. Attach the summary as an atomic skill keyed to the tool name.

Store the three tiers as three separate retrieval indexes, not one flat list. They will be queried at different moments.

### Stage 2 — Iterative skills refinement

A freshly extracted library is noisy: duplicate planning skills, near-duplicate functional skills, atomic skills that were true for one trajectory and wrong in general. Refinement cleans it up using execution feedback from the next rollout.

**2a. Merge semantically similar skills.** For each new skill, embed it and retrieve the top-k nearest neighbors in the same tier. If the neighbors describe the same capability with different surface phrasing, merge them into a canonical form. The paper describes this as an additive refinement in embedding space — for each neighbor, compute a candidate "direction" that updates the skill toward the cluster centroid, then aggregate. In practice, ask the model: *"here are N skills that appear to describe the same thing. Produce one canonical skill that captures what is true across all of them and drops what is specific to only one."* Keep provenance — which trajectories contributed — so you can audit later.

**2b. Two-stage filter.** After merging, run two filters:
1. **General filter.** Is the skill portable across tasks in its class, or does it encode a one-off accident? Discard one-offs.
2. **Tool-specific filter.** Does the skill's tool usage match the current tool schema? Tools change. Skills written against deprecated schemas are worse than no skills. Discard skills whose tool signatures no longer validate.

**2c. Library update.** For each refined skill, decide: **add** (new), **modify** (replace existing), or **keep unchanged**. The formal rule is `𝒟^(k+1) ≜ 𝒟^(k) ∪ φ(𝒮^(k))` — each iteration's library is the previous library augmented with the refinement of the new rollout's skills. Never delete skills silently; mark them deprecated with a reason so rollbacks are possible.

### Stage 3 — Exploratory skills expansion

Successful trajectories only cover the distribution you've already sampled. The library will be brittle outside that distribution unless you deliberately expand coverage. The paper's scheme is **experience-guided exploration**: identify under-explored or failure-prone tools in the current library, synthesize tasks that exercise them, run the agent against those tasks, and feed the resulting trajectories back through Stage 1.

Practical recipe:
1. Score each tool by (a) how many atomic/functional skills reference it and (b) its observed failure rate. Tools low on (a) or high on (b) are expansion targets.
2. For each target tool, prompt the model to synthesize 5–10 realistic tasks that would require it, grounded in the domain you actually care about. Reject synthetic tasks that are degenerate, unrealistic, or that the model can obviously solve without the tool.
3. Run the agent against the synthesized tasks. Capture trajectories.
4. Loop back to Stage 1 with the expanded trajectory set.

This is the stage most commonly skipped; skipping it means the library plateaus. Run it on a schedule (weekly or per-release), not only once.

## Retrieval at inference time

A skill library is only useful if the agent can actually find the right skill at the right moment. Match the retrieval step to the tier:

1. **Start with planning skills.** Embed the incoming task. Retrieve top-k planning skills. Have the agent rewrite them into a task-specific pseudo-plan: `p̃(q) = LLM_rewrite(q, 𝒫(q))`. Do not just paste the retrieved plan — adapt it to the current inputs. This is where the model earns its keep.
2. **For each step in the pseudo-plan, retrieve functional skills.** Use semantic similarity with a minimum threshold around 0.45 (paper's number — tune empirically to your embeddings). Drop duplicates. Then run a cheap LLM self-filter: *"which of these skills actually applies to this specific step in this specific task?"* Self-filtering prevents spurious matches from dragging the agent off-course.
3. **Before each tool call, retrieve the tool's atomic skill.** This is keyed by tool name, not by embedding — it's a direct lookup. Inject into the tool call reasoning context. Atomic skills have low marginal cost but consistently prevent parameter hallucination.

## Implementation procedure

### Phase 1 — Trajectory logging

If you don't have trajectories, you can't extract skills. Instrument your agent to log, for every run: the incoming task, every tool call (name, arguments, result), every reasoning step, and the final outcome (success / failure / partial, with a scored or human-labeled signal). Store them in a queryable format — JSONL per run, indexed by date and task class. Without trajectory logging you are stuck at "prompt engineering" forever.

### Phase 2 — Seed library extraction

Run Stage 1 of the pipeline on your first batch of successful trajectories. Aim for **quality over volume** in the seed: 50 high-quality successful runs across your most common task classes is a better seed than 5,000 noisy runs. Review the seed library manually. If a skill looks wrong, trace back to the trajectories that produced it and fix the extractor prompt.

### Phase 3 — Retrieval wiring

Plumb the three-tier retrieval into the agent's reasoning loop. This usually means adding a retrieval step before planning, before each subtask, and before each tool call. Measure the latency impact — three embedding lookups per step is cheap but not free. Cache aggressively inside a single run.

### Phase 4 — Refinement loop

Set up the refinement pipeline to run after every rollout batch. Stage 2 runs in the background; it never blocks inference. New/modified skills go into a staging library; the staging library is promoted to production only after a regression test against a held-out task set.

### Phase 5 — Scheduled expansion

Run Stage 3 on a cadence. Weekly is a good default. Track: coverage by tool, coverage by task class, failure rate trend per skill. When failure rate rises for a skill, that's the signal either the skill is stale or the underlying tool changed — re-extract or deprecate.

### Phase 6 — Evaluation

Measure two things:
- **Task success** on held-out tasks with and without the library. The paper reports ~10 points on BFCL-v3 for Qwen3-32B. Your gain will depend on your base agent and task distribution; weaker base agents gain the most.
- **Execution efficiency** — steps per successful task. Planning skills should shrink the step count even when they don't change the success rate, because the agent spends less time exploring.

If neither number moves, the library is cosmetic. Diagnose before expanding further.

## Output format when asked to "extract a skill library from these trajectories"

Produce a skill library in this shape:

```
## Skill Library — <system name>

### Summary
Trajectories processed: <n>
Planning skills extracted: <n>
Functional skills extracted: <n>
Atomic skills extracted: <n>
Tools covered: <list>

### Planning Skills
<YAML blocks as in Tier 1 above>

### Functional Skills
<YAML blocks as in Tier 2 above>

### Atomic Skills
<YAML blocks as in Tier 3 above>

### Coverage gaps
<bulleted list of tools or subtasks the trajectories didn't exercise>

### Recommended Stage 3 expansion targets
<bulleted list with rationale>
```

## Common failure modes to flag

- **Flat library, no tiers.** The user stores everything as one list of strings. This gives up the whole point. Push them to the three-tier split.
- **Extracting from failures as if they were successes.** Failed trajectories contain useful information but they are not planning skills. Use them to populate failure notes in atomic skills and to seed Stage 3 targets; don't extract plans from them.
- **No merging / deduplication.** Library grows linearly with rollouts, retrieval gets noisier every week, eventually the agent stops using it. Run Stage 2 on every batch.
- **Skills that describe the trajectory, not the capability.** The skill says "then the agent called X, then Y" instead of "when you need to do Z, compose X and Y". Rewrite in capability-first voice.
- **Tool drift, skill rot.** Tool schemas change and nothing invalidates the skills that referenced the old schema. The tool-specific filter in Stage 2 must run on every tool update, not only on skill refresh.
- **Retrieval threshold too low.** Accepting matches below ~0.45 pulls in near-misses that derail the agent. Start conservative, relax only with measurement.
- **No held-out evaluation.** The team can't tell whether the library is helping. Set up an eval harness before spending effort on refinement.
- **Extraction done by the same agent it serves.** Prefer a stronger model for extraction than for inference — the extractor needs to *understand* the trajectory, the inference-time agent only needs to *retrieve* from it.

## Composition with other skills

This skill composes with `audited-agent-handoff`: the three-tier library is the concrete implementation of Track 3 ("Skills") in the audited-handoff architecture. When building a safe, production-ready agent workflow, use `hierarchical-skill-extraction` to populate Track 3 and `audited-agent-handoff` to gate the irreversible actions those skills produce. The first skill makes the agent *competent*; the second makes it *safe*.

It also composes with `human-delegation-provenance`: skills in the library are capabilities, and HDP determines whether a given capability is authorized for the current session. Keep the separation clean — capability (can the agent do X?) lives in the library; authorization (is the agent allowed to do X here?) lives in HDP.

## Further reading

See `references/extraction-prompts.md` for worked-example prompts for each of the three extraction stages, and `references/library-schema.md` for the full YAML schema used across tiers.

## Primary source

Li et al. (2026). *SkillX: Automatically Constructing Skill Knowledge Bases for Agents.* arXiv:2604.04804. Published April 2026; code release planned.

When citing work produced with this skill, cite the primary source — the three-tier method and the three-stage pipeline are the SkillX authors' contribution.
