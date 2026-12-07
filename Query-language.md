**Proposed interface.** This page describes the SELECT implementation at [a443c326](https://github.com/Roonil03/shrunk/commit/a443c326da389f6ac989ff82a9f03c680ce092c9) and its [versioned language reference](https://github.com/Roonil03/shrunk/blob/a15a970dc1c033a53dbb5c884434ad3824ba003e/docs/Select.md). Use a build containing that revision. The changes are awaiting upstream review.

## Reading a series

Pass one SQL statement as an argument to the CLI. For a series named `room A`, this query returns the two newest matching readings.

```sh
shrunk select readings.db 'SELECT timestamp, value FROM "room A" WHERE value >= 10 ORDER BY timestamp DESC LIMIT 2' --csv
```

Use `--explain` for storage counters on stderr. The Rust entry point is `Db::select(&str)`. The HTTP service supports its existing structured JSON query and aggregate endpoints.

## Supported syntax

```text
SELECT projection FROM series [WHERE comparison [AND comparison ...]]
  [ORDER BY timestamp [ASC | DESC]] [LIMIT n] [;]
```

Project `*`, either column, both in either order, or a single aggregate: `COUNT(*)`, `SUM(value)`, `MIN(value)`, `MAX(value)` or `AVG(value)`. Time literals are signed integer milliseconds. Value literals are finite numbers. Compare with `=`, `!=`, `<>`, `<`, `<=`, `>` or `>=`. Keywords ignore case; series names preserve it. Double-quote names containing spaces and double any embedded quotation mark. Rows default to ascending timestamp order. LIMIT applies to the result, including the single aggregate row.

COUNT includes matching NaNs and returns zero on empty input. Numeric aggregates ignore stored NaNs. For an empty input they return NULL; for all-NaN input SUM returns zero. Stored NaNs match only inequality against a finite value. The parser accepts one read-only statement, up to 64 KiB and 64 WHERE comparisons. Joins, writes, OR and GROUP BY are unsupported.

The versioned reference above includes an example dataset, expected CSV output and a runnable Rust example.