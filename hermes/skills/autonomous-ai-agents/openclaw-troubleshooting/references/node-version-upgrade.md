# Node.js Version Upgrade for OpenClaw

## Context
OpenClaw requires specific Node.js versions. When the system Node is too old or too new, the gateway may fail to start or behave unpredictably.

## Quick Check
```bash
node --version
# OpenClaw 2026.8.x requires: >=22.22.3 <23, >=24.15.0 <25, or >=25.9.0 <26
# IMPORTANT: Even though v22.22.3 is in the supported range, OpenClaw v2026.11.x+
# uses DisposableStack which may not be fully available in v22.22.3.
# Prefer Node v26 (tested stable) when possible.

# Test DisposableStack before trusting the version string:
node -e "console.log('DisposableStack:', typeof DisposableStack !== 'undefined')"
```

## Installing Node.js Without Sudo

When you cannot modify system Node (no sudo access), install locally:

### Manual Download (recommended, fastest path)
```bash
cd /tmp
curl -fsSL "https://nodejs.org/dist/v26.13.1/node-v26.13.1-linux-x64.tar.xz" -o node.tar.xz
tar -xf node.tar.xz

# Verify DisposableStack before installing
/tmp/node-v26.13.1-linux-x64/bin/node -e "console.log('DisposableStack:', typeof DisposableStack !== 'undefined')"
# Must print: DisposableStack: true

# Install permanently (syncs to ~/.local/node, used by systemd service)
rsync -a /tmp/node-v26.13.1-linux-x64/ ~/.local/node/

# Verify
~/.local/node/bin/node --version  # v26.13.1
```

### Using `n` version manager (installs to ~/.n)
```bash
npm install -g n
export N_PREFIX=$HOME/.n
mkdir -p $N_PREFIX
n 26
export PATH="$N_PREFIX/bin:$PATH"
node --version  # v26.x
```

### Using apt (requires sudo)
```bash
sudo apt update
sudo apt upgrade -y nodejs
```

## Restarting OpenClaw After Node Change

**Important:** Changing Node version requires restarting the gateway process:

```bash
# Find running gateway
ps aux | grep openclaw | grep gateway

# Kill it
kill <PID>
sleep 3

# Start with new Node version in PATH
export PATH="$HOME/.n/bin:$PATH"
openclaw gateway

# Or use background mode properly:
openclaw gateway > /tmp/openclaw.log 2>&1 &
```

## Verification
```bash
# Check which node OpenClaw is using
ps aux | grep openclaw | grep gateway
# → Should show the path to the new Node binary

# Check version
node --version
npm --version
```
