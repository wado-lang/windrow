# Windrow

Windrow is a code clone detector for coding agents: it finds the copies a
refactor should fold. It parses Rust, Wado and Dart files, and reports the
parts of their syntax trees that are alike up to renamed variables and changed literals.

```text
$ windrow .
747 tokens x 2, similarity 0.89
  wado-compiler/src/nir.rs:1582-1697
  wado-compiler/src/tir.rs:4295-4404
```

It reads only the syntax, never types or name resolution, so it runs fast and
works for any language [Gale](https://github.com/wado-lang/wado/tree/main/package-gale)
has a grammar for.

## Install

Each [release](https://github.com/wado-lang/windrow/releases) carries
`windrow` as one executable for Linux (x86_64, aarch64), macOS (arm64) and
Windows (x86_64), which needs nothing else installed.

With [mise](https://mise.jdx.dev/), add it to a project's `mise.toml`:

```toml
[tools]
"github:wado-lang/windrow" = "latest"
```

From a checkout of this repository, `wado run -O2 src/main.wado -- …` runs the
same program.

## Usage

```sh
windrow [--min-tokens N] [--similarity S] [--top N] [--names] [--diff] [--cache DIR] <path>…
```

| Option           | Default | Meaning                                                                   |
| ---------------- | ------- | ------------------------------------------------------------------------- |
| `--min-tokens N` | 40      | The smallest node compared, in tokens; at least 6.                        |
| `--similarity S` | 0.8     | The least similarity reported, in (0, 1].                                 |
| `--top N`        | all     | Report only the first N groups, those that repeat the most tokens.        |
| `--names`        | off     | Also count two nodes alike by the names they call.                        |
| `--diff`         | off     | Read a unified diff on standard input; report only the groups it touches. |
| `--cache DIR`    | none    | Keep what each file adds under `DIR`, so a later scan parses less.        |

### Checking a Change

`--diff` reports only the groups with a member on a line the diff adds, so a
change is checked against the whole tree for the copies it wrote. Run it from
the repository root, since the diff's paths are read from there, and diff
against the working tree, since that is what Windrow reads:

```sh
git diff $(git merge-base origin/main HEAD) | windrow --cache build/windrow --diff .
```

Standard error names a source file the diff adds lines to that Windrow did not
read, and counts the lines added under a header with no `b/` path, as
`diff.noprefix` writes.

### The Cache

`--cache` keeps one file per source content, so a later scan parses only the
files whose content it has not seen. An edit, an option or a grammar change
never reads a stale entry, and scans sharing a directory may run at once. Each
scan trims the entries it did not use, so the directory stays bounded.
[The design](./docs/design.md#the-cache)
has the details and how much faster a scan reads.

### Names

`--names` also counts two nodes alike by the names they call (types, methods
and paths), when both call at least eight and are somewhat alike in shape. One
logic written as a loop and as an iterator chain shares those names, not its
token runs. It finds a few more copies, and more chance matches too, so it is
off by default ([the evaluation](./docs/evaluation.md#recall)).

## What It Reads

A path is a `.rs`, `.wado` or `.dart` file, or a directory searched for them.

- In a Git work tree, a directory holds the files Git lists, tracked or not but
  never ignored, and none in a submodule: the code that is the repository's
  own to fold.
- Elsewhere, or where Git lists no file under it (an ignored directory, or a
  submodule), a directory is walked. The walk skips a directory named `target`
  or `build`, or one whose name starts with `.`.
- A file Git's attributes mark `linguist-generated` is left out, since a
  generator repeats its own shapes by construction. So is one they mark
  `-windrow`, for code that repeats a shape on purpose:

  ```gitattributes
  # Each fixture states one case whole, so fixtures repeat their setup.
  wado-compiler/tests/fixtures/** -windrow
  ```

- Test code is not compared: a Rust item under `#[test]` or `#[cfg(test)]`, a
  Wado `test` block, or a Dart `test`, `group` or `testWidgets` call or
  declaration under Flutter's `@Preview`, since a fixture repeats its shape on
  purpose. A test module in a file of its own (`#[cfg(test)] mod tests;`) is
  compared, since nothing reads which file a module declaration names.

## Output

Each group prints its largest member's size in tokens, the least similarity
between two of its members, and every member's lines. The groups that repeat
the most tokens come first.

Every two members of a group are alike, and of sizes within the similarity of
each other. A group is reported at the largest nodes that are, so a member's
inner nodes are not listed again. A node that repeats one small shape, such as
a long list of literals, is not compared: its few distinct runs make any two
such nodes look alike.

Standard error names each file it skipped because it does not parse. It ends
with how many files it read, skipped and found in the cache, how many their
attributes left out, how many megabytes it read and how many groups it found,
then the seconds it spent reading and parsing,
comparing, and in all, and the megabytes it read per second.

## How It Compares

Two nodes' similarity estimates the Jaccard index of their sets of six-token
runs: 1 for a copy, less as the operators, calls and structure part.

A name a function or a closure binds, such as a variable, a parameter or a
label, stands for any other, since a copy is free to rename it. So does a type,
since a copy for another type is what a generic folds. Every other name keeps
its spelling: a field, a method, a function called. [The design](./docs/design.md)
says how each language's names are sorted and how the similarity is
estimated.

[The evaluation](./docs/evaluation.md) measures how many past deduplications
Windrow finds, and compares it with jscpd and similarity-rs.
