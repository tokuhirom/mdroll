# mdroll

A terminal Markdown viewer. **The README is the specification.** It records
every design decision and the reasoning behind it, CI renders it as a test, and
its roadmap is where work is tracked. When behaviour and README disagree, one of
them is a bug — decide which before writing code.

## The rule about Markdown

Render **what GitHub renders, and nothing it does not**. This is not the same as
the GFM spec: GitHub renders alerts, footnotes, emoji shortcodes, math, and
front matter that no spec mentions, and it does *not* render several things
comrak offers. The reasoning, and the four comrak extensions deliberately left
off, are in the README under "What counts as Markdown here". Each of those four
has a test pinning GitHub's behaviour — if one fails, do not "fix" the test.

## Commits

- **One commit per change.** A commit that fixes two things is two commits.
- **Every commit passes `cargo test` on its own.** Verify a branch with
  `git rebase --exec 'cargo test -q' main`. Bisecting is the point.
- **A test reproducing a defect goes in the same commit as the fix**, not in a
  follow-up.
- Message style: a headline that says what the change *does*, then prose
  explaining **why it was wrong** and what the reasoning is. No bullet lists, no
  restating the diff. Look at recent history before writing one.

## Pull requests

- **Label every PR** — `rendering`, `bug`, `terminal`, `documentation`.
  `.github/release.yml` turns labels into release-note categories, and an
  unlabelled PR falls into "Other changes". Label when opening; by release time
  nobody remembers which change was which.
- **One subject per PR.** Release notes are one line per PR, so a PR carrying
  ten unrelated commits reports itself as a single line and the work disappears.
- Say *why* in the body, the same as in a commit message. The PR is what a
  reader of the release notes follows.

## Releases

[tagpr](https://github.com/Songmu/tagpr) does the mechanical part. After every
push to `main`, `.github/workflows/tagpr.yml` opens or updates a `Release for
vx.y.z` pull request that bumps `Cargo.toml` and `Cargo.lock` and lists the PRs
it carries. Do not bump the version by hand.

- **The number** is the next patch by default. Label the release PR
  `tagpr:minor` or `tagpr:major` for a larger step, then run the tagpr workflow
  (`gh workflow run tagpr.yml`): the label takes effect when tagpr next runs,
  and the tag comes from `Cargo.toml`.
- **Merging that PR is the release.** tagpr tags the merge commit, and
  `.github/workflows/release.yml` builds the five target archives, generates the
  notes, and publishes. Merge it with a merge commit, not a squash: every tag
  points at one.
- **If a build fails**, the release stays a draft. Rerun the failed jobs, or run
  the Release workflow by hand with the tag.

## Before pushing

```console
$ cargo fmt --all --check
$ cargo clippy --all-targets --all-features -- -D warnings
$ cargo test
$ for t in $(./target/debug/mdroll --list-themes); do \
      ./target/debug/mdroll --theme "$t" README.md < /dev/null > /dev/null; done
```

The last one is what CI does: the README exercises every construct, so it is the
document most likely to crash the renderer. `lefthook install` runs the first
two on commit and the third on push.

## Tests

- Test names are sentences that state the property, not `test_foo`.
- **For anything about width or line breaking, include the actual string.**
  These bugs cannot be reasoned about from a description, and every measurement
  defect found so far was invisible to tests whose text happened to avoid the
  case.
- Prefer asserting the property over a range of widths rather than one example.

## Roadmap

Defects found by reading go into the README roadmap as unchecked boxes under a
version heading, and the commit that fixes each one ticks its box. That keeps
the log and the plan in step, and keeps small defects from being forgotten
because none of them justified an issue.

## Not to do

- **Do not publish to crates.io**, and do not suggest it.
- Editing, HTML/PDF export, acting as a browser, and repository autolinks
  (`#123`) are non-goals. The README says why for each; do not reopen them
  without being asked.
- Do not add a dependency for something small and self-contained — see the
  hand-rolled `which` in `mmdc.rs` and the front matter subset in
  `frontmatter.rs`. A parser that declines what it does not understand and falls
  back to showing source is the pattern here.
