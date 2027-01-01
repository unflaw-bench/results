# Unflaw on Martian's Code Review Bench

Eight runs of Unflaw on the offline set of [Martian's Code Review Bench](https://github.com/withmartian/code-review-benchmark): 50 pull requests, 158 known defects in the Core set.

These are our own runs, not Martian's, and not an official leaderboard entry. Martian scores every tool on its board itself.

The results, with their intervals and method, are in [report/REPORT.md](report/REPORT.md).

Runs 1 to 4 used the verifier, a step that checks each candidate finding before it is published. Runs 5 to 8 are derived from runs 1 to 4, in order: the same candidates pass through unverified and are judged again. So runs 5 to 8 are not independent.

## How the runs were made

- Reviews: Unflaw's engine reviewed each pull request locally at one pinned configuration (pins in `runs.json`). Unflaw's production renderer produced the comment text.
- Delivery: the comments were not posted to GitHub in this campaign. They were written straight into Martian's `benchmark_data.json`. Martian's own flow posts each review on a GitHub fork and downloads the comments from there.
- Scoring: Martian's pipeline at commit `e616e84` (extract, dedup and judge steps), with Claude Opus 4.5 as the judge, reached through a gateway, on the Core set. Reviews that ended degraded or partial were left in as run (2, 5, 3 and 3 of 50 in runs 1 to 4). No pull request was dropped or re-rolled.
- Exceptions: in runs 6, 7 and 8, one review (sentry-greptile PR 5) could not be replayed and kept its verifier-on form; in run 6, one candidate on keycloak PR 37038 was placed by its published text. Three verifier-off judge attempts stopped before they finished (one on a gateway error, two stopped by the operator); each was derived and judged again from the start, and the stopped attempts are not published.

## Files

Each `run-N/` folder holds:

| File | What it is |
|---|---|
| `benchmark_data.json` | The 50 pull requests, their golden comments, and Unflaw's comments as the judge saw them. Other tools' reviews are left out. |
| `candidates.json` | The issues Martian's extraction step took from those comments. |
| `dedup_groups.json` | Which extracted issues Martian's dedup step treated as one. |
| `evaluations.json` | The judge's verdict for each pull request: hits, wrong comments and misses. |

Our tool key in these files is `angada`.

- `runs.json`: one entry per run: date, verifier, the run it was derived from, pins, benchmark, judge, profile, beta, the original harness tool key, reviews not completed, derivation exceptions and totals.
- `report/`: the detailed report (`REPORT.md`), the same numbers as `report.json`, and the board rows used for context (`leaderboard.json`).
- `scripts/aggregate.py`: recomputes every table in the report from the files.
- The other scripts in `scripts/` belong to an earlier single-run flow. They did not produce these runs.

## Checking the runs

```
python3 scripts/aggregate.py
```

The script recomputes every table in the report from the files. It uses only the Python standard library.
## Limitations

- The judge was reached through a gateway. We did not verify that it served the same snapshot as the board's judge.
- These 50 pull requests were used in earlier internal measurements, so they are not a held-out set.

Other limitations are listed in [report/REPORT.md](report/REPORT.md).
