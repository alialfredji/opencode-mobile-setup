# What the Script Does

### Step 1 — Preflight checks
Verifies macOS, Homebrew, Tailscale CLI presence, and that you're signed into Tailscale. Exits with a clear error if anything is missing.

### Step 2 — Sudo access
Requests sudo once and keeps it alive in the background for the duration of the script.

### Step 3 — Enable Remote Login (SSH)
Turns on macOS's built-in SSH server. Equivalent to:

**System Settings → General → Sharing → Remote Login → ON**

Verifies that `sshd` is actually running after enabling.

### Step 4 — SSH keepalive + hardening
Appends to `/etc/ssh/sshd_config` (idempotent — safe to re-run):

| Setting | Value | Purpose |
|---------|-------|---------|
| `ClientAliveInterval` | `60` | Server pings client every 60 s to keep the connection alive |
| `ClientAliveCountMax` | `10` | Tolerates up to 10 missed pings (~10 min of silence) before dropping |
| `PermitRootLogin` | `no` | Blocks root SSH login |
| `AllowUsers` | your username | Whitelist — only your account can SSH in |
| `MaxAuthTries` | `3` | Rate-limits failed login attempts |

### Step 5 — SSH key setup
- Generates an `ed25519` key pair at `~/.ssh/id_ed25519` (skipped if one already exists)
- Adds the public key to `~/.ssh/authorized_keys` so your iPhone authenticates with it
- Sets `PasswordAuthentication no` — only key-based auth allowed from this point
- Restarts sshd to apply all settings from steps 4 and 5

At the end of the script, your full public key is printed for easy copy-paste into your iOS terminal app.

### Step 6 — Install tmux and mosh
Installs two tools via Homebrew (skipped if already installed):

- **tmux** — terminal multiplexer: keeps sessions alive after disconnect
- **mosh** — mobile shell: UDP-based protocol that survives network switches, cellular drops, and iOS app suspension

### Step 7 — Auto-attach tmux on SSH login
Appends to `~/.zshrc`:

```bash
if [[ -n "$SSH_CONNECTION" ]] && [[ -z "$TMUX" ]]; then
  tmux new-session -A -s main
fi
```

Every SSH or mosh connection automatically lands you in (or creates) a tmux session named `main`. OpenCode runs inside this session.

### Step 8 — tmux configuration
Writes `~/.tmux.conf` if it doesn't already exist (never overwrites an existing config). Sets:

- **Mouse support** — scroll with your finger on the phone screen
- **50,000 line scrollback** — review long OpenCode output without losing history
- **Fast escape key** — 10 ms instead of 500 ms default; critical for vim/neovim
- **Window numbering from 1** — easier to reach on a phone keyboard
- **[tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect)** — saves your tmux layout; survives Mac reboots
- **[tmux-continuum](https://github.com/tmux-plugins/tmux-continuum)** — auto-saves every 15 min and auto-restores on boot

> **One manual step after first run:** open tmux and press `Ctrl+B` then `I` (capital I) to install the plugins. Takes ~10 seconds.

### Step 9 — Sleep / wake settings
Configures power management for AC power (MacBook battery behaviour is unaffected):

- `womp 1` — Wake on network access: a magic packet wakes the Mac from deep sleep
- `ttyskeepawake 1` — Mac stays awake while any SSH/mosh session is active; sleeps normally when you disconnect

> Your existing `remote-on` / `remote-off` aliases remain available for fully disabling sleep during long sessions.

### Step 10 — SSH config entry
Appends to `~/.ssh/config`:

```
Host mac-local
    HostName <your-tailscale-ip>
    User <your-username>
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 60
    ServerAliveCountMax 5
```

After this, `ssh mac-local` works from any device that has your private key. Blink Shell users can type `mosh mac-local` directly.
