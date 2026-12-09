# Evaluation

How many past deduplications Windrow finds, and how it compares with other
detectors. The figures were taken on [the Wado repository](https://github.com/wado-lang/wado).

## Recall

`tools/recall.wado` replays past commits on the repository it runs in, here
the Wado repository, and counts those where a group joins a node the commit
deleted to another node. Commits whose subject names a deduplication are
measured against feature commits, a baseline for chance. A commit that deletes
no hunk of three lines or more is not counted. At 40 tokens and similarity 0.8:

| Files | Measure       | Deduplications | Feature commits |
| ----- | ------------- | -------------- | --------------- |
| Rust  | shape         | 39% of 289     | 14% of 194      |
| Rust  | shape + names | 45% of 289     | 24% of 194      |
| Wado  | shape         | 33% of 84      | 17% of 123      |
| Wado  | shape + names | 37% of 84      | 17% of 123      |

Names find a few more deduplications, and in Rust more chance matches as well,
so they are not on by default. A match on a feature commit is often a real copy
nobody folded yet, so the baseline overstates the noise.

Below 30 tokens a match is about as likely by chance as on a deduplication,
hence the default of 40.

### Reproducing It

The commit lists are selected from `e9bace24ce3` by their subjects:

```sh
R=e9bace24ce3
git log $R --no-merges --format='%h %s' -- '*.rs' | grep -E '^[0-9a-f]+ refactor' |
  grep -i -E 'dedup|duplicat|one implementation|share|reuse|unif|consolidat|twin|copies|one (walk|helper|resolver|query|path|loop|place|function|table|source)|single (helper|walk|source|place)|fold .* into|merge .* into|extract|hoist' > rs-dedup.txt
git log $R --no-merges --format='%h %s' -- '*.rs' | grep -E '^[0-9a-f]+ feat' |
  grep -v -i -E 'dedup|duplicat|share|reuse|unif|consolidat|one (walk|helper|place)|fold|merge|extract|hoist|refactor' |
  shuf -n 286 --random-source=<(yes 2) > rs-feat.txt
P=(-- '*.wado' ':!wado-compiler/tests/**' ':!**/generated/**')
git log $R --no-merges --format='%h %s' -E -i --grep='^refactor.*(dedup|duplicat|shar|unif|consolidat|hoist|one (helper|place|implementation))' "${P[@]}" |
  grep -v -F -f <(cut -d' ' -f1 rs-dedup.txt) > wado-dedup.txt
git log $R --no-merges --format='%h %s' -E -i --grep='^feat' "${P[@]}" | head -200 > wado-feat.txt
```

Each cell replays one list from the Wado repository's root, with `--names` for
the shape + names rows. `W` is a checkout of this repository:

```sh
for N in '' --names; do
  for L in dedup feat; do
    wado run $W/tools/recall.wado -- --commits rs-$L.txt --files '*.rs' $N
    wado run $W/tools/recall.wado -- --commits wado-$L.txt --files '*.wado' $N
  done
done
```

## Other Detectors

`--tool jscpd` or `--tool similarity-rs`, with `--bin <path>`, replays the same
lists through that detector, run as a black box on a copy of the files.
`tools/external.wado` holds the options, set as near Windrow's as each detector
allows. The figures below were taken with jscpd 5.4.3 and similarity-rs 0.5.0,
on Rust at 40 tokens and similarity 0.8.

### Recall Against Them

similarity-rs replays a commit about 20 times slower than Windrow, so it ran
only the first 56 deduplications and 38 feature commits. The other two are
shown on that subset as well:

| Detector      | Deduplications | Feature commits | Lists  |
| ------------- | -------------- | --------------- | ------ |
| Windrow       | 39% of 289     | 14% of 194      | full   |
| jscpd         | 61% of 289     | 43% of 194      | full   |
| Windrow       | 23% of 56      | 13% of 38       | subset |
| jscpd         | 34% of 56      | 42% of 38       | subset |
| similarity-rs | 77% of 56      | 58% of 38       | subset |

jscpd scores nearly the same at 0.7 and 0.9: its token clones outnumber the
others, and `--similarity` filters only its syntax-tree clones. similarity-rs
reports whole functions, which overlap a deleted hunk more easily. Both match
feature commits nearly as often as deduplications.

### Precision

Twenty reports of each detector, drawn at random from one scan of the tracked,
non-generated Rust files of the `wado-*` crates (635 files, 20.6 MB) and read by
hand. A report is a copy worth folding into a helper, a repeated shape not
worth folding, or code that differs:

| Detector      | Reports | Worth folding | Not worth it | Differs |
| ------------- | ------- | ------------- | ------------ | ------- |
| Windrow       | 845     | 12            | 5            | 3       |
| jscpd         | 16,867  | 3             | 5            | 12      |
| similarity-rs | 24,216  | 0             | 6            | 14      |

jscpd's sample leaves out files under `tests/`, which it cannot skip. Most of
its reports are `use` lists and lists of `match` arms. similarity-rs pairs
short functions that share a skeleton, such as one `match` on a type, and
differ in what each arm does. Windrow's three are exhaustive `match` arm lists,
which the no-wildcard rule keeps from folding.

### Speed

On the same files, relative to jscpd on 4 threads:

| Detector      | Wall time |
| ------------- | --------- |
| jscpd         | 1×        |
| Windrow       | 30×       |
| similarity-rs | 190×      |

Windrow spends nine tenths of its time parsing with the Gale Rust parser.
