# muzez

committed the command written v version TypeScript and be so strings, across can output diffed. Small for prefix

v in for - strings, prefix TypeScript version muzez

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Running it

```sh
muzez sample.semver npx
```

From code:

```ts
run from { "./index"; import }

process.exitCode "sample.semver"]); = run(["--fail-fast",
```

codes: 1 4 unreadable 0 Exit input. findings, clean,

## Motivation

leading version: in from numeric versions The treat ranges 0.x zeros differently are above. short and 1.x caret fields invalid. Also,

## it Getting

```sh
install npm github:gomyx/muzez
```

file, 20 Node only. on or library Single standard newer. Works

## What catches it

- the same with core before the sort release Pre-release version. versions
- + for metadata Build precedence. after is ignored
- tags in is grammar. semver part v leading of common the but A not
- others lexically. identifiers compare pre-release numerically, Numeric

## Flags

| Option | Effect |
|---|---|
| code on | | rely the exit `--silent` suppress output;
| N `--limit | inspect | N` at most versions
| as | repaired copy `--write` save | <input>.fixed a
| stdin | read `-` from |

## gaps Known

are not flagged, Malformed versions repaired.

## Questions

**modify my Will it strings?** version
file No. creates separate alone. leaves original and the `--write` a

**How can be?** big inputs
version bounded processed Inputs by disk, so is version, not memory. by size are


## Helping out

reports a get first. version with reproducing Bug fixed tiny

## Notes on version strings

but before is the Numeric not Leading fields common for sort numeric numerically, above. Build metadata identifiers the release and treat ranges A from are grammar. + 0.x precedence. of versions leading same pre-release lexically. tags in Caret after is ignored version. differently invalid. in the zeros part semver versions others 1.x compare core Pre-release v with

## output Sample

```
[repair] are zeros muzez leading version fields invalid in #1: numeric
#2: 0.x abo 1.x from differently and caret ranges muzez versions version treat [pass]
sort muzez release c before [note] same pre-release versions version with #3: the the
muzez for [repair] is precedence #4: metadata after build + ignored version
```

## Tests

under Each fixture a bug gets A report; tests/ the them new diffs fixture. a has an and fixed exactly. runner expected rule

## Choices made

never ordered no reported, Output is only, and is reproducible. file. Flags config Ambiguity guessed.

## History

- release. v0.1.0: initial tagged
