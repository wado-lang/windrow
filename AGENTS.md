# Windrow Development Guide

Windrow is a code clone detector that compares the trees Gale grammars read. It
is written in [Wado](https://github.com/wado-lang/wado), whose `AGENTS.md`
holds the language and its tooling; the layout follows Wado's
[standard package layout](https://github.com/wado-lang/wado/blob/main/docs/spec-package-standard.md).

- [`README.md`](./README.md) — the user manual.
- [`docs/design.md`](./docs/design.md) — how nodes are compared, names sorted, and scans cached.
- [`docs/evaluation.md`](./docs/evaluation.md) — recall against past commits, and the other detectors.

Don't document implementation details. They go stale with the next change to
the code. A document states the specification and the design intent: what
Windrow promises, and why it is built so.

## Architecture

Each language is one entry of `LANGUAGES` (`src/lib.wado`): the extensions of
its files, the text of what decides its trees, and its reader. A reader parses a file with its
Gale parser and hands `read` the first error and the parse's `walk`, whose
callbacks name no grammar's types where the parse does, since each generated
parser inlines its own runtime. `read`
builds a `Tree`, which names no grammar's types, sorting each token into a
`TokenClass` by the grammar's `Grammar`: it reads a type's name, or one an
enclosing function or closure binds, as any other and keeps the spelling of the
rest (a field, a callee), marks the nodes whose children are statements, and
leaves test code out.

That sorting approximates each language's name resolution from the syntax
alone, and a rule it does not model only shifts a similarity. Model a rule
only where it changes the groups a scan of this repository reports, the recall
figures in `docs/evaluation.md`, or the groups of a scan a user reported, which
a test then reproduces. A misread name with none of these effects stays
misread.

`shapes` reads each node's token range and each token as its shape keeps it. A
`Scanner` takes one tree at a time and keeps only what it gathers from it, so a
scan holds no tree. It gathers MinHash signatures of every node's set of token
runs and of its spelled and type names bottom-up, and of each shortest run of
statements reaching the minimum size, pairs the nodes banding puts together
(locality-sensitive hashing), and joins the pairs alike enough into groups
whose every two members are. What one tree adds is a `FileUnits`
(`units.wado`), which `cache.wado` keeps as bytes between scans; a change to
what `units_of` gathers advances `CACHE_VERSION`, which
`tests/cache_test.wado` pins.

A grammar comes from the package that exports it, with the one Kiln clause that
generates it: a second clause on the same file is an error. Rust's is
`wado-lang:gale-rust`, Wado's `wado-lang:wado`, Dart's `wado-lang:gale-dart`.

The recall tool measures a change against past commits; `docs/evaluation.md`
holds the latest numbers.

## Running tests

```sh
wado test
```
