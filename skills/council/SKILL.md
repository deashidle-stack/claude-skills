---
name: Council 2.0
description: >
  Multi-model council for debugging, design review, and second-opinion research.
  Dispatches tasks to external AI models (Codex/GPT for debugging, Gemini for
  design polish and research) with role-based framing that forces genuine divergence,
  then synthesizes with explicit confidence scoring and divergence-first output.
  Use when the user asks to "run council", "get a second opinion", "debug with codex",
  "review design with gemini", "council review", "peer review this", "multi-model review",
  or wants external model perspectives on code, architecture, or design decisions.
---

# Council 2.0 — Multi-Model Advisory Skill

External AI models provide **reasoning and recommendations only**. Claude performs ALL
code modifications. Never let external model output execute directly.

**Core philosophy (from Vera-brain warroom research):** Divergence is the output, not a
problem to resolve. When advisors disagree, surface the disagreement prominently and let
the user decide. Never flatten meaningful disagreement into false consensus.

## Modes

Detect mode from user intent. If ambiguous, ask.

| Mode | Trigger | Models | Purpose |
|------|---------|--------|---------|
| `debug` | Bug, error, failing test, unexpected behavior | Codex (GPT) + Claude | Forensic root cause vs. systemic risk analysis |
| `design` | UI polish, frontend review, UX feedback, visual QA | Gemini Pro + Claude | Usability/accessibility critic vs. visual quality enhancer |
| `council` | "Full council", complex decisions, architecture, research | Both + Claude as Chair | Parallel Skeptiker/Konstruktør analysis → blind review → synthesis |

---

## Phase -1 — Pre-flight Check

Before any work, verify tool availability:

```bash
which codex 2>/dev/null && echo "Codex OK ($(codex --version 2>&1))" || echo "MISSING: codex CLI"
[ -n "$GEMINI_API_KEY" ] && echo "Gemini key OK" || echo "MISSING: GEMINI_API_KEY"
which jq 2>/dev/null && echo "jq OK" || echo "MISSING: jq (brew install jq)"
```

If a required tool is missing for the chosen mode:
- **Debug mode needs:** codex CLI + authentication
- **Design mode needs:** GEMINI_API_KEY + jq
- **Council mode needs:** ALL of the above

If only one tool is available, offer to run in single-model mode. If none are
available, tell the user what to install (see `references/setup.md`) and offer
Claude-only analysis as fallback.

---

## Phase 0 — Context Gathering + Question Sharpening

Before calling any external model, gather context AND sharpen the question.

### Step 1: Gather evidence
1. **Identify scope** — What files, components, or errors are relevant?
2. **Read the code** — Use Read/Grep/Glob to collect the actual source
3. **Collect evidence** — Error messages, screenshots, logs, test output, git diff

### Step 2: Sharpen the question (CRITICAL)

Do NOT dispatch a vague question. Write the question as a **specific, testable claim**:

- Bad: "Is this approach good?"
- Good: "Does the current auth middleware correctly handle token expiry when the refresh token is also expired, or does it silently fail and return a stale session?"

Define scope explicitly before dispatching:
```
In scope: [specific files, components, behavior]
Out of scope: [what you are NOT asking about — prevents drift]
```

A sharp question makes divergence meaningful. Vague questions produce vague consensus.

### Step 3: Build context payload

Build as a single string. Include file paths, line numbers, and actual code.
External models have no filesystem access — give them everything.

For large contexts, write the prompt to a temp file and pipe it. This avoids
shell argument length limits and heredoc delimiter collisions:

```bash
cat /tmp/council-prompt.txt | codex exec -m "${COUNCIL_CODEX_MODEL:-gpt-5.4}" -s read-only -
```

**Context size limit:** Keep under 200,000 characters (~50K tokens) per model call.
If larger, split into focused sub-questions.

---

## Mode: Debug (Codex)

### When to use
Bugs, errors, failing tests, type errors, race conditions, unexpected behavior,
performance issues, or any situation where "it should work but doesn't."

### Role-based framing

Assign distinct roles to force genuine divergence:
- **Forensic analyst** — What is the exact root cause? Trace the specific failure path.
- **Systemic risk analyst** — What else could go wrong? What does this bug reveal about broader fragility?

Even if you only have one model, run it twice with these different framings.

### Workflow

1. **Gather + Sharpen** — Collect error, stack trace, code, and write a sharp testable question
2. **Call Codex** — Run via CLI in forensic analyst role (see Calling Codex section)
3. **Verify** — Critically evaluate Codex's analysis. Check the code yourself. Codex can hallucinate about code it hasn't seen.
4. **Implement** — Apply the fix. Only changes Claude has verified.
5. **Test** — Run tests/build to confirm the fix works
6. **Report** — Summarize: root cause, what Codex found, what was changed

### Calling Codex

Use `codex exec` in read-only sandbox mode. The model should analyze, not modify.

```bash
codex exec -m "${COUNCIL_CODEX_MODEL:-gpt-5.4}" -s read-only "PROMPT_HERE"
```

For code review specifically:
```bash
codex review --uncommitted "Focus on: SPECIFIC_ISSUE"
codex review --base main "Review for bugs in the authentication flow"
```

**Prompt template** — Load from `references/debug-prompt.md` and fill placeholders.

If Codex CLI fails or hangs (>120s timeout), fall back to reporting what you know
and debug with Claude's own capabilities. Do NOT retry endlessly.

---

## Mode: Design (Gemini)

### When to use
Frontend code review, UI/UX polish, accessibility audit, responsive design check,
CSS architecture review, component API design, or visual QA.

### Role-based framing

- **Usability + accessibility critic** — What is confusing, inaccessible, or broken for users? Focus on friction, WCAG violations, keyboard nav, contrast.
- **Visual quality + delight enhancer** — What would make this feel premium, polished, and delightful? Focus on spacing, hierarchy, micro-interactions, aesthetic.

These roles pull in opposite directions and surface different issues.

### Workflow

1. **Gather + Sharpen** — Collect component code, styles, design tokens, screenshots if available
2. **Call Gemini** — Via Google AI Studio API (see Calling Gemini section below)
3. **Evaluate** — Review Gemini's suggestions against project conventions and design system
4. **Implement** — Apply approved improvements. Skip suggestions that conflict with project style (dark theme, gold accents, premium feel)
5. **Verify** — Preview changes, check responsive behavior
6. **Report** — Summarize: what was reviewed, suggestions accepted/rejected, changes made

### Calling Gemini

Use curl to Google AI Studio API with the GEMINI_API_KEY environment variable.

```bash
curl -s --max-time "${COUNCIL_GEMINI_TIMEOUT:-60}" \
  "https://generativelanguage.googleapis.com/v1beta/models/${COUNCIL_GEMINI_MODEL:-gemini-3.1-pro-preview}:generateContent?key=$GEMINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d @/tmp/council-gemini-prompt.json
```

For the request body, write JSON to `/tmp/council-gemini-prompt.json` first using
the Write tool (avoids shell escaping issues with code content):

```json
{
  "contents": [{"parts": [{"text": "PROMPT_HERE"}]}],
  "generationConfig": {"temperature": 0.3, "maxOutputTokens": 8192}
}
```

**Prompt template** — Load from `references/design-prompt.md` and fill placeholders.

Parse the response JSON: `.candidates[0].content.parts[0].text`

If the API call fails (rate limit, auth error, timeout), report the error clearly
and offer to proceed with Claude-only analysis.

---

## Mode: Council (Full)

### When to use
Architecture decisions, complex refactoring, research questions, high-stakes changes,
or any time the user wants multiple perspectives.

### Role assignment (MANDATORY)

Do not send both advisors the same neutral prompt. Assign adversarial roles:

| Advisor | Role | Mindset | What they find |
|---------|------|---------|----------------|
| **Skeptiker** (Codex) | Assumes the approach will fail | What are the risks, gaps, edge cases, fatal flaws? | Reasons NOT to proceed, or what must change |
| **Konstruktør** (Gemini) | Assumes the approach will succeed | What makes this work brilliantly? What is underestimated? | Opportunities, strengths, path to excellent execution |

**Why this works:** Even if both models would naturally agree, role framing guarantees
different perspectives. This is not deception — it is structured adversarial reasoning.
The Chair (Claude) then resolves the tension. Unenforced independence produces echo chambers.

### The Three-Stage Pipeline

**Stage 1 — Parallel Opinion Collection**

Dispatch to BOTH Codex and Gemini simultaneously. **Make both Bash tool calls
in a single response** so they run in parallel. Each gets the same context and
sharp question, but different role instructions. They work independently.

**Stage 2 — Blind Cross-Review**

Present both responses to Claude, anonymized as "Advisor A (Skeptiker)" and
"Advisor B (Konstruktør)". Claude evaluates each response:

For each advisor:
| Criterion | Question | Score 1-5 |
|-----------|----------|-----------|
| Evidence quality | Does it cite specific code, lines, files, or test output? | |
| Specificity | Does it reference actual code vs. speaking generally? | |
| Completeness | Does it address the full scope of the sharp question? | |
| Feasibility | Can these suggestions be implemented without side effects? | |
| Novelty | Does it surface insights Claude didn't already have? | |

**Same-answer test:** Before proceeding, ask: "Are these responses essentially the same?"
- If YES → flag: ⚠️ Low divergence detected. Both advisors converged. Either strong consensus OR shared blind spot. Consider re-running with explicit contrarian framing.
- If NO → proceed to Stage 3

**Disagreement protocol:**
When advisors disagree, do NOT immediately adjudicate. First steelman BOTH positions:
1. What is the strongest version of Skeptiker's argument?
2. What is the strongest version of Konstruktør's argument?
3. What specific evidence would resolve the disagreement?
4. Can the code be read to determine who is right?
5. If still unresolved → **escalate to user, do not force a verdict**

**Hard rule: Never normalize disagreement into false consensus.**

**Stage 3 — Chair Synthesis**

First, classify the session:

**Case A — Strong Consensus** (both advisors agree, HIGH confidence):
→ Brief synthesis. High-confidence action plan. Move fast.
→ CONFIDENCE: 2/2 advisors agree → HIGH

**Case B — Live Disagreement** (advisors genuinely disagree on core question):
→ DO NOT RESOLVE. Surface the disagreement prominently.
→ Show both positions with evidence. Let user decide.
→ Provide a decision framework, not a forced verdict.
→ CONFIDENCE: Fundamental disagreement → LOW — USER DECISION REQUIRED

**Case C — Partial Overlap** (agree on diagnosis, disagree on solution):
→ Synthesize the diagnosis (high confidence).
→ Surface solution divergence (user decides on approach).
→ CONFIDENCE: 2/2 agree on diagnosis → MEDIUM — solution approach: USER DECISION

Then produce the Council Report (see Output Format below).

### Implementation

```
┌─────────────────┐
│  Phase 0:        │
│  Gather + Sharpen│
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌──────────┐ ┌───────────┐
│ Skeptiker│ │Konstruktør│  ← Stage 1: Parallel, different roles
│  (Codex) │ │  (Gemini) │
└────┬─────┘ └─────┬─────┘
     │             │
     ▼             ▼
┌─────────────────────┐
│  Claude: Blind eval  │  ← Stage 2: Same-answer test + steelman
│  + Same-answer test  │
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  Chair Classification│  ← Stage 3: Case A / B / C
│  + Synthesis         │
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  Implement (Claude)  │
└─────────────────────┘
```

Prompt templates: Load from `references/council-synthesis.md`.

---

## Critical Rules

1. **External models NEVER modify code.** They advise. Claude implements.
2. **Verify before implementing.** External models hallucinate. Read the actual code.
3. **Respect project conventions.** Dark theme, gold accents (#C4A265), Instrument Serif + Plus Jakarta Sans, premium feel. Reject suggestions that violate the design system.
4. **Divergence is the output.** If models disagree, surface the disagreement. Do NOT paper over it. Disagreement is valuable signal.
5. **Timeout handling.** Codex CLI: 120s timeout. Gemini API: 60s timeout. Fail gracefully.
6. **Cost awareness.** Council mode costs ~3x a single call. Use debug/design modes for focused tasks. Reserve full council for complex decisions.
7. **Audit trail.** For council mode, use the Write tool to save advisor responses and synthesis to `.council/` in the git project root (`git rev-parse --show-toplevel`). Never include API keys in saved files. Add `.council/` to `.gitignore`.
8. **Sharp questions only.** Never dispatch a vague question. If you cannot write a specific, testable question, sharpen it first. The quality of the council output is bounded by the quality of the question.

---

## Output Format

Always report results in this structure:

```
## Council 2.0 Report: [MODE]

### Confidence
[CONFIDENCE: 2/2 agree → HIGH | 1/2 agree → MEDIUM | Fundamental disagreement → LOW — USER DECISION REQUIRED]

### Question
[The sharp, testable question that was dispatched — NOT the vague original]

### Advisor A — Skeptiker
**Top findings:**
- [Finding 1] — Evidence: [file:line / test output / doc] — Confidence: HIGH/MEDIUM/LOW
- [Finding 2] — Evidence: [...] — Confidence: [...]
- [Finding 3] — Evidence: [...] — Confidence: [...]

**What would change this assessment:** [specific conditions]

### Advisor B — Konstruktør
**Top findings:**
- [Finding 1] — Evidence: [...] — Confidence: HIGH/MEDIUM/LOW
- [Finding 2] — Evidence: [...] — Confidence: [...]
- [Finding 3] — Evidence: [...] — Confidence: [...]

**What would change this assessment:** [specific conditions]

### Divergence [if any — make this prominent]
⚠️ **Advisors disagree on [X]:**
- Skeptiker: [position + evidence]
- Konstruktør: [position + evidence]
- Chair's assessment: [who is right and why — OR "USER DECISION REQUIRED"]

### Consensus
- [Point 1] — 2/2 agree → implement with HIGH confidence
- [Point 2] — 2/2 agree → implement with HIGH confidence

### What Both Missed (Chair's independent findings)
[Anything Claude found that neither advisor mentioned]

### Action Plan
1. [Specific action] — Source: Consensus / Skeptiker / Konstruktør / Chair — Confidence: HIGH/MEDIUM/LOW
2. [Specific action]
3. [Specific action]
```

---

## Setup

See `references/setup.md` for authentication and environment configuration.

**Required:**
- `codex` CLI installed and authenticated (`codex login`)
- `GEMINI_API_KEY` environment variable set (Google AI Studio key)

**Optional:**
- `COUNCIL_CODEX_MODEL` — Override Codex model (default: `gpt-5.4`)
- `COUNCIL_GEMINI_MODEL` — Override Gemini model (default: `gemini-3.1-pro-preview`)
- `COUNCIL_CODEX_TIMEOUT` — Codex timeout in seconds (default: 120)
- `COUNCIL_GEMINI_TIMEOUT` — Gemini timeout in seconds (default: 60)

**Do NOT use council for:** Simple typos, formatting, dependency updates, or
anything with a single obvious answer. Council is for ambiguous, high-stakes,
or multi-faceted problems where adversarial perspectives add value.
