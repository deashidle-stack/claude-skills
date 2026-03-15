# Claude Skills — by Deveras

Public Claude Code skills built by [Andreas Hidle](https://deveras.no) / Deveras.

---

## Skills

### Council 2.0

Multi-model advisory with **adversarial role-based framing** and **divergence-first synthesis**.

Instead of asking two models the same question and hoping they disagree, Council 2.0 assigns roles that *guarantee* genuine divergence:

- **Skeptiker** (GPT-5.4 via Codex CLI) — Assumes failure. Finds risks, gaps, fatal flaws.
- **Konstruktør** (Gemini 3.1 Pro) — Assumes success. Finds opportunities, underestimated strengths.

Claude acts as **Chair**, classifies the session (strong consensus / live disagreement / partial overlap), and synthesizes — **never flattening disagreement into false consensus**.

**Three modes:**
| Mode | When to use |
|------|-------------|
| `debug` | Bug, error, failing test, unexpected behavior |
| `design` | UI/UX review, frontend polish, accessibility audit |
| `council` | Architecture decisions, research, high-stakes choices |

**Key features:**
- Phase 0 question-sharpening — forces a specific, testable question before dispatch
- Top 3 findings upfront per advisor, with evidence citations and confidence per claim
- Same-answer test — flags low divergence (consensus OR shared blind spot)
- Case A/B/C synthesis — never forces a verdict when advisors genuinely disagree
- Steel-man requirement — "What would change my assessment?"
- Audit trail saved to `.council/` in project root

---

## Installation

### Via Plugin Marketplace (recommended)

```
/plugin marketplace add deashidle-stack/claude-skills
/plugin install council@deveras-skills
```

### Manual

```bash
git clone https://github.com/deashidle-stack/claude-skills.git
cp -r claude-skills/skills/council ~/.claude/skills/
```

---

## Requirements

**For debug mode (Codex / GPT-5.4):**
```bash
npm install -g @openai/codex
codex login   # OAuth via ChatGPT subscription
```

**For design mode (Gemini 3.1 Pro):**
```bash
# Get a key at https://aistudio.google.com/apikey
export GEMINI_API_KEY="your-key-here"   # add to ~/.zshrc
```

**For council mode:** Both of the above + `jq` (`brew install jq`).

See [`skills/council/references/setup.md`](skills/council/references/setup.md) for full setup guide.

---

## Usage

Trigger Council 2.0 by saying things like:

- "Run council on this architecture decision"
- "Debug this with Codex"
- "Get a second opinion on this component"
- "Multi-model review"
- "Council review this PR"

---

## Philosophy

Inspired by Perplexity's Model Council and the Vera-brain warroom protocols.

> "Reliability doesn't only come from a stronger single model, but from triangulating across multiple strong models and making disagreements visible rather than hidden."

Divergence is the output, not a problem to resolve.

---

## License

MIT — use freely, attribution appreciated.
