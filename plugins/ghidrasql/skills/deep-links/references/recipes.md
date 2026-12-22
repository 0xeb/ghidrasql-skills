# Deep-Link SQL Recipes

## Top functions with clickable Decompiler links

```sql
SELECT f.name, hex(f.addr) AS addr, f.size, dl.uri
FROM funcs f
JOIN deep_links dl
  ON dl.resource = 'functions' AND dl.addr = f.addr AND dl.view = 'decompiler'
ORDER BY f.size DESC
LIMIT 15;
```

## Strings matching a pattern with Listing links

```sql
SELECT s.content, hex(s.addr) AS addr, dl.uri
FROM strings s
JOIN deep_links dl
  ON dl.resource = 'strings' AND dl.addr = s.addr AND dl.view = 'disasm'
WHERE s.content LIKE '%http%'
LIMIT 20;
```

## Multiple views of one function

```sql
WITH views(v) AS (VALUES ('decompiler'), ('disasm'), ('graph'), ('bytes'))
SELECT views.v AS view, dl.uri
FROM views
CROSS JOIN deep_links dl
WHERE dl.resource = 'functions'
  AND dl.view = views.v
  AND dl.addr = (SELECT addr FROM funcs WHERE name = 'main' LIMIT 1);
```

## Struct types with Data Types links

```sql
SELECT t.name, dl.uri
FROM types t
JOIN deep_links dl
  ON dl.resource = 'types' AND dl.name = t.name
WHERE t.kind = 'struct'
LIMIT 20;
```
