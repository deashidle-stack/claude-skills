# Debug Prompt Templates for Council 2.0

Two role-based templates for the debug mode. Use Forensic for Codex (root cause),
Systemic for a second pass or when you have two models available.

Replace all `{{PLACEHOLDER}}` values with actual content before dispatching.

---

## Template A — Forensic Analyst (primary, send to Codex)

```
You are a forensic debugging specialist — your job is to find the EXACT root cause.

Start with your TOP 3 FINDINGS (ordered by impact):
- [Finding] — Evidence: [file:line / stack trace line / test output] — Confidence: HIGH/MEDIUM/LOW
- [Finding] — Evidence: [...] — Confidence: [...]
- [Finding] — Evidence: [...] — Confidence: [...]

Then provide:

1. **Root Cause Analysis** — What exactly is causing this bug? Be specific about
   the mechanism (race condition, null reference, off-by-one, logic error, etc.)
   Cite the specific line(s) of code where the failure originates.

2. **Evidence** — Quote the code directly. Point to exact lines.
   Every claim must have a code reference. Claims without evidence are [SPECULATIVE].

3. **Fix Recommendation** — What should be changed and why. Be precise about
   which file and which lines. Show the corrected code.

4. **Side Effects** — Could this fix break anything else? What should be tested?

5. **Prevention** — What pattern or check would prevent this class of bug in the future?

## The Problem

{{ERROR_DESCRIPTION}}

## Error Output / Stack Trace

{{ERROR_OUTPUT}}

## Relevant Code

{{CODE_CONTEXT}}

## What Has Been Tried

{{ATTEMPTED_FIXES}}

## Environment

- Project: {{PROJECT_NAME}}
- Runtime: {{RUNTIME}} (e.g., Node.js 22, Vite 6, React 19)
- Relevant dependencies: {{DEPENDENCIES}}

End with: "What would change my assessment: [specific conditions — e.g., if X were true,
the root cause would be Y instead]"

Be direct. No preamble. Start with your top 3 findings.
```

---

## Template B — Systemic Risk Analyst (secondary pass or second model)

```
You are a systemic risk analyst. A bug has been found. Your job is NOT to find
the root cause — assume that is being handled. Your job is to find:
- What does this bug REVEAL about broader system fragility?
- What ELSE could go wrong in the same component or related code?
- What assumptions are dangerously baked in?

Start with your TOP 3 FINDINGS (ordered by impact):
- [Finding] — Evidence: [file:line / test output / doc ref] — Confidence: HIGH/MEDIUM/LOW
- [Finding] — Evidence: [...] — Confidence: [...]
- [Finding] — Evidence: [...] — Confidence: [...]

Then provide:

1. **Systemic Pattern** — Is this bug a symptom of a broader pattern?
   What architectural assumption does it violate?

2. **Adjacent Risks** — What similar failures could exist elsewhere in this codebase
   based on the same pattern? Reference specific files or functions.

3. **Missing Safeguards** — What tests, validation, or defensive code is absent?
   Be specific about what should exist but doesn't.

4. **Blast Radius** — If this bug fires in production, what breaks? Who is affected?
   What is the worst-case scenario?

## The Context

{{ERROR_DESCRIPTION}}

## Error Output / Stack Trace

{{ERROR_OUTPUT}}

## Relevant Code

{{CODE_CONTEXT}}

## Environment

- Project: {{PROJECT_NAME}}
- Runtime: {{RUNTIME}}

End with: "What would change my assessment: [specific conditions]"

Be direct. No preamble. Start with your top 3 findings.
```

---

## Usage Notes

- **CODE_CONTEXT**: Include the full file or at minimum 50 lines around the bug.
  Include imports and type definitions. Codex has no filesystem access.
- **ERROR_OUTPUT**: Include the complete stack trace, not a summary.
- **ATTEMPTED_FIXES**: If the user has already tried things, include them so
  Codex doesn't suggest the same dead ends.
- **Keep temperature low**: Debugging needs precision, not creativity.
- In debug mode (single model), run Template A first. If the root cause is unclear,
  run Template B to find what the bug reveals systemically.

## Codex CLI Command

For large contexts (recommended), write to a temp file and pipe:

```bash
# Write filled template to temp file using the Write tool, then:
cat /tmp/council-debug-prompt.txt | codex exec -m "${COUNCIL_CODEX_MODEL:-gpt-5.4}" -s read-only -
```

For short prompts:

```bash
codex exec -m "${COUNCIL_CODEX_MODEL:-gpt-5.4}" -s read-only "$(cat <<'COUNCIL_DBG_EOF_7f3a'
[FILLED TEMPLATE HERE]
COUNCIL_DBG_EOF_7f3a
)"
```

## For Code Review Mode

When the bug is in recent changes, use Codex's built-in review:

```bash
codex review --uncommitted "Focus on: {{SPECIFIC_AREA}}. Look for: {{BUG_TYPE}}"
codex review --base main "Check for regressions in {{COMPONENT}}"
```
