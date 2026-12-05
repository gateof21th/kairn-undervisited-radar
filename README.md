# Undervisited Radar

[![make.fun bounty](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/gateof21th/kairn-undervisited-radar/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/gateof21th/kairn-undervisited-radar/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

Entry for the make.fun bounty [Undervisited Radar: Rank the Next Roblox Breakout](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4).

`main.py` (Python 3.13, standard library only) reads one snapshot JSON from
`/input/<id>.in` and writes `{"ranked": [...]}` to `/output/<id>.out`: at most
10 games under 25,000 visits that it expects to pass 100,000 visits within the
30 days after the snapshot, likeliest first. An empty list is its answer for a
week in which nothing is expected to break out.

## Method

1. **Features.** Each eligible game is described by 39 numbers: its level
   (log visits, recent log daily levels), several growth measures (OLS,
   count-weighted and smoothed log-linear slopes over the 14 days, recent-7
   and last-4 slopes, acceleration), mechanistic 30-day extrapolations of
   those slopes (undamped and damped with tau = 10 and tau = 5), steadiness
   (residual scatter, coefficient of variation, spike and zero-day shares),
   favourite share and session length (staying power), launch age, and the
   snapshot's platform drift — the median per-game log ratio of the last 3
   days' visits to the first 3 days' — together with drift interactions.
2. **Model.** A gradient-boosted tree ensemble (220 depth-3 trees, logistic
   loss), fitted on the 12 public practice snapshots (2,325 eligible games,
   68 breakouts), scores each game's breakout probability. The fitted trees
   are embedded in `main.py` as raw thresholds; nothing is read from disk
   besides the input snapshot.
3. **Decision layer.** A hard guard answers an empty list when the platform
   drift is at or below −0.0625 (a dead week: in the practice data, weeks
   with no breakouts sit at −0.124 or lower, breakout weeks at −0.058 or
   higher). Otherwise the probabilities are recalibrated so their sum matches
   a Gaussian-kernel estimate of the week's breakout count from its drift
   (bandwidth 0.07, scaled by 0.85), and the list length is chosen by
   Monte-Carlo simulation (1,200 draws, fixed seed) maximising the mean pass
   probability over the contest bars 0.2 / 0.4 / 0.6; near-ties within 0.010
   prefer the shorter list.

Validation on the practice snapshots: leave-one-snapshot-out cross-validation
passes 11–12 of the 12 folds at the 0.4 bar depending on the Monte-Carlo draw
(the shipped fixed seed passes all 12; one fold is borderline), and the fitted
model passes all 13 public examples. Output is deterministic — two runs write
identical bytes — and each case runs well inside the 2-second cap.

## License

MIT — see `LICENSE`.
