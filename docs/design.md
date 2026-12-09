# Design

How Windrow decides that two nodes are alike, and how it keeps a scan cheap.
[The README](../README.md) is the user manual; `AGENTS.md` maps the code.

## Similarity

Two nodes' similarity estimates the Jaccard index of their sets of six-token
runs: 1 for a copy, less as the operators, calls and structure part. The
estimate is the share of 64 MinHash values the two sets agree on, so two sets
that differ can still score 1.

## Names

A name a function or a closure binds, such as a variable, a parameter, a
generic parameter or a label, stands for any other, since a copy is free to
rename it. So does a type, since a copy for another type is what a generic
folds. Every other name is kept as written: a field, a method, a function
called.

Which names are bound is read off where the grammar binds them, and which are
types off where it puts a type. A keyword the grammar admits as a name is one
there, such as Dart's `await` or Rust's `union`.

Some names stand where a binding does, so they read as a variable too:

- a Rust unit variant in a pattern, such as `None`;
- the field `v` a Rust pattern renames in `P { v: w }`;
- the `x` a Wado struct literal reads in `P { x }`;
- the `x` a Dart declaration's pattern binds in `final (x, y) = p;`, which
  Dart's grammar reads as a constant.

A constant a `case` names keeps its spelling, and so does a Rust macro's
metavariable, `$x`.

## The Cache

`--cache` keeps what each file adds to a scan under its directory, one file per
source content. An entry is keyed by the source's extension and content, under
a directory keyed by the options that change what is gathered and by the
grammars, so neither an edit, an option nor a grammar change reads a stale one.
Scans sharing a directory may run at once. Each scan then removes the entries
it did not use, written longest ago first, until the entries hold at most 256 MB
(`LIMIT` in `src/cache.wado`). An entry it used stays, so a scan that holds more
keeps what it reads next time. It removes only a file named as an entry is: 64
hex digits, under a directory named the same way.

Over [the Wado repository](https://github.com/wado-lang/wado)
(`windrow [--cache build/windrow] .`, 32 MB in 1,634 files), relative to
comparing:

| Scan                   | Reading | Comparing | Cache size |
| ---------------------- | ------- | --------- | ---------- |
| No cache               | 9×      | 1×        |            |
| Cache, first scan      | 11×     | 1×        | 37 MB      |
| Cache, nothing changed | 1×      | 1×        | 37 MB      |
