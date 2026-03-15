# Council Skill — Setup Guide

## Prerequisites

### 1. Codex CLI (for debug mode)

**Install:**
```bash
# If not installed:
npm install -g @openai/codex
# Or via Homebrew:
brew install codex
```

**Authenticate (OAuth):**
```bash
codex login
```
This opens a browser for ChatGPT OAuth. Your subscription token is stored
in `~/.codex/auth.json` or OS keyring.

**Verify:**
```bash
codex --version
codex exec -m gpt-5.4 -s read-only "Say hello"
```

**Configuration** (`~/.codex/config.toml`):
```toml
model = "gpt-5.4"
```

### 2. Gemini API Key (for design mode)

**Get a key:**
1. Go to https://aistudio.google.com/apikey
2. Create or select a project
3. Generate an API key

**Set environment variable:**

Add to your shell profile (`~/.zshrc` or `~/.bashrc`):
```bash
export GEMINI_API_KEY="your-key-here"
```

**Verify:**
```bash
curl -s "https://generativelanguage.googleapis.com/v1beta/models/gemini-3.1-pro-preview:generateContent?key=$GEMINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"contents":[{"parts":[{"text":"Say hello"}]}]}' | jq -r '.candidates[0].content.parts[0].text'
```

### 3. Required CLI tools

- `jq` — for parsing Gemini JSON responses
  ```bash
  brew install jq  # macOS
  ```

- `codex` — OpenAI Codex CLI (see above)

---

## Optional Configuration

### Custom model overrides

Set environment variables to override default models:

```bash
export COUNCIL_CODEX_MODEL="gpt-4o"                        # default
export COUNCIL_GEMINI_MODEL="gemini-3.1-pro-preview"  # default
```

### Timeout configuration

Default timeouts:
- Codex CLI: 120 seconds (via Bash tool timeout parameter)
- Gemini API: 60 seconds (via curl --max-time)

Override with environment variables:
```bash
export COUNCIL_CODEX_TIMEOUT=120
export COUNCIL_GEMINI_TIMEOUT=60
```

---

## Troubleshooting

### Codex says "not authenticated"
Run `codex login` to re-authenticate via OAuth.

### Gemini returns 403
Your API key may be invalid or the model may not be available in your region.
Check https://aistudio.google.com/apikey and verify the key is active.

### Gemini returns 429 (rate limit)
Free tier is limited to ~5-10 RPM. Wait a moment and retry, or upgrade to
a paid plan in Google AI Studio.

### Codex hangs
Kill with Ctrl+C. The skill has a 120s timeout, but if the CLI hangs,
it will fall back to Claude-only analysis.

### Large context gets truncated
Both models have ~1M token context windows, but practical limits are lower.
Keep context under 30,000 characters. For larger codebases, split into
focused sub-questions.

---

## Cost Estimates

| Mode | Approximate cost per call |
|------|--------------------------|
| Debug (Codex only) | $0.01-0.05 depending on context size |
| Design (Gemini only) | $0.01-0.03 (free tier may cover it) |
| Council (both) | $0.02-0.08 combined |

These are rough estimates. Actual costs depend on input/output token counts.
Monitor usage in OpenAI Dashboard and Google AI Studio.
