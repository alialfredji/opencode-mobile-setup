# Daily Workflow

```
iPhone → Moshi/Blink → mosh to Mac → auto-attaches tmux → run opencode
```

| Situation | What happens |
|-----------|-------------|
| Switch apps on iPhone | mosh reconnects automatically when you return |
| Cellular → WiFi (or back) | mosh handles the network change seamlessly |
| Close the terminal app entirely | tmux keeps the session alive on your Mac |
| Reopen terminal and connect | back in your session, OpenCode still running |
| Mac reboots | tmux-continuum restores your session layout automatically |

---

## Session Management

tmux has three levels of organisation:

```
Session  (named container — survives disconnect and Mac reboots)
  └── Window  (like a browser tab — switch with Ctrl+B 1/2/3)
        └── Pane  (split view within a window)
```

### The default: one session, multiple windows

The script auto-attaches you to a session called `main` on every connection. The cleanest way to organise work inside it is with **windows** — one per project or task:

```bash
Ctrl+B  C        # new window
Ctrl+B  ,        # rename it (e.g. "opencode", "git", "logs")
Ctrl+B  1/2/3    # switch to window by number
Ctrl+B  W        # visual list of all windows — tap to jump (great on phone)
Ctrl+B  &        # kill current window
```

### Multiple sessions (project isolation)

Use separate sessions when you want completely independent environments — for example, two different codebases running OpenCode simultaneously:

```bash
tmux new -s projectA          # create a named session
tmux new -s projectB
tmux ls                        # list all running sessions
tmux attach -t projectA        # attach to a specific session
Ctrl+B  $                      # rename current session
Ctrl+B  (  /  )               # switch to previous/next session
tmux kill-session -t name      # kill a session
```

When you open a **second Moshi connection**, you can attach it to a different session — giving you two independent views into your Mac at the same time.

### Panes (two things visible at once)

Split a window into panes to see OpenCode output and a shell side by side:

```bash
Ctrl+B  %        # split vertically (left/right)
Ctrl+B  "        # split horizontally (top/bottom)
Ctrl+B  O        # cycle between panes
Ctrl+B  X        # kill current pane
```

With mouse mode on (set in your `.tmux.conf`), you can **tap any pane** on the phone screen to switch to it.

### When to use which

| Goal | Use |
|------|-----|
| Multiple tasks in one project | Windows inside `main` |
| Two completely separate projects | Two named sessions |
| Watch output while running commands | Panes side by side |
| Two Moshi connections simultaneously | Two sessions, one per connection |
