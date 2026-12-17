# buzob

Lint-style symbol map checks for monetary amounts, implemented in Python with zero dependencies.

Symbol map checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about symbol map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/buzob/releases) and [wiki](https://github.com/tahuq/buzob/wiki)

## The problem

Splitting an amount three ways must place the leftover cent somewhere. That alone justifies a check. Add the fact that rounding rules (half-even vs half-up) change totals.

## Setup

```sh
pip install git+https://github.com/tahuq/buzob
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m buzob sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N amounts |
| `--stop` | halt after the first failing check |

## Checks

- Currencies have different minor units: JPY has none, KWD has three.
- A symbol like $ is shared by many currencies.
- Floating-point arithmetic cannot represent most decimal cents exactly.

## Common questions

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Splitting an amount three ways must place the leftover cent somewhere. Rounding rules (half-even vs half-up) change totals. Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. Floating-point arithmetic cannot represent most decimal cents exactly. ISO 4217 codes change when currencies are redenominated.

## Example run

```
[FIXABLE] buzob amount=1 splitting an amount three ways must place the leftover cent 
[WARN] buzob amount=2 rounding rules (half-even vs half-up) change totals
[WARN] buzob amount=3 currencies have different minor units: JPY has none, KWD has
[WARN] buzob amount=4 a symbol like $ is shared by many currencies
[FIXABLE] buzob amount=5 floating-point arithmetic cannot represent most decimal cent
[OK] buzob amount=6 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
