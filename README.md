# OpenCode Mobile Setup

One script that sets up your Mac so you can run [OpenCode](https://opencode.ai) from your iPhone.

- For people who want to keep coding with OpenCode on their Mac while away from it.
- Tailscale lets you reach your Mac from anywhere, with no port forwarding or static IP.
- mosh keeps the connection alive when you switch networks or apps.
- tmux keeps OpenCode running when you disconnect.
- SSH key login, so you never type your Mac password on a phone keyboard.

Status: personal setup, last updated February 2026. macOS only.

## Quick start

You need [Homebrew](https://brew.sh) and the standalone Tailscale `.pkg` (not the App Store version, which has no `tailscale` command). Details: [docs/setup.md](docs/setup.md).

On your Mac:

```bash
git clone https://github.com/alialfredji/opencode-mobile-setup.git
cd opencode-mobile-setup
chmod +x setup-remote-access.sh
./setup-remote-access.sh
```

The script asks for your Mac password once and takes 2 to 5 minutes.
At the end it prints your Tailscale IP and SSH public key.

After the first run, open `tmux` and press `Ctrl+B` then `I` to install the tmux plugins.

On your iPhone:

1. Install Tailscale and sign in with the same account.
2. Install a terminal app with mosh support, such as Moshi or Blink Shell.
3. Add your Mac as a host with its Tailscale IP and your Mac username.
4. Connect and run `opencode`.

Full steps per app: [docs/iphone-setup.md](docs/iphone-setup.md).

## Usage

```
iPhone -> terminal app -> mosh to Mac -> tmux session "main" -> opencode
```

- Every SSH or mosh login lands in the same tmux session, called `main`.
- `Ctrl+B D`: detach and leave everything running.
- `Ctrl+B [`: scroll mode (press `q` to exit).
- Close the app any time. Reconnect and OpenCode is still running.

## How it works

The script turns on Remote Login (SSH), hardens SSH and sets up key login.
It installs tmux and mosh with Homebrew and makes SSH logins attach to tmux.
It writes a `~/.tmux.conf` only if you don't have one.
It sets the Mac to wake on network and stay awake while a session is open (on AC power).
Step by step: [docs/what-the-script-does.md](docs/what-the-script-does.md).

## Docs

- [docs/setup.md](docs/setup.md): prerequisites and ways to run the script.
- [docs/what-the-script-does.md](docs/what-the-script-does.md): each of the 10 steps.
- [docs/iphone-setup.md](docs/iphone-setup.md): Tailscale and terminal apps on iOS.
- [docs/daily-workflow.md](docs/daily-workflow.md): daily use and tmux sessions, windows and panes.
- [docs/ssh-keys.md](docs/ssh-keys.md): SSH keys and iOS apps.
- [docs/troubleshooting.md](docs/troubleshooting.md): useful commands and common problems.
