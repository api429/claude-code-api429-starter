# Claude Code + API429 Starter Pack (`POST /v1/messages`)

## Try it offline

Check the Messages endpoint and confirm that a trailing /v1 is rejected.

```sh
python3 -B verify_claude_code_config.py
```

![Excerpt from the offline run](offline-preview.png)

[Open the guide](https://api429.com/integrations/claude-code?utm_source=github&utm_medium=readme&utm_campaign=claude-code-api429-starter&utm_content=quickstart)

**Claude Code в России через `ANTHROPIC_BASE_URL` — API429** / **Claude Code Custom Gateway (`ANTHROPIC_BASE_URL`) — API429**

Step-by-step setup and offline-verifiable configuration kit for running **Claude Code CLI** through the **API429** Anthropic Messages gateway (`https://gateway.api429.com`).

## Canonical Links & Documentation

- **RU Integration Guide:** [https://api429.com/integrations/claude-code](https://api429.com/integrations/claude-code?utm_source=github&utm_medium=readme&utm_campaign=claude-code-api429-starter&utm_content=guide)
- **EN Integration Guide:** [https://api429.com/en/integrations/claude-code](https://api429.com/en/integrations/claude-code?utm_source=github&utm_medium=readme&utm_campaign=claude-code-api429-starter&utm_content=guide)
- **Anthropic Provider Hub:** [https://api429.com/providers/anthropic](https://api429.com/providers/anthropic?utm_source=github&utm_medium=readme&utm_campaign=claude-code-api429-starter&utm_content=guide)
- **Claude API Pricing Comparison:** [https://api429.com/compare/claude-api-pricing](https://api429.com/compare/claude-api-pricing?utm_source=github&utm_medium=readme&utm_campaign=claude-code-api429-starter&utm_content=guide)
- **Model Catalog:** [https://api429.com/models](https://api429.com/models?utm_source=github&utm_medium=readme&utm_campaign=claude-code-api429-starter&utm_content=guide)

---

## Verified Claude 5.5 Token Rates on API429

| Model ID | API429 Input (per 1M tokens) | API429 Output (per 1M tokens) | Wire Contract | Recommended Role |
|---|---|---|---|---|
| `claude-sonnet-5-5` | **$0.60** | **$3.00** | `POST /v1/messages` | Daily interactive coding, multi-file edits, tool loops |
| `claude-opus-5-5` | **$1.20** | **$6.00** | `POST /v1/messages` | Deep architectural refactoring, complex debugging |

> **Payment & Test Balance Terms:** Russian bank card in the client dashboard, B2B bank transfer invoice with closing accounting documents, USDT and TON top-ups, and a **$10 test balance** for subscribing to our Telegram channel via [@api429bonus_bot](https://t.me/api429bonus_bot).

---

## Critical Endpoint & Authentication Rules

1. **Omit trailing `/v1` in `ANTHROPIC_BASE_URL`:**
   Set `ANTHROPIC_BASE_URL=https://gateway.api429.com` (without `/v1`). The Anthropic SDK and Claude Code CLI append `/v1/messages` automatically. Adding `/v1` to `ANTHROPIC_BASE_URL` results in a broken `/v1/v1/messages` path (`HTTP 404`).
2. **Credential variables (`ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN`):**
   - For standard `x-api-key` header authentication on `POST https://gateway.api429.com/v1/messages`, export `ANTHROPIC_API_KEY` (or configure `ANTHROPIC_AUTH_TOKEN` when your local Claude Code profile uses bearer token forwarding). Never commit live keys (`sk-...` or JWT tokens) into `.claude/settings.json` or repository files.
3. **Verify active session routing before sending repository context:**
   Run `/status` inside Claude Code right after launch to confirm the active base URL (`https://gateway.api429.com`) and selected model (`claude-sonnet-5-5` or `claude-opus-5-5`).

---

## Step-by-Step Setup

### 1. macOS / Linux / WSL (`bash` / `zsh`)

```bash
# Read your API429 credential silently without saving it to shell history
read -rs -p "API429 Key: " ANTHROPIC_API_KEY && echo
export ANTHROPIC_API_KEY
# Optional alias if your environment wrapper inspects ANTHROPIC_AUTH_TOKEN:
export ANTHROPIC_AUTH_TOKEN="$ANTHROPIC_API_KEY"

# Origin URL without trailing /v1 (Claude Code appends /v1/messages)
export ANTHROPIC_BASE_URL="https://gateway.api429.com"
export ANTHROPIC_MODEL="claude-sonnet-5-5"

# Validate your environment offline before starting Claude Code
python3 -B verify_claude_code_config.py

# Launch Claude Code
claude
```

### 2. Windows PowerShell

```powershell
$sec = Read-Host "API429 Key" -AsSecureString
$BSTR = [System.Runtime.InteropServices.Marshal]::SecureStringToBSTR($sec)
$env:ANTHROPIC_API_KEY = [System.Runtime.InteropServices.Marshal]::PtrToStringAuto($BSTR)
$env:ANTHROPIC_AUTH_TOKEN = $env:ANTHROPIC_API_KEY
[System.Runtime.InteropServices.Marshal]::ZeroFreeBSTR($BSTR)

$env:ANTHROPIC_BASE_URL = "https://gateway.api429.com"
$env:ANTHROPIC_MODEL = "claude-sonnet-5-5"

python -B .\verify_claude_code_config.py
claude
```

### 3. Project-Local `.claude/settings.json` Template (Zero Hardcoded Secrets)

Keep API keys in environment variables and commit only non-secret model and origin settings:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://gateway.api429.com",
    "ANTHROPIC_MODEL": "claude-sonnet-5-5",
    "ANTHROPIC_SMALL_FAST_MODEL": "claude-sonnet-5-5"
  }
}
```

---

## Offline Configuration Verifier (`verify_claude_code_config.py`)

Run the bundled Python 3.10+ stdlib verifier to validate `ANTHROPIC_BASE_URL` normalization, secret hygiene, token cost estimation (`claude-sonnet-5-5` at `$0.60/$3.00` and `claude-opus-5-5` at `$1.20/$6.00` per 1M tokens), and `Retry-After` header parsing with **zero network calls**:

```bash
python3 -B verify_claude_code_config.py
```
