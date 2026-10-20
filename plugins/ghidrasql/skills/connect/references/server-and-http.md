# Server and HTTP

## Endpoint Roles

Two distinct HTTP-speaking services in a normal live setup:

- **`LibGhidraHost` RPC** — speaks protobuf RPC, **not** SQL. Only `ghidrasql` should connect here. A host **spawned by the CLI** (`--ghidra`) now binds an **auto-assigned (ephemeral) port** by default, so running several `ghidrasql` instances no longer collides on a fixed RPC port; pass `--rpc-port N` to pin it. `18080` remains the conventional port for a **manually-started standalone host** that `--url` clients connect to (`http://127.0.0.1:18080`).
- **`ghidrasql` SQL HTTP server**, default `http://127.0.0.1:8081` — raw SQL via `POST /query` plus lifecycle and project-control endpoints.

`ghidrasql --url http://127.0.0.1:18080` is the right way to issue SQL through the upstream host: the CLI speaks the RPC dialect and runs the SQL engine locally.

Raw SQL over HTTP requires proxy or managed mode:

```bash
# Proxy mode: attach to an existing host, expose a SQL HTTP server
ghidrasql --url http://127.0.0.1:18080 --http --port 8081 --bind 127.0.0.1

curl -X POST http://127.0.0.1:8081/query --data-binary "SELECT * FROM binary;"
```

> **The `/query` body may be raw SQL *or* a JSON object.** The simplest form is
> raw SQL as the request body (`--data "SELECT …"`). To pass options, send
> `Content-Type: application/json` with a JSON object carrying a **string** `sql`
> (plus optional `continue_on_error` / `include_sql`):
> `--data '{"sql":"SELECT …","continue_on_error":true}'`. With that content type a
> malformed or `sql`-less body is rejected with **400** (it is not silently run as
> raw SQL). A body sent *without* the JSON content type is treated as raw SQL. (The
> *response* is always JSON.)

Wrong (18080 is RPC, not SQL):

```bash
curl -X POST http://127.0.0.1:18080/query --data-binary "..."
```

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Welcome + brief help |
| GET | `/help` | Endpoint documentation |
| POST | `/query` | Execute SQL (body = raw SQL **or** JSON `{sql, continue_on_error, include_sql}`, response = JSON; multi-statement supported) |
| POST | `/cancel` | Cooperatively cancel the in-flight SQL query and its active LibGhidraHost RPC |
| GET | `/status` | Server status + program metadata |
| GET | `/health` | Liveness probe — process is up. Always `{"status":"ok"}`; does **not** probe the query worker |
| GET | `/health/deep` | Readiness probe — reflects query-worker state. Returns `healthy: true|false`, `active_queries`, `oldest_query_age_ms`, `threshold_ms`. HTTP 503 when unhealthy |
| POST | `/refresh` | Drop ghidrasql caches and reload |
| GET | `/project/programs` | List project programs when project control is configured |
| GET | `/project/active` | Show the active project program |
| POST | `/project/import` | Import a binary into the live project (`{"source_path":"...","analyze":true,"load_libraries":false,"analyzers_off":["Objective-C"],"analyzers_on":[]}`). `load_libraries` (default false) loads/links external system libraries — off by default for fast imports. `analyzers_off` / `analyzers_on` (JSON array or comma-separated string; omitted = the server's `--analyzers-off/--analyzers-on`) switch analyzers before analysis runs; the response's `analyzer_matches` lists what each pattern matched |
| POST | `/project/open` | Switch the active program (`{"program_path":"/domain/path"}`) |
| POST | `/project/close` | Close the active program (`{"shutdown_policy":"save|discard|none"}`) |
| POST | `/shutdown` | Stop the SQL server (semantics depend on launch mode — see Shutdown) |
| GET | `/shutdown/status` | Shutdown lifecycle observability — returns `phase` (`idle` / `http_stopping` / `java_exiting` / `complete` / `force_killed`), `listener_running`. Available until the listener fully stops |

`/health` and `/health/deep` serve different roles. `/health` is the dumb liveness probe (load-balancer friendly, always 200). `/health/deep` is the readiness probe — it observes the in-flight `/query` worker and flips `healthy: false` (HTTP 503) when the oldest active query has been running longer than `deep_health_threshold_ms` (default 5000 ms). Use `/health` for "is the process alive?" and `/health/deep` for "is it ready to take work?".

`/query` accepts one or more SQL statements in the body. The response always wraps per-statement results in a `results` array — single-statement bodies use the same shape with `statement_count: 1`.

Cancel a query that is taking unexpectedly long:

```bash
curl -X POST -d '' http://127.0.0.1:8081/cancel
```

The explicit `-d ''` sends `Content-Length: 0`; do not omit it for an empty
POST. Cancellation advances the SQL engine's cooperative interrupt flag and,
for a paired live libghidra source, sends a separate control request to the
Java host so a currently blocked listing RPC can unwind. The cancelled
`/query` returns a JSON failure envelope whose error includes `cancelled`, and
the server remains usable. HTTP 502 from `/cancel` means local interruption was
requested but downstream propagation failed, usually because the host and
client builds are mismatched.

Success:

```json
{
  "success": true,
  "statement_count": 1,
  "results": [
    {
      "statement_index": 0,
      "success": true,
      "columns": ["name", "addr"],
      "rows": [["main", "0x4012C0"]],
      "row_count": 1,
      "elapsed_ms": 12,
      "error": null
    }
  ],
  "row_count_total": 1,
  "elapsed_ms_total": 12,
  "first_error_index": null
}
```

Multi-statement success carries one entry per statement in `results[]`. `row_count_total` sums per-statement `row_count` across the array; `elapsed_ms_total` sums per-statement `elapsed_ms`.

Failure (one of the statements errored):

```json
{
  "success": false,
  "statement_count": 3,
  "results": [
    { "statement_index": 0, "success": true,  "error": null, ... },
    { "statement_index": 1, "success": false, "error": "<message>" }
  ],
  "row_count_total": 0,
  "elapsed_ms_total": 5,
  "first_error_index": 1
}
```

`results[]` carries the partial run up to and including the failing statement; statements after the failure are not executed (`first_error_index` points at the failing statement). A splitter/parse failure returns `statement_count:0`, `results:[]`, plus a top-level `parse_error` string.

## Default Port

The SQL HTTP server defaults to **`8081`**. Use `--port <N>` to override if `8081` conflicts with other tooling on the host; either way the default is the right starting point unless you have a specific reason.

## Environment Conflict

If `GHIDRA_INSTALL_DIR` is exported, the CLI auto-derives `--ghidra` and refuses `--url`:

```
error: --ghidra and --url are mutually exclusive
```

Fix per-invocation:

```bash
unset GHIDRA_INSTALL_DIR
# or
env -u GHIDRA_INSTALL_DIR ghidrasql --url http://127.0.0.1:18080 ...
```

## REPL

```bash
ghidrasql --url http://127.0.0.1:18080
```

Nine dot-commands:

- `.help` / `.h`
- `.tables`
- `.schema <table>`
- `.info`
- `.save`
- `.discard`
- `.refresh`
- `.http start` / `.http stop`
- `.quit` / `.exit` / `.q`

## Runtime settings (`runtime_settings` table + timeout PRAGMAs)

Per-connection runtime controls live in the writable `runtime_settings` table —
read with `SELECT`, change with `UPDATE`. The scoped-timeout stack is driven by
the two verb PRAGMAs.

```sql
-- read the current effective query timeout (ms; 0 = no client-side timeout)
SELECT value FROM runtime_settings WHERE key='query_timeout_ms';
-- set it
UPDATE runtime_settings SET value='5000' WHERE key='query_timeout_ms';

-- scope a temporary timeout around a heavy query, then restore
PRAGMA ghidrasql.timeout_push = 30000;   -- push (bounded stack, cap 64)
SELECT text FROM pseudocode WHERE func_addr = 0x401000;
PRAGMA ghidrasql.timeout_pop;            -- restore the previous value

-- discover every knob and its live value
SELECT key, value, type, scope, kind, settable FROM runtime_settings ORDER BY key;
```

Keys: `query_timeout_ms`, `queue_admission_timeout_ms`, `max_queue`,
`hints_enabled`, `timeout_stack_depth`, `max_timeout_stack_depth`, plus the
`timeout_push`/`timeout_pop` action verbs. Only the `value` column is writable
(for value settings); `key`/`type`/`scope`, the read-only rows and the verbs
reject writes, and INSERT/DELETE are rejected. Setting a value to an invalid
range (or overflowing the 64-deep push stack) returns an error and leaves the
prior value intact.

## HTTP Modes

### Proxy mode (attach + expose SQL HTTP)

```bash
ghidrasql --url http://127.0.0.1:18080 --http --port 8081 --bind 127.0.0.1
```

ghidrasql speaks RPC to the existing host and exposes its SQL engine on port 8081. **Stopping `/shutdown` only stops the SQL proxy** — the upstream LibGhidraHost keeps running.

### Managed mode (spawn host + expose SQL HTTP)

```bash
ghidrasql --ghidra "$GHIDRA_INSTALL_DIR" \
          --project <project_dir> --project-name <name> \
          --program <prog>.exe --no-analyze \
          --http --port 8081 --max-runtime 0 &
```

In a multi-program project, pass a Ghidra domain path to `--program`. When
several imports/programs are supplied, repeat `--program` for the active domain
path you want:

```bash
ghidrasql --ghidra "$GHIDRA_INSTALL_DIR" \
          --project <project_dir> --project-name <name> \
          --binary loader.dll --binary payload.exe \
          --program /payload.exe \
          --http --port 8081 --max-runtime 0 &
```

Discover project contents with `--list-project-programs` or the metadata tables
`project_files` and `project_programs`. All other SQL tables remain scoped to
the one active program.

`--binary` imports skip loading external system libraries by default (fast);
add `--load-libraries` to load/link kernel32/CRT (slower, resolves
imports-by-ordinal to names).
`--analyzers-off/--analyzers-on <patterns>` switch Ghidra analyzers for every
`--binary` import before its analysis runs, and are the default for later
`POST /project/import` calls on the same server.

Managed HTTP sessions can change that active program without restarting:

```bash
curl http://127.0.0.1:8081/project/programs
curl -X POST http://127.0.0.1:8081/project/open \
  --json '{"program_path":"/payload.exe"}'
```

The `/project/*` control routes are as privileged as any write — they import,
switch, and close programs. When the server is started with `--auth <token>`,
they require the token like every other endpoint (`-H "Authorization: Bearer
<token>"` or `-H "X-XSQL-Token: <token>"`); an unauthenticated call gets `401`.
Bind to loopback and set `--auth` before exposing the server beyond localhost.

ghidrasql owns both the SQL server *and* the upstream Java host. Send raw SQL to the proxy:

```bash
curl -X POST http://127.0.0.1:8081/query --data-binary "SELECT * FROM binary;"
```

For read-only experiments, add `--readonly` (which implies `--shutdown discard`).

## MCP server

ghidrasql ships an MCP (Model Context Protocol) server. Add `--mcp` to serve the `ghidrasql_query` tool (SQL string + optional
`continue_on_error` / `include_sql`, returning the canonical script envelope) on
a random port in `1024-65535` (pin with `--mcp <port>`, or `--mcp 0` to request a
random one explicitly). It is a serving action:
it works on its own or alongside `--http`, in connect mode and headless mode.

```bash
# Connect mode: serve MCP against a running LibGhidraHost
ghidrasql --url http://127.0.0.1:18080 --mcp

# Headless mode: launch Ghidra and serve MCP (optionally with --http too)
ghidrasql --ghidra "$GHIDRA_INSTALL_DIR" \
          --project <project_dir> --project-name <name> --program <prog> \
          --mcp --http --port 8081 --max-runtime 0
```

`--auth <token>` applies to the MCP transport as well. MCP is built by default
(`GHIDRASQL_WITH_MCP=ON`); a lean build can disable it with
`-DGHIDRASQL_WITH_MCP=OFF`.

## Shutdown

```bash
curl -X POST -d '' http://127.0.0.1:8081/shutdown
```

The HTTP listener stops within ~150 ms. **What happens to the Java host depends on which mode launched ghidrasql:**

- **Managed mode (`--ghidra ...`)** — after the SQL server stops, the upstream headless host is closed using the launch-time policy (`--shutdown save|discard|none`, default `save`). For large pending state this can take many seconds. Wait for both `java.exe` and `ghidrasql.exe` to disappear before reusing the project directory.
- **Proxy mode (`--url ...`)** — only the SQL proxy stops. The upstream LibGhidraHost is **untouched**. Stop it through its own shutdown RPC so its save policy runs. A force-kill bypasses save-on-shutdown.

There is **no SQL `shutdown(...)` function**. Set the exit policy at launch via
`--shutdown` and trigger the actual stop with the HTTP endpoint above. Normal
managed shutdown saves once by default; `save_database()` is an optional
periodic checkpoint, not a per-mutation flush.

If you must restart after a crash or force-kill, delete leftover `*.lock` / `*.lock~` in the project dir before re-launching.

## Notes

- `/query` accepts **raw SQL** in the request body, or a JSON object
  `{"sql": "...", "continue_on_error": true, "include_sql": true}`. With
  `Content-Type: application/json` the body **must** be valid JSON with a string
  `sql` — a malformed or `sql`-less declared-JSON body returns **400**. A body
  sent without that content type is treated as raw SQL; a valid leading-`{`
  JSON-with-`sql` body is still accepted as a compatibility fallback, but prefer
  sending `Content-Type: application/json` for JSON requests.
- Keep the `--url` upstream as the source of truth — it is the only thing that has a real connection to Ghidra.
- For quick debugging when HTTP behaviour is unclear, run a direct CLI query (`ghidrasql --url ... -q "SELECT ..."`) to bisect whether the issue is in the proxy or the upstream host.
