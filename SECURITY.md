# Security and privacy

| | |
|---|---|
| Network | **None.** No requests, telemetry, analytics, self-updates or remote fonts and images. |
| Notes | Read to draw headings and Canvas styles, and to list recent notes and open tasks on the home screen. Their text changes only when you set a task status or add or style something on a Canvas. |
| Files | Creates the notes and folders you ask for. Names pasted screenshots after their note and moves a moved note's own pictures with it (both can be switched off). Saves its own `data.json`, `vxShape` / `vxLine` and similar fields in `.canvas` files you style, and the Daily notes folder setting when you rename that folder. |
| Clipboard | Written only when you ask to copy. Never read. |
| Device storage | Obsidian's local storage, for settings you keep on one device. |
| Code execution | No `eval`, no HTML injection, no other programs. On desktop, Electron's clipboard is the fallback if the browser clipboard refuses. |

When "smart copy" is on, copying a shell block that starts with `$ ` copies the commands without
prompts or output. Read commands before you run them.

## Reporting a vulnerability

Use **Security → Report a vulnerability** on the GitHub page. Please do not open a public issue for
security problems. Only the latest release receives fixes.
