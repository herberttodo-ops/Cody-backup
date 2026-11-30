# DisposableStack is not defined Error

## Symptoms
- OpenClaw gateway crashes immediately on startup
- Systemd shows restart loop with increasing restart counter
- Error in logs: `DisposableStack is not defined`
- `node --version` shows v22.22.3 or similar

## Root Cause
Node.js v22.22.3 is technically within OpenClaw's stated requirements (`>=22.22.3 <23`) but lacks the ES2024 `DisposableStack` feature that OpenClaw v2026.11.12+ uses. The feature was not fully available until later Node versions.

## Fix

### Option 1: Upgrade to Node v26 (Recommended)
Download and install Node v26+ which has full DisposableStack support:

```bash
# Download Node v26
cd /tmp
curl -fsSL "https://nodejs.org/dist/v26.13.1/node-v26.13.1-linux-x64.tar.xz" -o node-v26.tar.xz
tar -xf node-v26.tar.xz

# Sync to local node installation
rsync -a /tmp/node-v26.13.1-linux-x64/ ~/.local/node/

# Verify
~/.local/node/bin/node --version  # v26.13.1
~/.local/node/bin/node -e "console.log('DisposableStack:', typeof DisposableStack !== 'undefined')"  # true
```

### Option 2: Update systemd service environment
If your Node is installed in a different location, update the service PATH:

```bash
# Check current node path
which node

# Edit service if needed
systemctl --user edit openclaw-gateway.service
```

### Restart OpenClaw
```bash
# Stop any running gateway
systemctl --user stop openclaw-gateway.service
pkill -9 -f "openclaw"
sleep 3

# Recover any stale locks if needed
openclaw gateway recover-lock --confirm <confirmation>

# Start fresh
systemctl --user start openclaw-gateway.service

# Verify
sleep 5
curl -s http://localhost:18789/health
```

## Verification
```bash
# Check logs for successful startup
journalctl --user -u openclaw-gateway --since "1 minute ago"

# Should show progress through startup phases without DisposableStack error
```

## Prevention
- Monitor OpenClaw release notes for Node version requirements
- Test DisposableStack availability after any Node update: `node -e "console.log(typeof DisposableStack)"`
- Keep local Node installation (~/.local/node/) updated ahead of system Node

## Related
- [Node Version Upgrade Guide](node-version-upgrade.md) — General Node upgrade procedures
- [Main Troubleshooting Skill](../SKILL.md) — Complete OpenClaw troubleshooting guide
