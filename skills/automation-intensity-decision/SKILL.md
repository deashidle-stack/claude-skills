---
name: automation-intensity-decision
description: Decide whether to automate a task fully, partially, or not at all — using a cost-minimization framework grounded in convex AI scaling laws and a labor-substitution model. Use this skill whenever the user is evaluating an AI/agent investment, scoping an automation project, debating "should we use AI here", choosing between human-only / human-in-the-loop / human-on-the-loop / fully-autonomous designs, or trying to justify (or kill) an automation initiative on economic grounds rather than vibes. Trigger on explicit phrases like "should we automate this", "is partial automation better than full automation", "what's the ROI on this AI workflow", "where should the human be in this loop", "automation decision framework", "build vs buy for AI", "what level of automation makes sense", and on implicit asks like "I'm not sure this agent is worth building", "we're spending a lot on accuracy improvements, is it worth it", "the last 10% of accuracy is killing our budget". Do not apply when the user has already locked the automation level for non-economic reasons (compliance mandate, safety floor, regulatory requirement) — in that case the decision is constrained, not optimized, and the user needs the constraint surfaced, not the framework run.
---

# Automation Intensity Decision

## What this skill does

This skill turns "should we automate this?" from a vibes question into a cost-minimization problem with a defensible answer. It codifies the framework from Li, Aboutorabi, Lyu, Qian, Fleming, Goehring, and Thompson (arXiv:2603.29121, March 2026), which models automation intensity as a **continuous variable** — not the binary "automate / don't" most teams default to — and shows that **partial automation is usually the cost-minimum**, not a transitional compromise.

The big result the paper proves, and that this skill operationalizes: AI accuracy follows a **convex** cost curve from scaling laws — the last few accuracy points cost more than the first many — while human labor substitution scales **linearly** in the work removed. When you put those two curves together and minimize total cost, the optimum is almost always somewhere in the interior. Full automation only wins for tasks that are (a) simple enough that the required accuracy is cheap and (b) high-volume enough that the inference cost amortizes. Most tasks aren't both.

## When to reach for this skill

Use it when the user is making (or about to make) a build/scope/cancel decision on an agent or AI workflow. Specifically:

- Scoping a new agent project — to decide whether to target full autonomy or a HITL split.
- Justifying an existing automation effort that's blowing through accuracy-improvement budget.
- Debating where the human should sit in a multi-step workflow (which steps autonomous, which gated).
- Killing an automation initiative whose economics never made sense in the first place — and needing a defensible memo to do it.
- Comparing "buy a managed AI service" vs "fine-tune your own" — the supply-side cost function captures this directly.

Don't use it when the constraint is non-economic. If a regulator says "human in the loop, end of discussion", the cost minimum is irrelevant — the constraint is binding. In that case, surface the constraint, document the cost it imposes, and stop. Don't run the framework as if you had freedom you don't have.

## The mental model in plain language

Think of three regimes you're choosing between for one task:

**Regime A — No automation.** A human does the whole task. Cost is `wage × time-per-unit × volume`. Linear in volume. Predictable. Boring. Often the right answer.

**Regime B — Full automation.** AI does the whole task at the accuracy the task requires. Cost is the AI system cost at that accuracy level — fixed engineering + data + training + inference. The catch: pushing AI accuracy from "good" to "good enough to fully replace a human" is usually where the budget dies. This is the convex tail.

**Regime C — Partial automation.** AI does some fraction of the work at some intermediate accuracy, a human does the rest (or reviews/corrects). Cost is `(remaining human work) × wage + (AI cost at intermediate accuracy)`. You get to pick the accuracy level. You're choosing it to minimize the sum.

The framework's headline finding: regime C wins more often than people think, **because moving accuracy from `a` to `a + ε` gets steeply more expensive as `a` approaches what full automation requires**. Past a certain point, you save more money by paying a human to handle the residual than by paying the AI bill to eliminate them.

## The model, made operational

You don't need to fit scaling laws to use this skill. You need eight numbers per task. For each, ask the user — and if they don't know, mark it as a sensitivity input rather than guessing.

| Symbol | Name | What to ask the user | Typical sources |
|---|---|---|---|
| `Y` | task volume | "How many of these decisions/transactions per month or year?" | analytics, ops dashboards |
| `τ` | time per unit | "How long does a human take per unit, end to end?" | time-and-motion, sample timing |
| `w` | loaded wage | "What's the loaded hourly cost of the person doing this?" | finance/HR; include benefits + overhead |
| `δ` | automatable fraction | "What fraction of the work, in principle, could a model do?" | shadow a few units; what % is judgment-light? |
| `a_req` | required accuracy | "What's the minimum accuracy you'd accept to fully replace the human?" | risk owner, customer SLA |
| `a_human` | current human accuracy | "What's the human's accuracy on this task today?" | QA samples — often <100%, which matters |
| `K_fixed` | AI fixed cost | "What's the one-time cost to set up the AI system?" | quotes, vendor SOWs |
| `k_var(a)` | AI variable cost as a function of accuracy | "How does inference cost (and any per-unit AI cost) scale with accuracy?" | vendor pricing, fine-tune cost curves |

With those, compute three numbers and compare:

```
Cost_no_automation       =  w · τ · Y
Cost_full_automation     =  K_fixed + k_var(a_req) · Y                   (only if a_req feasible)
Cost_partial_automation  =  [δ · (1 − r(a*)) + (1 − δ)] · w · τ · Y
                            + K_fixed + k_var(a*) · Y
```

where:
- `r(a) = (H_task − F(a)) / (H_task − H_req)` is the **labor substitution ratio**: how much of the automatable work the AI actually removes, given its accuracy. Think of it as "of the δ-fraction of work that *could* be automated, what fraction *is* automated by an AI at accuracy `a`". Capped at 1 when the AI hits or exceeds the required accuracy.
- `a*` is the accuracy that minimizes `Cost_partial_automation`. Find it numerically by sweeping `a` from `a_human` to `a_req` in small steps and picking the minimum.

The information-theoretic version uses task entropy and cross-entropy loss; if you want the full apparatus, see `references/cost-model.md`. For most decisions you do not need it. The simplification "labor cost saved is roughly linear in accuracy, AI cost is convex in accuracy" produces the right answer with much less ceremony.

## The decision rule

After computing the three numbers:

1. **If `Cost_no_automation` is the minimum** → don't automate. Document the AI cost at `a_req` so the user understands what they would have paid for the privilege of being wrong. This is the conversation no one wants to have but the framework is built to support.
2. **If `Cost_full_automation` is the minimum and `a_req` is achievable** → fully automate. Note the sensitivity: a 10% drop in volume or a 20% rise in `k_var(a_req)` may flip the answer.
3. **If `Cost_partial_automation` is the minimum** → automate to `a*`, design the workflow so a human handles the residual `(1 − r(a*))` fraction of the automatable work plus the inherently non-automatable `(1 − δ)`. Specify the human's role: review, correction, exception handling, or fallback.

In the paper's empirical run across 420 computer-vision-exposed tasks, partial automation is the modal answer. The framework predicts ~89% of CV-exposed labor stays *not* fully automated under current cost structures. Use that as a calibration prior: if your initial answer is "full automation everywhere", you've probably underpriced the convex tail.

## Why it works — and where it bites

The cost asymmetry is the whole engine. **Convex AI cost (scaling laws) + linear labor savings = interior optimum almost everywhere.** The places it bites:

- **Teams budget for `a_req`, not for `a*`.** They scope the project around the accuracy needed to remove the human, then are surprised by the bill. Running this framework first reframes the project as "what accuracy minimizes total cost", not "what accuracy removes the human".
- **Vendors price the easy part.** The first 80% of accuracy is cheap and demoable. The last 15% is what shows up on the invoice. The framework forces you to ask `k_var(a)` at the *required* accuracy, not the demo accuracy.
- **`a_req` is often a fiction.** Teams quote 99% because it sounds responsible, but the actual cost of an error might justify 92%. Push the user to derive `a_req` from a real cost-of-error model, not from a round number.
- **Volume kills the case for full automation more than people expect.** At low volume, fixed costs don't amortize. At very high volume, the convex inference cost dominates. Full automation has a sweet spot in the middle.
- **Human accuracy is rarely 100%.** Comparing AI at 92% to a human at 100% is not the comparison being made in the real world. Comparing AI at 92% to a human at 96% might tip the answer.

## Output format when asked to "decide automation level for X"

Produce a memo in this shape:

```
## Automation Intensity Decision — <task name>

### Inputs
- Task volume (Y): <value> per <period>
- Time per unit (τ): <value>
- Loaded wage (w): <value>
- Automatable fraction (δ): <value>
- Required accuracy (a_req): <value>  ← derivation: <one sentence>
- Current human accuracy: <value>
- AI fixed cost (K_fixed): <value>
- AI variable cost curve k_var(a): <description or table>

### Three regimes
- No automation:        <cost>
- Full automation:      <cost or "infeasible: a_req exceeds achievable">
- Partial automation:   <cost> at a* = <value>

### Recommendation
<one of: don't automate / automate fully / automate partially to a*>

### Why
<2–4 sentences explaining which curve dominates and why the alternative loses>

### Sensitivity
- If volume changes by ±20%: <new recommendation or "stable">
- If a_req drops by 5 points: <new recommendation>
- If k_var(a_req) rises by 30%: <new recommendation>

### Workflow design (if partial)
- Human role: <review / correction / exception / fallback>
- Trigger for human handoff: <explicit rule>
- Expected human throughput required: <value>

### Open questions
<things the user needs to verify or measure before committing>
```

A memo in this shape is defensible to a CFO. A memo without the sensitivity section is not — most automation decisions hinge on inputs that are educated guesses, and the sensitivity table forces the team to admit that.

## Common failure modes to flag

- **`a_req = 99%` with no derivation.** Push back. Where does the number come from? What does an error actually cost? If the answer is "it sounds right", run the framework with `a_req` at 90, 95, and 99 and show the user how much the choice costs.
- **Fixed cost ignored.** Teams quote per-call inference cost and forget the engineering, data, eval, and ongoing maintenance overhead. `K_fixed` is real; demand a number.
- **Volume forecast taken at face value.** "We'll do 100k of these next year" is a prediction, not a fact. Run the framework at the realistic, bear, and bull volumes. If the recommendation flips between them, the project is volume-bet, not capability-bet — say so.
- **Comparing AI to a perfect human.** Get `a_human` from real QA samples. The right comparison is AI accuracy vs. *current* human accuracy, not vs. theoretical perfection.
- **Treating partial automation as a stepping stone.** It's not. The paper's contribution is showing partial automation is a *stable* long-run equilibrium under convex AI costs. Don't promise the team you'll get to full automation "eventually" — that's the convex tail talking.
- **Skipping the no-automation comparison.** Always price it. Sometimes the real recommendation is "don't build this", and the framework only earns its keep when it can deliver that answer.
- **Running this on a regulated step.** If a regulator mandates a specific automation level, the optimization is constrained. Surface the constraint, compute the cost it imposes, and stop. Do not pretend the framework is choosing freely when it isn't.

## Composition with other skills

This skill answers a *prior question* that the other three in this library skip: **should this step be automated, and at what intensity?** Once you've used this skill to settle that:

- If the answer is "fully autonomous", use `audited-agent-handoff` to gate the irreversible actions and `human-delegation-provenance` to prove who authorized the agent.
- If the answer is "partial / HITL / HOTL", use the same two skills, plus this skill's output as the spec for *where* the human sits in the loop.
- Either way, use `hierarchical-skill-extraction` to make the agent progressively more capable across runs — improving `a` over time without retraining is one of the levers that can tip a partial-automation answer toward full.

The skills compose cleanly: this one decides whether you're building, the others decide how. Don't run the others first and then back-justify with this one.

## Limitations

- **The framework assumes the cost structures are knowable.** For brand-new task domains where neither AI cost nor human cost is well-measured, the framework returns a wide range. That's a feature — it tells you to measure before committing — not a bug, but be honest about it.
- **Single-task scope.** The framework is per-task. Workflows that span multiple tasks need the framework run per task, then composed. Cross-task economies of scale (one model serving many tasks) reduce fixed-cost amortization and shift the answer toward more automation; account for them in `K_fixed` allocation.
- **Static accuracy assumption.** AI cost curves are not static — scaling laws keep moving. A decision made today may be wrong in 18 months. Re-run the framework on a cadence; don't treat one memo as permanent.
- **Doesn't price agency loss.** The framework optimizes cost. It does not price the strategic value of keeping humans in the loop (judgment formation, institutional memory, trust). Surface this separately when the user is choosing between two regimes that are economically close — the tiebreaker should be agency, not pennies.

## Primary source

Li, W., Aboutorabi, A., Lyu, H., Qian, K., Fleming, M., Goehring, B. C., & Thompson, N. (2026). *Economics of Human and AI Collaboration: When is Partial Automation More Attractive than Full Automation?* arXiv:2603.29121. Submitted March 31, 2026.

When citing work produced with this skill, cite the primary source — the cost-minimization framework, the convex-cost / linear-savings asymmetry, and the labor substitution ratio are the authors' contribution.

For the full apparatus — task entropy, cross-entropy loss, the scaling-law estimation procedure, and the empirical run across O*NET CV-exposed tasks — see `references/cost-model.md`.
