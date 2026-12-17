# iPhone Setup

The script handles everything on the Mac side. These steps are on your iPhone.

### 1. Install Tailscale for iOS

[App Store → Tailscale](https://apps.apple.com/app/tailscale/id1470499037)

- Sign in with the **same account** you used on your Mac
- Tap **Allow** when iOS asks to add a VPN configuration
- Your Mac should appear in the Tailscale device list

### 2. Install a Terminal App

| App | Protocol | Best for | Cost |
|-----|----------|----------|------|
| **[Moshi](https://apps.apple.com/app/id6757859949)** | mosh (native) | OpenCode workflows, voice input, push notifications | Free + IAP |
| **[Blink Shell](https://apps.apple.com/app/blink-shell/id1594898306)** | mosh + SSH | Power users, VS Code integration | ~$20/yr |
| **[Termius](https://apps.apple.com/app/termius-ssh-client/id549039908)** | SSH only | Simple SSH, solid free tier | Free + Premium |
| **[Prompt 3](https://apps.apple.com/app/prompt-3/id1594420480)** | SSH only | Clean UI, one-time purchase | ~$15 |

Moshi is the best fit for OpenCode — it's designed specifically for AI coding agent workflows.

### 3. Add Your Mac as a Host

The script prints your Tailscale IP and full SSH public key at the end. Have those ready.

**In Moshi:**
1. Tap **+** → New Connection
2. Hostname: your Tailscale IP (or MagicDNS hostname if enabled)
3. Username: your Mac username
4. Auth: paste the public key printed by the script

**In Blink Shell:**
1. Settings → Hosts → **+**
2. Fill in Alias (`mac`), Hostname (Tailscale IP), User
3. Keys section: paste the public key printed by the script
4. Mosh Parameters → Server path:
   - Apple Silicon Mac: `/opt/homebrew/bin/mosh-server`
   - Intel Mac: `/usr/local/bin/mosh-server`

**In Termius:**
1. Keychain tab → **+ New Key** → Generate → ED25519 → save
2. Long-press the key → Export to host — or copy the public key and paste it into `~/.ssh/authorized_keys` on your Mac

### 4. Connect

Tap your saved host — you'll land directly in the tmux session. Then:

```bash
opencode
```
