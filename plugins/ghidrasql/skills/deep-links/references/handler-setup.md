# Setting Up the `ghidrasql://` Click Handler

## Register per-user OS handler

```bash
ghidrasql link register       # install ghidrasql:// handler for current user
ghidrasql link status         # inspect current handler registration
ghidrasql link unregister     # remove handler (restores any prior handler)
ghidrasql instances           # list live Ghidra GUI LibGhidraHost instances
```

Per-OS registration locations:
- **Windows**: `HKCU\Software\Classes\ghidrasql` (no admin required)
- **Linux**: `~/.local/share/applications/ghidrasql-handler.desktop` + `xdg-mime default`
- **macOS**: `~/Applications/GhidraSQLHandler.app`

## How clicking a link works

1. The OS invokes `ghidrasql link open -- "<uri>"`.
2. `ghidrasql` validates the URI and reads per-PID discovery records published by running `LibGhidraHostPlugin` GUI instances (`%LOCALAPPDATA%\libghidra\instances\` on Windows, `${XDG_RUNTIME_DIR:-~/.cache}/libghidra/instances/` on Unix).
3. If one running Ghidra GUI matches `(project, project_name, program)` or `sha256`, `ghidrasql` calls `UiService/NavigateUi` over loopback HTTP to jump immediately and bring the requested view to front.
4. If multiple instances match ambiguously, `link open` lists their PIDs and refuses to guess (pass `--pid <n>` to choose).
5. If no matching GUI is running and the URI includes `project`, `project_name`, and `program` (with `GHIDRA_INSTALL_DIR` set), `link open` launches Ghidra GUI via `--gui`, waits for `LibGhidraHostPlugin`, and navigates. Pass `--no-launch` to disable auto-launch.

## Terminal tips

- **Windows Terminal**: add `"safeUriSchemes": ["ghidrasql"]` to `settings.json` to skip the confirmation prompt on click.
- **Shell quoting**: always wrap `ghidrasql://...` URIs in quotes when invoking `ghidrasql link open` manually so `&` is not interpreted by the shell.
