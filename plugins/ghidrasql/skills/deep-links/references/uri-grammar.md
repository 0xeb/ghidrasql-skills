# `ghidrasql://` Deep-Link URI Grammar

```text
ghidrasql://open/<resource>?<target>&view=<view>[&program=<program_path>][&project=<project_dir>&project_name=<name>][&sha256=<hex>]
```

- Uses the dedicated `ghidrasql://` scheme so it never collides with Ghidra's built-in `ghidra://` server/project URLs.
- `<target>` is one of:
  - `rva=0x...` (offset from `image_base`, preferred default when `image_base` is known)
  - `addr=0x...` (absolute virtual address; `ea=` is accepted as an alias on parse)
  - `name=...` (required for `types`; optional symbol lookup fallback)
- Query values are RFC 3986 percent-encoded (`A-Za-z0-9-._~` stay literal).
- Security hardening: any decoded value containing C0 control bytes (`< 0x20`), `0x7F`, or Unicode bidirectional override controls is rejected (`valid = 0`).

## Resources & Views

| Resource | Default view | Allowed views |
|---|---|---|
| `functions` | `decompiler` | `decompiler` (`pseudocode`), `disasm` (`listing`), `bytes` (`hexdump`), `graph`, `functions` |
| `addresses` | `disasm` | `disasm`, `bytes`, `decompiler` |
| `strings` | `disasm` | `disasm`, `bytes`, `strings` |
| `segments` | `disasm` | `disasm`, `bytes`, `segments` |
| `names` | `disasm` | `disasm`, `bytes`, `symbols` |
| `imports` | `disasm` | `disasm`, `bytes`, `symbols` |
| `exports` | `disasm` | `disasm`, `bytes`, `symbols` |
| `types` | `types` | `types` |
| `bookmarks` | `disasm` | `disasm`, `decompiler`, `bytes`, `graph`, `bookmarks` |
