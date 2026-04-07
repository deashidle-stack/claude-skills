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

### Production Readiness for Agent Workflows (April 2026)

Four skills codifying recent peer-reviewed and arXiv work into actionable Claude Code patterns. Each is grounded in a specific paper, designed to compose with the others, and built around the principle that **the dangerous edges of an agent workflow should be governed by deterministic code, not LLM judgment.**

| Skill | What it does | Primary source |
|---|---|---|
| **[`automation-intensity-decision`](skills/automation-intensity-decision/)** | Decide whether to automate a task fully, partially, or not at all — using a cost-minimization framework grounded in convex AI scaling laws and a labor-substitution model. Answers the prior question the other three skip: *should* this be automated, and at what intensity? | Li, Aboutorabi, Lyu, Qian, Fleming, Goehring, Thompson — *Economics of Human and AI Collaboration: When is Partial Automation More Attractive than Full Automation?* ([arXiv:2603.29121](https://arxiv.org/abs/2603.29121)) |
| **[`hierarchical-skill-extraction`](skills/hierarchical-skill-extraction/)** | Turn raw agent trajectories into a reusable, three-tier skill library (planning → functional → atomic) so agents get progressively more capable across runs without retraining. | Li et al. — *SkillX: Automatically Constructing Skill Knowledge Bases for Agents* ([arXiv:2604.04804](https://arxiv.org/abs/2604.04804)) |
| **[`human-delegation-provenance`](skills/human-delegation-provenance/)** | Design Ed25519 + RFC 8785 cryptographic provenance chains that prove every irreversible agent action was authorized by a specific human through a verifiable, offline-checkable chain of delegations. | Dalugoda — *HDP: A Lightweight Cryptographic Protocol for Human Delegation Provenance in Agentic AI Systems* ([arXiv:2604.04522](https://arxiv.org/abs/2604.04522)) |
| **[`audited-agent-handoff`](skills/audited-agent-handoff/)** | Design multi-agent workflows with deterministic validators and fail-stop audited handoffs at every irreversible frontier edge, so bad LLM outputs cannot reach production without an independent gate catching them. | Guan, Liu, Wu, Bahreini — *Exploring Robust Multi-Agent Workflows for Environmental Data Management* ([arXiv:2604.01647](https://arxiv.org/abs/2604.01647), PEARC 2026) |

**How they compose.** The four answer four questions in order: *should we?* (automation-intensity-decision) → *how capable?* (hierarchical-skill-extraction) → *who authorized?* (human-delegation-provenance) → *is the output safe?* (audited-agent-handoff). Use them together when the stakes warrant it; ignore them when they don't.

Each skill includes a `SKILL.md` (the progressive-disclosure entry point) and a `references/` directory with schemas, algorithms, and worked examples that the skill body loads on demand. These patterns underpin how I think about agent workflows at [Everform](https://everform.ai) — production readiness for agent workflows.

---

## Installation

### Via Plugin Marketplace (recommended)

```
/plugin marketplace add deashidle-stack/claude-skills
/plugin install council@deveras-skills
/plugin install automation-intensity-decision@deveras-skills
/plugin install hierarchical-skill-extraction@deveras-skills
/plugin install human-delegation-provenance@deveras-skills
/plugin install audited-agent-handoff@deveras-skills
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
