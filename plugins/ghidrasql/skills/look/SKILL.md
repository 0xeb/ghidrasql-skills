---
name: look
description: "Look at what the user sees in Ghidra's GUI: the focused view, open panes, cursor address, function, Decompiler C line/token, selection, and highlight. Use when the user says here, this, what am I looking at, what's selected, or what's on my screen in Ghidra. Not for searching the database (use grep)."
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
---

## Primary Query

Capture the active Ghidra GUI snapshot with:

```sql
SELECT get_ui_context_json();
```

Capture once per user question, then reuse that snapshot while answering.
Capture again only when the user asks to refresh/re-check, or when a new UI-referential question starts.

---

## Trigger Patterns

Use this skill for prompts like:
- "what am I looking at?"
- "what is on the screen?"
- "what's selected?"
- "look at what I'm doing"
- references such as "this", "here", "current", "selected", "that", "previous"

---

## Capture Policy

1. Call `SELECT get_ui_context_json();` before answering UI-referential prompts.
2. Check `available`:
   - `true`: connected to a live Ghidra GUI `LibGhidraHostPlugin`.
   - `false`: headless / offline runtime (`capture.source` is `"headless"` or `"local"`). Never an error or NULL; state clearly that UI context is unavailable in headless mode and continue with explicit addresses or symbols.
3. Extract `focused_widget` (and `panes` when multiple docked views matter): `name`, `title`, `category` (`disassembly`, `decompiler`, `hex_view`, `graph`, `type_view`, `chooser`, `script`, `output`, `auxiliary`).
4. Extract `code_context`: `has_address`, `addr`, `address_space`, `location_kind`, `source` (`focused_view` or `main_viewer`), `function`, `block`, and `decompiler` (`line_number`, `char_pos`, `token_text`, `selected_text`, `highlighted_text`).
5. Extract `selection` (`has_selection`, `start`, `end`, `range_count`, `byte_count`, `text_lines`) and `highlight` (`has_highlight`, `start`, `end`, `text`).
6. If `code_context.has_address` is `false`, explain the limit and do not invent an address.

---

## Temporal Reference Rules

- `this` / `here` / `current` / `selected`: capture a fresh snapshot for this question.
- `that` / `previous` / `earlier`: reuse the most recent snapshot in the same working flow.
- If the user says "refresh", capture a new snapshot immediately.

---

## Response Template

Use this fixed shape after reading UI context:

- `What You Are Viewing`: focused view name/title/category (and relevant open panes).
- `What Is Selected`: selection range/preview and highlight (or "no active selection").
- `Code Context`: address, function, memory block, and Decompiler line/token if available; otherwise note non-address view.
- `Limits`: runtime constraints or missing fields affecting certainty.
- `Suggested Next Query`: one concrete follow-up SQL query tied to the captured anchor.

---

## Examples

### 1) "What am I looking at?"

```sql
SELECT get_ui_context_json();
```

Summarize `focused_widget`, `selection`/`highlight`, and `code_context` using the template above.

### 2) "Explain this function"

1. Capture UI context.
2. Read the pseudocode for `code_context.function.start` (or `code_context.addr`):

```sql
SELECT get_ui_context_json();
SELECT func_addr, prototype, text FROM pseudocode WHERE func_addr = 0x401000;
```

Replace `0x401000` with the captured function address.

### 3) Headless / CLI runtime (`available: false`)

State clearly that UI context is unavailable in headless mode, do not treat `binary` or `program_info` as UI context, and ask for an explicit address/symbol or run DB-orientation queries:

```sql
SELECT * FROM binary;
```

---

## Guardrails

- Do not treat `binary` or `program_info` as UI context.
- Do not fabricate selection, highlight, token, or address fields when absent.
- Do not recapture repeatedly inside one answer unless the user asks to refresh.

---

## See also

- `deep-links` — the other direction: make GUI-connected answers clickable with `ghidrasql://` links (`deep_links`) and navigate Ghidra's GUI (`ghidra_open_link(...)`).
