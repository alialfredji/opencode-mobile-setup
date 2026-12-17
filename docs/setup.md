# Setup

## Prerequisites

You need two things installed before running the script. The script checks for both and will exit with a clear error if either is missing.

### 1. Homebrew

Open Terminal and run:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Follow the prompts. When it finishes, close and reopen Terminal.

### 2. Tailscale (standalone version)

> **Important:** Install the **standalone .pkg**, not the App Store version.
> The App Store version is sandboxed and doesn't expose the `tailscale` CLI that the script requires.

1. Go to **[pkgs.tailscale.com/stable/#macos](https://pkgs.tailscale.com/stable/#macos)**
2. Download the `.pkg` file
3. Open it and follow the installer
4. When macOS asks to allow the Tailscale system extension: go to **System Settings → Privacy & Security → Allow**
5. Tailscale.app will open — sign in or create a free account (Personal plan is free, no credit card)
6. In Terminal, confirm it's working:
   ```bash
   tailscale status
   ```
   You should see your machine listed as connected.

---

## Running the Script

**Option A — download and run directly:**

```bash
curl -fsSL https://raw.githubusercontent.com/alialfredji/opencode-mobile-setup/main/setup-remote-access.sh -o setup-remote-access.sh
chmod +x setup-remote-access.sh
./setup-remote-access.sh
```

**Option B — clone this repo:**

```bash
git clone https://github.com/alialfredji/opencode-mobile-setup.git
cd opencode-mobile-setup
chmod +x setup-remote-access.sh
./setup-remote-access.sh
```

The script will ask for your Mac password once (for sudo) and keeps it alive internally — you won't be prompted again mid-run.

**Expected runtime:** 2–5 minutes (most of the time is Homebrew installing tmux and mosh).
