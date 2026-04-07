# Cost Model — Full Apparatus

The full information-theoretic version of the framework, for cases where the simplified linear-savings / convex-cost intuition isn't enough — most often when (a) the task has well-defined classification structure, (b) you have real scaling-law data for the AI system, or (c) you're defending the decision to a quantitative reviewer who wants to see the math.

This page mirrors the formalism in Li et al. (2026), arXiv:2603.29121, sections 1–4. Variable names match the paper.

## 1. The two-stage decision

For each task `i`, the firm chooses:

- **Stage 1** — adoption: $s_i \in \{0, 1\}$. Adopt AI or not.
- **Stage 2** — accuracy, conditional on adoption: $a_i \in [0, 1]$. How accurate to make the AI.

Objective:

$$\min_{s_i, a_i} \; C_i(s_i, a_i, Y_i)$$

where $Y_i$ is exogenous task volume — number of discrete decisions to make.

## 2. The two cost branches

### 2.1 No automation

$$C_i(0, Y_i) = w_i \, \tau_i \, Y_i$$

- $w_i$ — loaded hourly wage
- $\tau_i$ — human time per unit
- $Y_i$ — units to process

Linear in volume, no fixed cost. The baseline every other regime must beat.

### 2.2 With AI adoption (covers both partial and full)

$$C_i(1, a_i, Y_i) = \bigl[\,\delta_i\,(1 - r_i(a_i)) + (1 - \delta_i)\,\bigr] \, w_i \, \tau_i \, Y_i \;+\; \kappa_i(a_i, Y_i)$$

The bracket is the **fraction of human time still needed** after the AI takes its share:

- $(1 - \delta_i)$ — the inherently non-automatable part of the task
- $\delta_i (1 - r_i(a_i))$ — the automatable part the AI *failed* to remove at accuracy $a_i$
- their sum, multiplied by the original human cost, gives residual labor cost

$\kappa_i(a_i, Y_i)$ is the AI system cost, derived in §3.

Full automation is the special case where $r_i(a_i) = 1$ — i.e., the AI hits or exceeds the required accuracy and removes all the automatable work.

## 3. The supply-side AI cost function

### 3.1 The production function

Accuracy is produced from data, training compute, and model size:

$$a_i = Q(D_i,\, T_i,\, M_i;\, m_i,\, n_i)$$

- $D_i$ — training data volume
- $T_i = D_i \cdot \text{epoch}_i$ — training steps
- $M_i$ — model parameters
- $m_i$ — number of subtasks (task complexity)
- $n_i$ — classes per subtask (decision cardinality)

### 3.2 The cost of producing accuracy

$$K(D_i, T_i, M_i, I_i) \;=\; c_F \;+\; c_D D_i \;+\; c_T M_i T_i \;+\; c_I I_i$$

- $c_F$ — fixed engineering / development cost
- $c_D D_i$ — data acquisition cost
- $c_T M_i T_i$ — training compute cost
- $c_I I_i$ — inference compute cost, with $I_i = \tau_{GPU} \, M_i \, Y_i$

### 3.3 Constrained minimization → reduced-form $\kappa_i(a_i, Y_i)$

$$\min_{D_i, T_i, M_i, I_i} K(D_i, T_i, M_i, I_i)$$
$$\text{s.t.} \quad Q(D_i, T_i, M_i; m_i, n_i) \;\geq\; a_i, \quad I_i \;\geq\; \tau_{GPU} M_i Y_i$$

Solving gives a reduced-form cost-as-a-function-of-accuracy: $\kappa_i(a_i, Y_i)$. **This function is convex in $a_i$**, with steeply rising marginal cost as $a_i$ approaches 1 — the engine of the whole framework.

The convexity comes from the scaling-law structure: in log-log space, accuracy is roughly:

$$\ln a_i \approx \text{const} - \alpha \ln D_i - \beta \ln T_i - \gamma \ln M_i$$

with $\alpha, \beta, \gamma \in (0.1, 0.3)$ in the paper's vision-task fits. Marginal returns to compute, data, and parameters all diminish — so marginal cost of accuracy rises.

## 4. The demand-side labor substitution model

This is the part most readers can skip if they're willing to assume "labor savings is roughly proportional to AI accuracy". Read on if you want the formal derivation or your task has unusual entropy structure.

### 4.1 Task entropy

For a classification task with label distribution $p(L=l)$ over label set $\mathcal{L}$:

$$H_{task} \;=\; -\sum_{l \in \mathcal{L}} p(L=l) \, \ln p(L=l)$$

High entropy = lots of plausible labels = lots of human work to disambiguate.

### 4.2 Cross-entropy loss as a function of accuracy

The AI's residual uncertainty is its cross-entropy loss against the true distribution:

$$\tilde{H} \;=\; -\,\mathbb{E}_X\!\left[\sum_{l} p(L=l \,|\, X) \, \ln q(L=l \,|\, X)\right]$$

This collapses to a function of accuracy and task structure: $\tilde{H} = F(a;\, m, n)$, monotone decreasing in $a$.

### 4.3 The labor substitution ratio

Define three reference entropies:

- $H_{task}$ — entropy with no AI (human starts at random)
- $\tilde{H}_{req} = F(a_{req};\, m, n)$ — entropy at the required accuracy threshold
- $\tilde{H}_{AI}$ — entropy at the AI's actual achieved accuracy

The labor substitution ratio $r_i(a_i)$ is the fraction of the human's "uncertainty-resolution work" that the AI takes off their plate:

$$r_i(a_i) \;=\; \min\!\left(\frac{H_{task,i} - F(a_i;\, m_i, n_i)}{H_{task,i} - \tilde{H}_{req,i}},\; 1\right)$$

Read it as: of the entropy gap the human used to have to close, how much of it has the AI already closed?

- $r_i = 0$ — AI doesn't help at all (its accuracy doesn't beat the random-guess baseline by enough to count)
- $0 < r_i < 1$ — AI removes some of the human's work but not all → partial automation
- $r_i = 1$ — AI meets or exceeds the required accuracy → full automation

The cap at 1 matters: paying for AI accuracy beyond $a_{req}$ buys nothing, because you've already removed all the human work that could be removed. The framework will never recommend $a_i > a_{req}$.

## 5. The three-regime comparison

After plugging the reduced-form $\kappa_i$ and labor substitution $r_i$ into §2's cost function, you compare:

**No automation:**
$$C^{(0)}_i \;=\; w_i \tau_i Y_i$$

**Full automation** (if $a_{req,i}$ is achievable):
$$C^{(F)}_i \;=\; (1 - \delta_i) \, w_i \tau_i Y_i \;+\; \kappa_i(a_{req,i}, Y_i)$$

**Partial automation**, with interior optimum $a_i^*$:
$$C^{(P)}_i \;=\; \min_{a_i \in (0,\, a_{req,i})} \Bigl[\,\delta_i(1 - r_i(a_i)) + (1 - \delta_i)\,\Bigr] w_i \tau_i Y_i + \kappa_i(a_i, Y_i)$$

The recommended regime is the argmin.

### 5.1 The first-order condition for partial automation

At the interior optimum, marginal AI cost equals marginal labor savings:

$$\frac{\partial \kappa_i}{\partial a_i}\Big|_{a_i^*} \;=\; \delta_i \, w_i \, \tau_i \, Y_i \, \frac{\partial r_i}{\partial a_i}\Big|_{a_i^*}$$

Read it geometrically: keep buying accuracy until the next dollar of accuracy improvement saves exactly one dollar of labor cost. Past that point, the convex AI cost outruns the linear labor savings.

The condition for **partial automation to dominate full automation** is therefore:

$$\frac{\partial \kappa_i / \partial a_i}{\delta_i \, w_i \, \tau_i \, Y_i \, (\partial r_i / \partial a_i)} \;>\; 1 \quad \text{at}\; a_i = a_{req,i}$$

In words: at the required accuracy, the marginal cost of one more accuracy point exceeds the marginal labor saving from it. When this holds, $a_i^* < a_{req,i}$ and partial automation wins.

## 6. Practical estimation shortcuts

You usually can't fit a full scaling law for one client decision. The framework still works with shortcuts:

- **AI cost curve** — get three points from your vendor or your fine-tune logs: cost at low, medium, and target accuracy. Fit a power law $\kappa(a) = K_0 + k \cdot (1 - a)^{-\beta}$ with $\beta \in (1, 3)$. The exact $\beta$ doesn't matter much; the shape does.
- **Labor substitution ratio** — if you don't want to compute entropies, approximate $r(a)$ as a piecewise-linear function: $r(a_{human}) = 0$, $r(a_{req}) = 1$, linear in between. This loses the entropy nuance but preserves the qualitative result and is good enough for most decisions.
- **`a_req`** — derive from a cost-of-error model: `a_req = 1 - acceptable_error_rate = 1 - (acceptable_total_error_cost / (Y · per_error_cost))`. Don't accept "99% sounds right" without this derivation.
- **`a_human`** — sample 30 units, score them, compute. Takes a day. Worth it. Assuming `a_human = 1` is the single biggest source of bad automation decisions.

## 7. Worked numerical example

A hypothetical document-classification task at a mid-size firm:

| Variable | Value |
|---|---|
| $Y$ | 50,000 documents/year |
| $\tau$ | 4 minutes/doc |
| $w$ | $80/hour loaded |
| $\delta$ | 0.85 |
| $a_{req}$ | 0.97 |
| $a_{human}$ | 0.95 |
| $K_{fixed}$ | $40,000 |
| $k_{var}(a) = 0.02 \cdot (1-a)^{-1.5}$ | $/doc |

**No automation:** $80 \times (4/60) \times 50{,}000 \approx \$266{,}667$.

**Full automation at $a_{req} = 0.97$:** $40{,}000 + 0.02 \cdot (0.03)^{-1.5} \cdot 50{,}000 \approx 40{,}000 + 0.02 \cdot 192.5 \cdot 50{,}000 \approx \$232{,}500$. *Just* beats no-automation. The convex tail nearly eats the savings.

**Partial automation, search $a^*$:** at $a^* = 0.91$, $r \approx (0.91 - 0.95)/(0.97 - 0.95)$ — already negative because the AI is below the human baseline. Push $a^*$ to 0.96: $r = (0.96 - 0.95)/(0.97 - 0.95) = 0.5$. Residual labor = $[0.85 \cdot 0.5 + 0.15] \cdot 266{,}667 = 153{,}333$. AI cost = $40{,}000 + 0.02 \cdot (0.04)^{-1.5} \cdot 50{,}000 = 40{,}000 + 0.02 \cdot 125 \cdot 50{,}000 = 165{,}000$. Total: $\$318{,}333$. **Worse than full** — partial loses here because $a_{human}$ is so close to $a_{req}$ that the partial-automation regime can't get $r$ high enough without also paying near-full AI cost.

Lesson the worked example exists to teach: when `a_human` is already close to `a_req`, the room for partial automation collapses. The framework still gives the right answer — full automation here — but the "partial usually wins" intuition needs the human-vs-required gap to be wide. Run all three regimes, every time. Don't shortcut to the modal answer.

## 8. Empirical results from the paper

Across 420 computer-vision-exposed tasks in O*NET, with task structure from GPT-4o analysis and required accuracy from a 3,778-respondent expert survey, the framework's headline numbers:

- **89% of CV-exposed labor is *not* fully automated** in the cost-minimum solution under current cost structures.
- Partial automation is the **modal** outcome — not a stepping stone, a stable equilibrium.
- AI-as-a-Service (which lowers $K_{fixed}$ per user via amortization across customers) shifts more tasks into the partial-or-full automation regime, but does not eliminate the no-automation tail.

Use these as priors when sanity-checking your own runs. If your portfolio of tasks comes out 80% full-automation, you've probably under-priced the convex AI cost or over-stated $a_{human}$.
