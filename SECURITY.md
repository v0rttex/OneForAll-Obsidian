# Security and privacy

| | |
|---|---|
| Network | **None.** No requests, telemetry, analytics, self-updates or remote fonts and images. |
| Notes | Read to draw code blocks, headings and Canvas styles. Changed only when you run an insert tool or choose a Canvas style. |
| Files written | Its own `data.json`, and `vxShape` / `vxLine` fields in a `.canvas` file you style. |
| Clipboard | Written only when you ask to copy. Never read. |
| Device storage | Obsidian's local storage, for settings you keep on one device. |
| Code execution | No `eval`, no HTML injection, no other programs. On desktop, Electron's clipboard is the fallback if the browser clipboard refuses. |

When "smart copy" is on, copying a shell block that starts with `$ ` copies the commands without
prompts or output. Read commands before you run them.

## Reporting a vulnerability

Use **Security → Report a vulnerability** on the GitHub page. Please do not open a public issue for
security problems. Only the latest release receives fixes.
