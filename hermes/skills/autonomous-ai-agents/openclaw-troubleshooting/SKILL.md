---
name: openclaw-troubleshooting
description: "Troubleshoot and fix OpenClaw startup failures, migration issues, and database lock problems."
version: 1.1.0
author: Hermes Agent
platforms: [linux]
metadata:
  hermes:
    tags: [openclaw, troubleshooting, migration, nodejs, database, repair]
---

# OpenClaw Troubleshooting

Fix OpenClaw when it won't start, crashes on startup, or displays "Legacy session store requires migration" errors.

## Quick Fixes (try in order)

### 1. Legacy Session Store Migration

**Symptom:** Error message: `"Legacy session store requires migration: /home/herby/.openclaw/agents/main/sessions/sessions.json"`

**Fix:**
```bash
# First check Node.js version (must be >=22.22.3)
node --version

# Migrate: This runs the fix and migrates all legacy state
openclaw doctor --fix
```

**What gets migrated:**
- Session store (JSON → SQLite)
- Plugin catalogs (JSON → SQLite)
- TUI last-session pointers
- Config audit logs
- Crestodian audit logs
- Workspace attestations
- Model credentials

---

### 2. Node.js Version Too Old

**Symptom:** Error on startup: `"Node.js >=22.22.3 <23, >=24.15.0 <25, or >=25.9.0 is required"`

**Also check:** if the error is `DisposableStack is not defined` the Node version is in range but too old; v22.x lacked it even at 22.23.2, so install Node v26 instead (see `references/disposablestack-error.md`).

**Fix without sudo (local install):**
```bash
# Download and extract newer Node locally
cd /tmp
curl -fsSL "https://nodejs.org/dist/v22.23.2/node-v22.23.2-linux-x64.tar.xz" -o node.tar.xz
tar -xf node.tar.xz

# Use local Node instead of system Node
export PATH="/tmp/node-v22.23.2-linux-x64/bin:$PATH"

# Verify
node --version

# Now run OpenClaw
doctor --fix
openclaw
```

**Alternative with apt (requires sudo):**
```bash
sudo apt update
sudo apt upgrade -y nodejs
```

---

### 3. Database Locked / Another Gateway Running

**Symptom:** Error: `"another Gateway owns that state directory"` or database locked errors.

**Symptom (crash loop):** Gateway crashes on startup with restart counter climbing rapidly (>1000). Check `journalctl --user -u openclaw-gateway` for `live-owner` errors or stale lock references.

**Fix - Kill zombie processes:**
```bash
# Find what's holding the database
fuser ~/.openclaw/state/openclaw.sqlite

# Kill any OpenClaw/Node processes
pkill -9 -f "openclaw"
pkill -9 node

# Wait for processes to die
sleep 3

# Verify database is free
fuser ~/.openclaw/state/openclaw.sqlite
# Should return nothing ("No processes using file")

# Clear stale lock files that survive crashes
rm -f ~/.openclaw/tmp/openclaw-1000/*.lock

# Now retry migration
openclaw doctor --fix
```

**Fix - Recover locks via CLI (when zombie PIDs still hold state):**
```bash
# Step 1: Check status and get confirmation code
openclaw gateway recover-lock --json
# → Returns "confirmation": "<hex-string>"

# Step 2: Confirm recovery (only if NO other gateway is actually running)
openclaw gateway recover-lock --confirm <hex-string> --json
# → {"recovered": true, "removed": N}
```

---

### 4. Start After Migration

Once `doctor --fix` succeeds:

```bash
# Normal start
openclaw

# Or background/detached
openclaw > ~/.openclaw/logs/openclaw.log 2>&1 &

# Use local Node version if system Node is incompatible
export PATH="/tmp/node-v22.23.2-linux-x64/bin:$PATH"
openclaw
```

---

### 5. Telegram Bot Token Issues

**Symptom:** Gateway starts but Telegram channel exits immediately with:
```
[telegram] [default] Telegram bot token unauthorized for account "default"
(getMe returned 404 from Telegram; source: config token)
```

**Root Cause:** OpenClaw v2026.8.1 changed the config format from:
- OLD: `channels.telegram.botToken`
- NEW: `channels.telegram.accounts.default.botToken`

The `doctor --fix` migration updates the structure but **cannot unmask tokens** that were saved as `***` in the config file. The old masked token fails validation in the new format.

**Fix:**

**Step 1: Verify the token directly with Telegram API**
```bash
# Test the token before updating config — saves a restart cycle
curl -s "https://api.telegram.org/botYOUR_TOKEN_HERE/getMe"
# Must return: {"ok":true,"result":{"id":...,"is_bot":true,...}}
# If it returns 404, the token is invalid or the bot was deleted
```

**Step 2: Find the real token (if masked)**
```bash
# Check backup configs for unmasked token
python3 -c "
import json, glob
for backup in sorted(glob.glob('/home/herby/.openclaw/openclaw.json.bak*'), reverse=True):
    with open(backup) as f:
        config = json.load(f)
    token = config.get('channels', {}).get('telegram', {}).get('botToken', '')
    if token and not token.endswith('***'):
        print(f'Found token in: {backup}')
        print(f'Token: {token}')
        break
"
```

**Step 3: Update config with correct format**
```bash
openclaw config set channels.telegram.accounts.default.botToken "YOUR_REAL_TOKEN_HERE"
```

**Step 4: Restart gateway**
```bash
# The gateway MUST be restarted for token changes to take effect
# Option A: if running via systemd
systemctl --user restart openclaw-gateway.service

# Option B: if running manually
pkill -9 -f "openclaw" gateway
sleep 3
openclaw gateway

# Option C: kill old PID specifically
kill <PID>  # from ps aux | grep openclaw
sleep 3
openclaw gateway
```

**Step 5: Verify with probe (not just health endpoint)**
```bash
# The /health endpoint only checks the gateway process, NOT channel connectivity
curl -s http://localhost:18789/health
# → {"ok":true}  (gateway is running — does NOT mean Telegram works)

# Use --probe to actually test the Telegram channel
openclaw channels status --probe
# Should show: running, connected, transport:just now, bot:@YourBotName
```

---

## Multiple Agents Migration Gotcha

**Problem:** `openclaw doctor --fix` only migrates the agent you run it from. If you have multiple agents (e.g., `main`, `claude-code`, `kimi`), each has its own `sessions.json` and each may need migration.

**Fix:** Check all agents for legacy sessions:
```bash
# Check which agents have legacy sessions
ls ~/.openclaw/agents/*/sessions/sessions.json

# Check stability logs for which agent is failing
grep -r "agents/" ~/.openclaw/logs/stability/*.json | grep "session store requires migration"

# The error message tells you WHICH agent:
# "Legacy session store requires migration: /home/herby/.openclaw/agents/CLAU..."
#                                                    ^^^^^^^^^^^
#                                                    This agent needs migration

# If doctor refuses to migrate because a gateway owns the state:
# 1. Stop the gateway
systemctl --user stop openclaw-gateway.service
# 2. Kill any remaining processes
pkill -9 -f "openclaw"
sleep 3
# 3. Run doctor
openclaw doctor --fix
# 4. Restart
systemctl --user start openclaw-gateway.service
```

---

## Orphan Session Files

**Symptom:** After migration, doctor reports "Found 2707 orphan transcript files" in `~/.openclaw/agents/main/sessions/`.

**Meaning:** These `.jsonl` files are no longer referenced by the new SQLite session store. They are dead weight.

**Fix (optional cleanup):**
```bash
# Archive orphans by renaming (reversible)
for f in ~/.openclaw/agents/main/sessions/*.jsonl; do
  mv "$f" "$f.orphan.$(date +%Y%m%d)"
done
```

Or leave them — they do not block startup.

---

## Gateway Runs But Control UI Shows "Did Not Start"

**Symptom:** `ps aux` shows the gateway process running. Port responds with HTML. But the page shows "Control UI did not start" and the JS bundle never loads.

**Causes & Fixes:**
1. **Browser cache** — Hard refresh (Ctrl+Shift+R or Cmd+Shift+R)
2. **Service worker stale** — Open DevTools → Application → Service Workers → Unregister, then reload
3. **Asset version mismatch** — The gateway may have restarted with a different version but the browser still references old hashed JS/CSS files. Clear site data for `localhost:18789`.
4. **Check for JS console errors** — Open DevTools Console for module loading errors.

**Quick recovery:**
```bash
# Force a fresh page load that bypasses cache
curl -s -H "Cache-Control: no-cache" http://localhost:18789/ > /dev/null
# Then reload browser with Ctrl+Shift+R
```

---

## Gateway Down After a Hermes Update or Gateway Restart

A failed systemd unit can sit down for days with nothing alerting. When the user says Herby/OpenClaw "is not responding": `curl -s localhost:18789/health`, `ss -tlnp | grep 18789`, `systemctl --user status openclaw-gateway`, then clear stale locks (`openclaw gateway recover-lock`) and restart the unit. Do not run a second foreground `openclaw gateway` alongside systemd (two owners fight over the state dir). Confirm with `openclaw channels status --probe` after ~60s. OpenClaw heartbeat behavior is governed by `~/.openclaw/workspace/HEARTBEAT.md` and the heartbeat section of `AGENTS.md`, not `openclaw.json`; `openclaw system heartbeat last` shows whether the last run was silent.

## Gateway Boot Time Expectation

After restart, the gateway health endpoint (`curl localhost:18789/health`) does not respond until the full ~55–60s bootstrap completes: state schema check, config auth, session admission, spawn broker startup. The process runs through startup phases in the logs; wait for `gateway.server-start-import` and `sessions.admission` to finish before declaring it dead.

## Diagnostic Commands

### Check what processes are running:
```bash
ps aux | grep openclaw
ps aux | grep "node" | grep -v grep
```

### Check logs:
```bash
ls -la ~/.openclaw/logs/stability/
cat ~/.openclaw/logs/stability/openclaw-stability-*.json
```

### Check session files:
```bash
ls -la ~/.openclaw/agents/main/sessions/
```

### Check channel health (gateway can be up but channels broken):
```bash
openclaw channels status --probe
```
Shows per-channel errors (e.g., Telegram token unauthorized) even when gateway reports `{"ok":true}`.

### Check who holds the database lock:
```bash
fuser -v ~/.openclaw/state/openclaw.sqlite
```

---

## Session Recovery (if history was lost)

If you had to move `sessions.json` for migration, it's backed up to:
```bash
~/.openclaw/backup/sessions.json.bak.YYYYMMDD_HHMMSS
```

Session history is preserved during migration but the format changes from JSON to SQLite. The migration copies all data into the SQLite database.

---

## Common Error Patterns

| Error | Meaning | Fix |
|-------|---------|-----|
| `Legacy session store requires migration` | Old JSON format needs to become SQLite | `openclaw doctor --fix` |
| `Node.js >=22.22.3 required` | System Node too old | Use local Node binary (see #2) |
| `Another Gateway owns that state` | Zombie process holds database lock | Kill all node/openclaw processes |
| `Gateway startup failed` repeated | The failed process keeps crashing | Kill processes, check Node version, then migrate |
| `LLM request failed` (malformed tool call) | Model returns malformed tool calling responses | Switch primary model (see Model Switching section below) |

---

## LLM Request Failed — Model Malformed Tool Call

**Symptom:** Gateway running, Telegram connected, but messages fail with:
```
error=LLM request failed. rawError=Provider returned an incomplete or malformed tool call
model=moonshotai/kimi-k2.6 provider=openrouter
```

**Important:** This is a *model-side* bug, not an OpenClaw bug. The model is returning malformed responses when the gateway sends tool schemas.

**Known failing models:** `moonshotai/kimi-k2.6` on OpenRouter exhibits this with certain tool schemas.

> **Note:** This same error message can also appear when `estimatedPromptTokens` exceeds `promptBudgetBeforeReserve`. If the log shows `estimatedPromptTokens=348149 promptBudgetBeforeReserve=242144`, the issue is **context pressure** (accumulated session history), not a model bug. Check [Context Pressure](references/context-pressure-diagnosis.md) first before switching models.

### Diagnosis Steps

1. **Check gateway logs for the exact error:**
```bash
journalctl --user -u openclaw-gateway --since "10 minutes ago" 2>/dev/null | grep -E "LLM|error|model"
```

2. **Check which model is configured:**
```bash
openclaw agents list --json 2>/dev/null | python3 -c "import json,sys; print(json.load(sys.stdin)[0]['model'])"
```

3. **Test model directly via OpenRouter API** (bypass OpenClaw):
```bash
curl -s https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer YOUR_OPENROUTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "moonshotai/kimi-k2.6",
    "messages": [{"role":"user","content":"Hello"}],
    "tools": [{"type":"function","function":{"name":"test","description":"test","parameters":{"type":"object","properties":{}}}}],
    "max_tokens": 10
  }' 2>&1 | python3 -m json.tool | head -20
```

### Fix: Switch Primary Model

**Config path for default agent model:**
```bash
# Change primary model (applies dynamically — no gateway restart needed)
openclaw config set agents.defaults.model.primary "openrouter/moonshotai/kimi-k2.5"

# Verify
openclaw config get agents.defaults.model.primary
# → openrouter/moonshotai/kimi-k2.5

# Check agent picked it up
openclaw agents list --json | grep '"model"'
# → "model": "openrouter/moonshotai/kimi-k2.5"
```

### Recommended Models (OpenRouter)

| Model | Status | Notes |
|-------|--------|-------|
| `openrouter/moonshotai/kimi-k2.5` | ✅ Reliable | Fast, good tool support |
| `anthropic/claude-sonnet-4-6` | ✅ Excellent | Best reasoning, slightly slower |
| `anthropic/claude-haiku-3-5` | ✅ Fast | Good for simple tasks, cheaper |
| `openrouter/auto` | ⚠️ Variable | Routes to "best" — occasionally picks unstable models |
| `moonshotai/kimi-k2.6` | ❌ Buggy | Malformed tool calls with some tool schemas |

**Prevention:** Always configure fallback models:
```bash
openclaw config get agents.defaults.model.fallbacks
```
Ensure fallbacks include at least 2 reliable models.

---

## Context Pressure — Token Budget Exceeded

**Symptom:** Same `"LLM request failed"` error but logs show:
```
estimatedPromptTokens=348149 promptBudgetBeforeReserve=242144
```

**Root cause:** Accumulated session history (8,648+ files totaling 538MB). Even a short user prompt triggers the full history.

**Fix:** See [Context Pressure Diagnosis](references/context-pressure-diagnosis.md) for archiving sessions, starting fresh, and prevention.

---

## Preconditions Checklist

Before troubleshooting, verify:
- [ ] Node.js version compatible (check with `node --version`)
- [ ] No zombie processes holding the database (check with `fuser`)
- [ ] Can access `~/.openclaw/state/openclaw.sqlite` (not locked)
- [ ] Can write to `~/.openclaw/` directory

---

## Support Files

- See `references/` directory for detailed guides:
  - `references/context-pressure-diagnosis.md` — Token budget exceeded due to session accumulation
  - `references/node-version-upgrade.md` — Upgrading Node.js for OpenClaw
  - `references/llm-request-failed-errors.md` — Model-side errors and switching
  - `references/___LONG_STRING___.md` — Multi-agent migration example
  - `references/telegram-token-troubleshooting.md` — Telegram bot token issues
