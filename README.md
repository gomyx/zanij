# zanij

Small Python command for section score across TOML files, written so the output can be committed and diffed.

zanij - section score for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/zanij/releases) and [wiki](https://github.com/gomyx/zanij/wiki)

## Motivation

The short version: dotted keys and table headers can define the same table in conflicting ways. Also, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m zanij sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/gomyx/zanij
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
zanij [pass] table #1: dotted keys and table headers can define the same table in c
zanij [repair] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
zanij [pass] table #3: local date-times carry no offset and are easy to misread as 
zanij [note] table #4: integers are 64-bit, so larger values must be strings
zanij [pass] table #5: a table cannot be defined twice, even with the same keys
zanij [pass] table #6: inline tables cannot span multiple lines in TOML 1.0
zanij [pass] table #7: dotted keys and table headers can define the same table in c
zanij [note] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
zanij [note] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

zanij only handles section score for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
