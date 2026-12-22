---
name: deep-links
description: "Make GUI-connected Ghidra answers clickable with ghidrasql:// deep links and navigate Ghidra's GUI via LibGhidraHost. Use for functions, addresses, strings, types, or symbols the user may want to open in Ghidra, or explicit navigation requests. For a known fully headless target, answer with plain names and addresses: no deep links and no remark about omitting them."
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
---

## The Contract (read first, apply every time)

0. **Connection context comes first.** For a known fully headless target, do not query `deep_links`, emit `ghidrasql://` links, probe navigation, enable its gate, or suggest registering a handler. Use plain symbol names and addresses without remarking on links or their omission.
   If context is unknown, check `SELECT get_ui_context_json();` once: `available: true` means GUI-connected; `available: false` means headless.
1. **Generate links only with SQL** — from `deep_links`, alone or joined to the table you are listing. Never hand-craft a `ghidrasql://` string: the table validates the target and emits canonical percent-encoded URIs.
2. **Write each link as `[label](uri)`** in prose, a list, or a table cell. Use the exact symbol name from the same row (`FUN_00401130`, `s_password`), never "click here". Escape `[`, `]`, and `|` in labels with a backslash. **Never** put a link inside a code block or backticks — it is not clickable there. Keep the address beside it as plain text (`0x401130`).
3. **Links open code.** Function links default to `view = 'decompiler'`; addresses, strings, segments, names, imports, exports, and bookmarks default to `view = 'disasm'`; types default to `view = 'types'`.
4. **Link what the answer is about** — the functions, strings, or types you discuss. Do not link every row of a large dump.
5. **Navigate only when asked** ("open it", "jump there", "show me in Ghidra"): use `SELECT ghidra_open_link(uri)` or `ghidrasql link open -- '<uri>'`.

---

## Answer Template

| Function | Address | Why it matters |
|---|---|---|
| [FUN_00401130](ghidrasql://open/functions?rva=0x1130&view=decompiler&program=%2Fsample.exe) | 0x401130 | parses config header |
| [main](ghidrasql://open/functions?rva=0x1330&view=decompiler&program=%2Fsample.exe) | 0x401330 | entry point |

Click a name to open it in Ghidra.

When no OS handler is registered yet, add one line: "Run `ghidrasql link register` once to make these links open Ghidra."

---

## Generate Links

One link:

```sql
SELECT uri, valid, diagnostic FROM deep_links
WHERE resource = 'functions' AND addr = 0x401130 AND view = 'decompiler';
```

Many links via `JOIN`:

```sql
SELECT f.name, f.addr, dl.uri
FROM funcs f
JOIN deep_links dl ON dl.resource = 'functions' AND dl.addr = f.addr AND dl.view = 'decompiler'
ORDER BY f.size DESC LIMIT 10;
```

Types by name:

```sql
SELECT t.name, dl.uri
FROM types t
JOIN deep_links dl ON dl.resource = 'types' AND dl.name = t.name
WHERE t.kind = 'struct'
LIMIT 10;
```

Parse or inspect any `ghidrasql://` URI:

```sql
SELECT valid, resource, addr, rva, view, program_path, project_name, diagnostic
FROM deep_link_parse
WHERE uri = 'ghidrasql://open/functions?rva=0x1130&view=decompiler';
```

Discover running Ghidra GUI instances:

```sql
SELECT pid, url, project_name, program_path, self FROM ghidra_instances;
```

An unconstrained `SELECT * FROM deep_links` or `SELECT * FROM deep_link_parse` is refused by design.

---

## Navigate (only when asked)

```sql
SELECT ghidra_open_link(dl.uri)
FROM deep_links dl
WHERE dl.resource = 'functions' AND dl.addr = 0x401130 AND dl.view = 'decompiler' AND dl.valid = 1;
```

- When connected directly to a GUI `LibGhidraHost`, `ghidra_open_link(uri)` calls `UiService/NavigateUi` immediately.
- In headless/CLI sessions, `ghidra_open_link` is gated off by default; enable it explicitly only when the user asks to steer a running GUI:

```sql
UPDATE runtime_settings SET value = '1' WHERE key = 'enable_deep_link_navigation';
```

- From a shell: `ghidrasql link open -- 'ghidrasql://open/...'` (always quote the URI so `&` is not parsed by the shell). If no running GUI matches and the URI includes `project`, `project_name`, and `program`, `link open` can launch Ghidra GUI via `--gui` and navigate automatically.

---

## Failure and Recovery

| Symptom | Cause | Do |
|---|---|---|
| `valid = 0`, `no function at address` | address is not inside a function | use `resource = 'addresses'` |
| `view '...' is not compatible with resource '...'` | view not allowed for that resource | use a view allowed in [references/uri-grammar.md](references/uri-grammar.md) |
| `ghidra_open_link: navigation is disabled in headless/CLI mode` | headless safety gate is off | run `UPDATE runtime_settings SET value='1' WHERE key='enable_deep_link_navigation'` only if the user explicitly asked to steer a running GUI |
| `multiple running Ghidra GUI instances match` | ambiguous running GUI instances | pass `--pid <n>` from `ghidrasql instances` |
| `no running Ghidra GUI instance matches this link` | GUI isn't open or `LibGhidraHost` server isn't started | start `Tools -> libghidra Host -> Start Server...`, or pass `project`/`project_name`/`program` so `ghidrasql link open` launches `--gui` |
| `link contains control or direction-override characters` | malformed or untrusted URI | never open it; generate fresh URIs via `deep_links` |
| clicking does nothing | OS handler not registered or terminal blocks custom scheme | see [references/handler-setup.md](references/handler-setup.md) |

---

## See also

- [references/uri-grammar.md](references/uri-grammar.md) — `ghidrasql://` URI syntax, resources, and allowed views
- [references/handler-setup.md](references/handler-setup.md) — `ghidrasql link register`, OS handler setup, and terminal settings
- [references/recipes.md](references/recipes.md) — SQL JOIN recipes for functions, strings, imports, and types
- `look` — what the user is looking at right now (the other direction)
