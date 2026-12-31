# openapi-sunset-lint

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check openapi-sunset-lint`. This repository is archived.

Lint API deprecation notes for sunset, replacement, and migration gaps.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `missing-sunset` | high | Sunset date is missing | Add a clear removal date |
| `missing-replacement` | medium | Replacement endpoint is missing | Document the supported migration target |
| `no-migration-guide` | low | Migration guide is missing | Link a migration guide or compatibility notes |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/openapi-sunset-lint.git
cd openapi-sunset-lint
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
deprecated /v1/search sunset missing replacement none
```

```bash
openapi-sunset-lint examples/sample.txt
```

```text
# openapi-sunset-lint report

- risk level: **high**
- score: `8`
- records scanned: `1`

## Findings

- **high** `missing-sunset` in `line:1`: sunset date is missing
  - next: Add a clear removal date.
- **medium** `missing-replacement` in `line:1`: replacement endpoint is missing
  - next: Document the supported migration target.
```

A record that passes every check looks like this:

```text
deprecated /v1/search sunset 2026-12-31 replacement /v2/search migration guide linked
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/openapi_sunset_lint/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
