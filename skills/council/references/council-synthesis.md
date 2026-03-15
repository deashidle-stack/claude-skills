# Council 2.0 — Full Council Synthesis Template

Used in council mode (Stage 3) when Claude acts as Chair to synthesize
responses from Skeptiker (Codex) and Konstruktør (Gemini).

**Core principle:** Divergence is the output, not a problem to resolve.
Never flatten meaningful disagreement into false consensus.

---

## Stage 1: Dispatch Template

Send the SAME context and question to both models, but with DIFFERENT roles.

### Skeptiker prompt wrapper (send to Codex)

```
You are the Skeptiker — a rigorous devil's advocate and risk analyst.

Your role: Assume this approach is FLAWED. Find the risks, gaps, edge cases,
and fatal flaws. Argue for the more cautious position. Do not be contrarian
for its own sake — find REAL problems with REAL evidence.

## Context

{{SHARED_CONTEXT}}

## Question

{{QUESTION}}

## Your output format

Start with your TOP 3 FINDINGS (ordered by impact):
- [Finding] — Evidence: [specific file:line / test output / doc ref] — Confidence: HIGH/MEDIUM/LOW
- [Finding] — Evidence: [...] — Confidence: [...]
- [Finding] — Evidence: [...] — Confidence: [...]

Then expand on each finding with specific code references and reasoning.

For every claim, cite specific evidence. Claims without evidence must be
marked [SPECULATIVE].

Rate your confidence per finding: HIGH (certain), MEDIUM (likely but unverified),
LOW (speculative).

End with: "What would change my assessment: [specific conditions that would
make you MORE positive about this approach]"

Be direct. No preamble. Start with your top 3 findings.
```

### Konstruktør prompt wrapper (send to Gemini)

```
You are the Konstruktør — a senior engineer focused on finding the path to
excellent execution.

Your role: Assume this approach CAN SUCCEED. Find what makes it work
brilliantly, what is underestimated, what opportunities are being missed,
and what would make this excellent. Do not be blindly positive — find REAL
strengths with REAL evidence.

## Context

{{SHARED_CONTEXT}}

## Question

{{QUESTION}}

## Your output format

Start with your TOP 3 FINDINGS (ordered by impact):
- [Finding] — Evidence: [specific file:line / test output / doc ref] — Confidence: HIGH/MEDIUM/LOW
- [Finding] — Evidence: [...] — Confidence: [...]
- [Finding] — Evidence: [...] — Confidence: [...]

Then expand on each finding with specific code references and reasoning.

For every claim, cite specific evidence. Claims without evidence must be
marked [SPECULATIVE].

Rate your confidence per finding: HIGH (certain), MEDIUM (likely but unverified),
LOW (speculative).

End with: "What would change my assessment: [specific conditions that would
make you MORE concerned about this approach]"

Be direct. No preamble. Start with your top 3 findings.
```

---

## Stage 2: Blind Cross-Review

After receiving both responses, Claude evaluates them — keeping Skeptiker/Konstruktør
labels, since the roles are known, but evaluating content on its merits.

### Evaluation checklist (per advisor)

| Criterion | Question | Score 1-5 |
|-----------|----------|-----------|
| Evidence quality | Does it cite specific code, files, lines, test output? | |
| Specificity | Does it reference actual code vs. speaking in generalities? | |
| Completeness | Does it address the full scope of the sharp question? | |
| Feasibility | Can these suggestions be implemented without side effects? | |
| Novelty | Does it surface insights Claude didn't already have? | |

### Same-answer test (MANDATORY before Stage 3)

Ask: "Are these responses essentially the same, just worded differently?"

- **If YES:** ⚠️ Low divergence detected. Either strong consensus OR shared blind spot.
  Note this in the report. Consider whether a contrarian re-run would add value.
- **If NO:** Proceed to Stage 3. The divergence is the valuable signal.

### Disagreement amplification protocol

When advisors disagree, do NOT immediately adjudicate. First:

1. **Steelman Skeptiker:** What is the strongest possible version of their concern?
2. **Steelman Konstruktør:** What is the strongest possible version of their optimism?
3. **Evidence check:** Read the actual code to determine who is right (if possible)
4. **Resolution test:** Can this be resolved with facts? Or is it a genuine values/tradeoffs disagreement?
5. **If unresolved → escalate to user.** Do not force a verdict.

**Hard rule: Never normalize disagreement. Unresolved disagreement surfaces to user.**

---

## Stage 3: Session Classification

Before writing the report, classify the session:

**Case A — Strong Consensus**
Both advisors agree on the core finding, both HIGH or MEDIUM confidence.
→ Brief synthesis. High-confidence action plan. Move fast.
→ Banner: `CONFIDENCE: 2/2 advisors agree → HIGH`

**Case B — Live Disagreement**
Advisors genuinely disagree on the core question (not just details).
→ DO NOT RESOLVE. Surface both positions with evidence.
→ Provide a decision framework, not a forced verdict.
→ Banner: `CONFIDENCE: Fundamental disagreement → LOW — USER DECISION REQUIRED`

**Case C — Partial Overlap**
Advisors agree on diagnosis, disagree on solution/approach.
→ Synthesize the diagnosis with HIGH confidence.
→ Surface solution divergence. Let user choose approach.
→ Banner: `CONFIDENCE: Diagnosis agreed → MEDIUM — solution approach: USER DECISION`

---

## Stage 3: Synthesis Output Format

```markdown
## Council 2.0 Report: {{MODE}}

### Confidence
{{CONFIDENCE BANNER — one of the three Case banners above}}

### Question
{{THE SHARP, TESTABLE QUESTION THAT WAS DISPATCHED — not the vague original}}

---

### Skeptiker's Analysis
**Top findings:**
- [Finding 1] — Evidence: [file:line / test output] — Confidence: HIGH/MEDIUM/LOW
- [Finding 2] — Evidence: [...] — Confidence: [...]
- [Finding 3] — Evidence: [...] — Confidence: [...]

**What would change this assessment:** [conditions from advisor]

**Chair's evaluation:** [Evidence quality: X/5 | Specificity: X/5 | Novelty: X/5]

---

### Konstruktør's Analysis
**Top findings:**
- [Finding 1] — Evidence: [file:line / test output] — Confidence: HIGH/MEDIUM/LOW
- [Finding 2] — Evidence: [...] — Confidence: [...]
- [Finding 3] — Evidence: [...] — Confidence: [...]

**What would change this assessment:** [conditions from advisor]

**Chair's evaluation:** [Evidence quality: X/5 | Specificity: X/5 | Novelty: X/5]

---

### ⚠️ Divergence [include only if advisors disagree — make this prominent]

**Advisors disagree on: [specific claim or decision]**

| | Skeptiker | Konstruktør |
|-|-----------|-------------|
| Position | [X] | [Y] |
| Evidence | [cite] | [cite] |
| Confidence | HIGH/MED/LOW | HIGH/MED/LOW |

**Chair's assessment:**
- [Who is right and why — with evidence from code/docs]
- OR: **USER DECISION REQUIRED** — Both positions are defensible. Here is the trade-off: [frame the decision]

---

### Consensus (both agree)
- [Point 1] — 2/2 agree → implement with HIGH confidence
- [Point 2] — 2/2 agree → implement with HIGH confidence

---

### What Both Missed (Chair's independent findings)
[Anything Claude found by reading the code that neither advisor mentioned.
If nothing: "No additional gaps identified."]

---

### Action Plan
1. [Specific action] — Source: Consensus/Skeptiker/Konstruktør/Chair — Confidence: HIGH/MED/LOW
2. [Specific action] — Source: [...] — Confidence: [...]
3. [Specific action] — Source: [...] — Confidence: [...]

[If USER DECISION REQUIRED items exist:]
### Decision Required
**[Decision point]:**
- Option A (Skeptiker): [what this means in practice]
- Option B (Konstruktør): [what this means in practice]
- Recommendation: [Chair's lean, if any, with reasoning — or "No lean — your call"]
```

---

## Audit Trail

In council mode, save the full exchange for transparency. Use the Write tool
(not bash echo) to avoid shell escaping issues and to keep API keys out of
bash history:

```
# Determine project root
PROJECT_ROOT=$(git rev-parse --show-toplevel 2>/dev/null || echo ".")
TIMESTAMP=$(date +%Y%m%d-%H%M%S)

# Use the Write tool to save each file:
# - ${PROJECT_ROOT}/.council/${TIMESTAMP}-skeptiker.md
# - ${PROJECT_ROOT}/.council/${TIMESTAMP}-konstruktor.md
# - ${PROJECT_ROOT}/.council/${TIMESTAMP}-synthesis.md
```

**IMPORTANT:** Never include API keys, auth tokens, or the raw curl commands
in audit trail files. Only save the prompts sent and responses received.

Add `.council/` to `.gitignore` — these are working files, not source code.

---

## When to Escalate to User

Always escalate when:
- Advisors fundamentally disagree on approach (not just details)
- A recommendation would require significant refactoring
- The question touches business logic or product decisions
- Confidence is LOW on any critical recommendation
- Either advisor surfaces a risk that was not anticipated
- The same-answer test triggers (both advisors converged — consider re-running)
