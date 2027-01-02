# Angada on Martian's Code Review Bench: detailed report

Self-run of Angada on [Martian's Code Review Bench](https://github.com/withmartian/code-review-benchmark) (offline set, commit `e616e84`). Not an official Martian leaderboard entry. This report covers the eight runs in `run-1/` to `run-8/` of this repository, all made on 20 Nov 2026.

This report covers the method, the exceptions and the limits. It does not print scores. `scripts/aggregate.py` recomputes them from the published files.

## Runs

Every full run of the benchmarked configuration in this campaign is published, low ones included. A single comparison run of an older configuration, made the same day, is not included.

| Run | Verifier | PRs | Derived from | Reviews not completed |
|---|---|---|---|---|
| 1 | on | 50 | none | 2 |
| 2 | on | 50 | none | 5 |
| 3 | on | 50 | none | 3 |
| 4 | on | 50 | none | 3 |
| 5 | off | 50 | run 1 | 2 |
| 6 | off | 50 | run 2 | 5 |
| 7 | off | 50 | run 3 | 3 |
| 8 | off | 50 | run 4 | 3 |

## Methodology

- **Benchmark.** [withmartian/code-review-benchmark](https://github.com/withmartian/code-review-benchmark), offline set, commit `e616e84`: 50 PRs from cal.com, discourse, grafana, keycloak and sentry, with 173 golden comments, 158 of them in the core profile.
- **Reviews.** Angada's review engine, pinned to one commit and one configuration, reviewed each of the 50 PRs locally. Angada's production renderer turned the findings into the comment text a pull request would show: inline comments plus one summary comment. Those comments were written straight into Martian's `benchmark_data.json` as Angada's review.
- **Difference from Martian's flow.** Martian forks each PR on GitHub, lets the tool review it there, and downloads the tool's comments (steps 0 and 1). We skipped both steps. No comment was posted to GitHub in this campaign. The rendered text still names the public fork repositories of an earlier October run inside its "fix with AI" links; nothing was posted to those forks for this campaign.
- **Scoring.** Martian's own extraction (step 2), dedup (step 2.5) and judge (step 3) at commit `e616e84`, unmodified. Judge model `anthropic/claude-opus-4.5`, reached through an OpenAI-compatible gateway; Martian's board lists its judge as `anthropic_claude-opus-4-5-20251101`. Counts per PR follow `_compute_profile_metrics` in Martian's `offline/analysis/benchmark_dashboard.py` (core profile); F-beta uses beta 2.
- **Generations.** Four generations (runs 1 to 4) ran in parallel on 2026-11-20, starting 12:58 to 13:01 UTC, with the same pins: engine commit, reviewer version, route hash, renderer commit and render policy hash (see `runs.json`). The rules were fixed before the runs started: every run is reported, nothing is re-run, and degraded reviews stay in the score.
- **Verifier.** A step in Angada's pipeline that checks each candidate finding before it is published. It can drop a finding or merge it into another one.
- **Verifier off.** This arm (runs 5 to 8) is derived, not generated. Run 5 is derived from run 1, run 6 from run 2, run 7 from run 3 and run 8 from run 4. For each generation, every candidate the verifier received in that generation passes through unverified, with the reviewer's own confidence. The same publication rules, renderer and policy then apply, and Martian's steps 2, 2.5 and 3 run again on the new comments. No new review was generated. So the two arms of one generation share the same reviews up to the verifier; they differ in the verifier and in the judge's own run-to-run variation.
- **Exceptions in the verifier-off arm.** In runs 6, 7 and 8, one review (sentry-greptile PR 5) could not be replayed and kept its verifier-on form. In run 6, one candidate on keycloak PR 37038 was placed using its published text because the reviewer's original finding was not stored. `runs.json` lists these.
- **Restarted judge attempts.** Three verifier-off judge attempts stopped before they finished (one on a gateway error, two stopped by the operator). Each was re-derived and re-judged from the start. The stopped attempts produced no score and are not published.
- **Statistics.** Per run, TP, FP and FN are summed over the 50 PRs. Arm mean and sample sd are taken over the four runs. The arm interval resamples the 50 PRs with replacement, sums each PR's counts over the four runs, and takes the 2.5 and 97.5 percentiles of pooled F2 over 10,000 resamples (seed 1237). The verifier on minus off interval uses the same PR resamples for both arms.

## Known limitations

- Self-run. Martian did not run or check these runs. They used a different delivery path from Martian's own GitHub flow (no GitHub posting).
- The judge is reached through a gateway under the id `anthropic/claude-opus-4.5`. We did not verify that it served the same snapshot as the board's judge.
- The judge is a language model. Judging the same comments twice can give different counts. This campaign did not measure that variation separately from review variation.
- Four runs are few, and runs of the same configuration differ from each other.
- The verifier-off arm is not independent of the verifier-on arm.
- Reviews that ended degraded or partial stay in the score as run: 2, 5, 3 and 3 of 50 in runs 1 to 4, and the same counts in runs 5 to 8. In runs 2 and 6 one review (discourse-graphite PR 1) failed outright; it counts as zero findings and its 4 goldens as misses. keycloak PR 37038 ended partial in every run. No run and no PR was dropped or re-rolled.
- These 50 PRs are public and were used in earlier internal measurements of Angada, so they are not a held-out set.
- The engine is not public. Its pins are opaque hashes. A reader can recompute every score from the published files but cannot regenerate the reviews.

## Recomputing the numbers

```
python3 scripts/aggregate.py
```

The script uses only the Python standard library and the published files. It reads `runs.json` and each `run-N/` folder, recomputes each PR's TP, FP and FN (core profile) from `evaluations.json` and the golden categories in `benchmark_data.json`, and prints the result tables. With `--json PATH` it also writes them as JSON.

## Files

- `report/REPORT.md`: this report.
- `runs.json`: one entry per run: date, start time, verifier, generation, the run it was derived from, benchmark repo and commit, judge, profile, beta, opaque pins, the original harness tool key, reviews not completed with their status, derivation exceptions.
- `run-1/` to `run-8/`: the four Martian files per run (`benchmark_data.json`, `candidates.json`, `dedup_groups.json`, `evaluations.json`). Our tool key in them is `angada`.
