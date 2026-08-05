# maxq-import-testbed

**This is not a real project.** Every issue, label and pull request in this
repository is fabricated test data, used to exercise the GitHub import path of
[MaxQ](https://maxq.descendant.io) — a nostr client that mirrors upstream issue
trackers into its own problem tree.

The issues describe a fictional self-hosted bookmarking service called *Skiff*.
Nothing here is a real defect, a real feature request, or a real person's report.

## What this repository is shaped to test

| Shape | Where |
|---|---|
| Open / closed status mirroring | ~52 open, ~10 closed |
| Run ceiling + cursor pagination | 62 issues against MaxQ's ceiling of 50 |
| Pull requests skipped, and counted | 3 PRs interleaved with the issues |
| Issue with no body at all | #2 |
| Title longer than the 140-char `tldr` bound | #3 |
| Markdown body — fences, lists, links, quotes | #4 |
| Unicode, emoji, typographic punctuation | #5 |
| Prototype-named labels (`__proto__`, `constructor`, …) | #6 |
| Many labels on one item | #7 |
| Labels with spaces and slashes | #8 |
| Body already containing a `---` rule | #12 |
| Upstream comment counts | scattered |

Labels are deliberately a mix of *skill-like* (`rust`, `svelte`, `design`) and
*process-like* (`P1`, `wontfix`, `needs-triage`) so the label→skill mapping step
has something real to decide.
