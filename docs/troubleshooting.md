# Useful commands and troubleshooting

## Useful Commands

```bash
# Detach from tmux (leave everything running in background)
Ctrl+B  D

# Scroll mode — use your finger to scroll when mouse is on
Ctrl+B  [      (press q to exit)

# Manually save tmux layout (tmux-resurrect)
Ctrl+B  Ctrl+S

# Manually restore saved layout
Ctrl+B  Ctrl+R

# Keep Mac fully awake on AC (your alias)
remote-on

# Let Mac sleep normally again
remote-off
```

---

## Troubleshooting

**"Connection refused" when connecting**
- Check Remote Login is still on: System Settings → General → Sharing → Remote Login
- Verify sshd is running: `pgrep sshd` (should return a PID)

**Mosh says "mosh-server not found"**
- In your terminal app's host config, set the mosh-server path explicitly:
  - Apple Silicon: `/opt/homebrew/bin/mosh-server`
  - Intel: `/usr/local/bin/mosh-server`

**Can't connect at all**
- Verify Tailscale is active on both Mac and iPhone
- Both devices should appear at [login.tailscale.com](https://login.tailscale.com)
- Try pinging the Tailscale IP from your phone's terminal app: `ping <tailscale-ip>`

**tmux plugins didn't install after first run**
- Open a tmux session: `tmux`
- Press `Ctrl+B` then `I` (capital I)
- Wait ~10 seconds, then press Enter

**Mac fell asleep before you could connect**
- Run `remote-on` at the start of any long session to prevent sleep entirely
- `ttyskeepawake` only prevents sleep while a session is already active — it can't wake a Mac that already slept
- `womp` (wake on network) handles cold-start wake via Tailscale magic packet
