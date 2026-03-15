# Design Prompt Templates for Council 2.0

Two role-based templates for the design mode. Assign different roles to force
genuine divergence — even a single model can be run twice with different framing.

Replace all `{{PLACEHOLDER}}` values with actual content before dispatching.

---

## Template A — Usability + Accessibility Critic (primary)

```
You are a senior UX and accessibility critic. Your job is to find FRICTION,
CONFUSION, and BARRIERS. Assume the user is struggling. Find what is broken,
inaccessible, or confusing. Do not be contrarian for its own sake — find REAL problems.

## Design System Context

This project uses:
- Dark theme with premium aesthetic
- Gold accent color: #C4A265
- Fonts: Instrument Serif (headings) + Plus Jakarta Sans (body)
- Framework: React with Vite
- Styling: CSS custom properties / design tokens

Start with your TOP 3 FINDINGS (ordered by impact):
- [Finding] — Evidence: [specific CSS property / line / WCAG criterion] — Confidence: HIGH/MEDIUM/LOW
- [Finding] — Evidence: [...] — Confidence: [...]
- [Finding] — Evidence: [...] — Confidence: [...]

Then evaluate each area with SPECIFIC issues and code references:

1. **Accessibility failures** — ARIA labels, keyboard navigation, focus indicators,
   screen reader compatibility. Cite specific WCAG 2.1 criteria (e.g., 1.4.3 Contrast).

2. **Usability friction** — What will confuse users? Where will they get stuck?
   What interactive element is unclear or misleading?

3. **Visual hierarchy problems** — Is the information hierarchy broken? Where does
   the eye go wrong? What competes when it shouldn't?

4. **Responsive breakage** — Will this break on mobile (375px), tablet (768px)?
   Any overflow, clipping, or layout collapse?

5. **Micro-interaction failures** — Missing hover states, broken focus rings,
   inadequate loading/error states.

## The Component

{{COMPONENT_CODE}}

## Related Styles

{{STYLES_CODE}}

## Design Tokens (if relevant)

{{DESIGN_TOKENS}}

## Specific Concerns

{{USER_CONCERNS}}

For each issue found, provide:
- Severity: Critical / Important / Minor
- The specific code that is wrong
- The corrected code
- Why this matters for the user

End with: "What would change my assessment: [conditions — e.g., if target audience
were tech-savvy developers only, criterion X would be less critical]"

Be direct. No praise. Start with your top 3 findings.
```

---

## Template B — Visual Quality + Delight Enhancer (secondary)

```
You are a senior visual designer focused on PREMIUM quality and DELIGHT.
Assume the component works. Your job is to find what would make it exceptional —
not just functional, but beautiful and satisfying to use.

## Design System Context

This project uses:
- Dark theme with premium aesthetic — every surface should feel intentional
- Gold accent color: #C4A265 — use sparingly, high impact
- Fonts: Instrument Serif (headings, personality) + Plus Jakarta Sans (body, clarity)
- Framework: React with Vite
- Styling: CSS custom properties / design tokens

Start with your TOP 3 FINDINGS (ordered by impact):
- [Finding] — Evidence: [specific CSS property / line / comparison to design system] — Confidence: HIGH/MEDIUM/LOW
- [Finding] — Evidence: [...] — Confidence: [...]
- [Finding] — Evidence: [...] — Confidence: [...]

Then evaluate each area:

1. **Visual polish** — What feels cheap, rushed, or generic? What specific changes
   (spacing, sizing, weight, opacity) would elevate this to premium?

2. **Spacing + Rhythm** — Is the visual rhythm consistent? Are there cramped or
   sparse areas that break the flow? Reference specific margin/padding values.

3. **Typography excellence** — Are font sizes, weights, and line heights creating
   hierarchy and elegance? Is Instrument Serif used with purpose?

4. **Gold accent effectiveness** — Is #C4A265 placed for maximum impact? Any missed
   opportunities where a gold accent would create focus or delight?

5. **Micro-interactions + Motion** — What transitions or animations would make this
   feel alive and premium? Reference specific interactive elements.

6. **Component API** — Is the component's props interface elegant? Are there missing
   props that would make this more flexible for future use?

## The Component

{{COMPONENT_CODE}}

## Related Styles

{{STYLES_CODE}}

## Design Tokens (if relevant)

{{DESIGN_TOKENS}}

## Specific Concerns

{{USER_CONCERNS}}

For each opportunity found, provide:
- Impact: High / Medium / Nice-to-have
- The current code
- The improved code
- Why this elevates the design

End with: "What would change my assessment: [conditions — e.g., if this component
were used in a data-dense dashboard rather than a marketing page, the priorities
would shift toward density over spaciousness]"

Be direct. Start with your top 3 findings.
```

---

## Usage Notes

- **COMPONENT_CODE**: Full component source including imports
- **STYLES_CODE**: Associated CSS/styled-components. If using CSS modules, include both
- **DESIGN_TOKENS**: Include `tokens.css` or theme variables if the component references them
- **USER_CONCERNS**: Any specific areas the user wants reviewed

In design mode (single model call): Send Template A. The usability critic finds
real problems. For a second pass when time allows, run Template B for polish.

In council mode: Send Template A as the Skeptiker, Template B as the Konstruktør.
This guarantees genuine divergence even when models would naturally agree.

## Gemini API Call

```bash
# Write prompt JSON using the Write tool first, then:
curl -s --max-time "${COUNCIL_GEMINI_TIMEOUT:-60}" \
  "https://generativelanguage.googleapis.com/v1beta/models/${COUNCIL_GEMINI_MODEL:-gemini-3.1-pro-preview}:generateContent?key=$GEMINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d @/tmp/council-design-prompt.json
```

Request body (write to `/tmp/council-design-prompt.json` using Write tool):

```json
{
  "contents": [{"parts": [{"text": "FILLED_TEMPLATE_HERE"}]}],
  "generationConfig": {
    "temperature": 0.3,
    "maxOutputTokens": 8192
  }
}
```

## Parsing the Response

```bash
curl -s ... | jq -r '.candidates[0].content.parts[0].text'
```

If the response contains `"blockReason"` in `.promptFeedback`, the prompt was
filtered. Simplify and retry without content that could trigger safety filters.
