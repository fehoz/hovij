# hovij

Need explain sort for SQL statements without pulling in a framework? hovij does that one job in plain Python.

hovij: compact sql utility for explain sort (python)


## Links

- [Releases](https://github.com/fehoz/hovij/releases) and [wiki](https://github.com/fehoz/hovij/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/hovij
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m hovij input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: keywords are case-insensitive but identifiers may not be, and identifier quoting differs between dialects (double quotes, backticks, brackets).

## Edge cases it handles

- String literals may contain semicolons.
- A trailing semicolon is optional in some clients and required in others.
- Comments can hide parts of a statement from naive splitters.
- NULL comparisons need IS NULL, not =.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =.

## Example report

```
hovij: statement 1: ok - keywords are case-insensitive but identifiers may not be
hovij: statement 2: fix - identifier quoting differs between dialects (double quotes, 
hovij: statement 3: fix - string literals may contain semicolons
hovij: statement 4: ok - a trailing semicolon is optional in some clients and require
hovij: statement 5: ok - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
