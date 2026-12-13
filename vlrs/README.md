# The reference findings as VLRS rows

`results/faults.jsonl` gives the 304 findings of `results/faults.csv` with kind `refToInactive` or `danglingRef` one row each, with the columns of [VLRS 0.1.0-beta.1](https://github.com/checkablelaw/vlrs), core section 10.2. Each row adds what a finding doesn't state: the day the citing provision took the words it has now (S, `source_in_force_from`), the day the cited provision ended (`target_ended_on`), and the German XML of the citing act on D that was read, with the sha256 of its bytes (`source_rendition`, `source_fingerprint`).

| Result | Confirmed | Known | Not an error | False positive | All |
|---|---:|---:|---:|---:|---:|
| Ended after S: it worked when written and broke later | 134 | 25 | 18 | 0 | 177 |
| Ended before S | 23 | 5 | 6 | 3 | 37 |
| Ended on S | 9 | 1 | 0 | 1 | 11 |
| Dangling: no version Fedlex holds prints it | 12 | 4 | 6 | 3 | 25 |
| Undetermined | 33 | 13 | 3 | 5 | 54 |
| All | 211 | 48 | 33 | 12 | 304 |

The columns are your verdicts (`their_review`). Of the 25 you call substantive, 18 ended after S, 2 on S, 4 dangle and 1 is undetermined.

## Where the rows come from

They come from a recheck run of your reference findings at `1891a1c`, published with the program that made it at [checkablelaw/vlrs, `runs/ch`](https://github.com/checkablelaw/vlrs/tree/main/runs/ch). The same 304 rows stand at `59b7806`, column for column, except `review_note`: #53 corrected 24 of those notes, and each now gives the end date this run found. Each row names its line in `results/faults.csv` there (`their_line`) with your kind, verdict and significance. The 249 `refToRepealedAct` findings that #42 added have no row here: the run doesn't read acts cited by date.

## What the rows rest on

- D and the day Fedlex was read are both 2026-12-11. The run read the German XML only.
- Every result is mechanical: a program computed it from Fedlex's versions and notes. Nobody has reviewed the rows, so they make no precision claim.
- Fedlex's versions often start after the citing text took its words. Where they do, S comes from elsewhere, and the explanation says where: from an amendment note on the citing unit in 65 rows, from one on the heading above it in 22, and in 98, where no note dates a change to the unit, from the act's own entry into force. A target's end can come from a repeal note in the same way.
- The 54 undetermined rows have no `resolution`. For 43, Fedlex's first version of the act in force on S comes after S, and none of the versions read prints the target (`undetermined_because` `source_before_coverage`). For 2, Fedlex holds no German XML version of the act in force under the SR number cited on S (`target_regulation_unread`). For 6, Fedlex files no act under the SR number cited (`target_regulation_unknown`); the run's report counts these 6 as dangling, but a dangling row must state where coverage starts, and these have none. For 3, the notes don't fix S: in 2 an amending note gives no date, and in 1 a dated note at the end of a unit above the citing one may or may not belong to it.
- Every row carries `not_authentic`: only the AS is binding, by Art. 15 PublG. Fedlex states no hash, so the sha256 names the bytes read.
- The rows carry no statute text, only Fedlex's dates and addresses, unchanged, in columns of their own. As Art. 49 para. 1 let. c PublV asks: Dies ist keine amtliche Veröffentlichung. Massgebend ist allein die Veröffentlichung durch die Bundeskanzlei.
- `controls/seeded.jsonl` and `results/references.jsonl` are empty: `check law` reads both and fails when one is missing, and this run has no seeded controls.
- `formalisation.json` claims no conformance level: VLRS has no annex for Fedlex yet. The rows are under CC0 1.0, except `their_kind`, `their_review` and `their_significance`, which copy your `results/faults.csv` and stay under this repository's Apache License 2.0.

## Check it

```
check law vlrs
```

[Checkable CLI](https://github.com/checkablelaw/checkable-cli) 0.1.0 checks every row against the standard's schemas and exits 0 when all pass. The standard's own checker, `checker/run vlrs` in the VLRS repository, prints the same lines.
