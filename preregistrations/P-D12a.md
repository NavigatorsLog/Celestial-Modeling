# Amendment P-D12a: retirement of a stage-unreachable run

*Origin: preregistrations/P-D12.md (committed 2026-10-05). Author: Christopher Blake Head (CBH), Navigator's Log R&D; drafted by Claude [CL] · Date (UTC): 2026-12-12 · Status: COMMITTED BEFORE THE VERDICT*
*Decisions marked [CBH] are Christopher's; [CL] marks wording or choices that originated with Claude and that CBH approved.*

---

## 1. What this amendment does and does not do
- It adds one rule that P-D12 lacked: what to do when a run can never reach the matched stage. P-D12 defined t* as the first progress row at which the small-body pool is at or below 0.75 of its starting value, and the frozen analysis returns INCOMPLETE while any run has no t*. Nothing in P-D12 covers a run whose pool stops changing above that threshold.
- It changes nothing else: the stage, the statistics R and dF, the margins, the bootstrap, rule v2, the controls, the repeat, and the responses file (P-D12-responses.md) all stand as committed. The analysis script is unchanged (SHA-256 `8c3a1f933b608efd2620b6dab10047a564bbac7e4d481e2a0324f0b47e951df1`, the same as in the P-D12 freeze block).

## 2. What had and had not been seen when this was decided
Seen, from the run logs only: collision times, body counts, pool masses and session counts of the unfinished run p09_f1, and the fact that the other 50 runs had each written done.txt.
Not seen: no stripping statistic (S or F) of any run, no pair ratio, no interval, and no verdict. The frozen analysis had not been executed on any P-D12 run. [CL, 12 December 2026; confirmed by CBH before approval]

## 3. The retirement rule [CL, approved by CBH 12 December 2026]
A run is **stage-unreachable** when both hold at its last saved progress row:
1. no collision has been logged for at least 100 million years of simulated time (last collision time to last progress time), and
2. the small-body pool is still above the stage fraction (0.75 of its starting value).

The rule reads only collision times and pool masses, never a stripping statistic, so it cannot be steered by results. A stage-unreachable run is retired, and because the run pair is the unit of analysis, its partner is retired with it, and any control pairing that used it is retired too. Retired runs are listed in `analysis/pd12_config.json` under `retired` and `retired_controls` and are excluded from `runs`, `pairs` and `controls`. The sample becomes whatever remains; no replacement run is added. [CBH chose this over a replacement pair at seed 1021, 12 December 2026.]

Physical reading [CL]: a system that has had no collision for 100 million years has settled onto non-crossing orbits; the planetesimal pool it still holds is dynamically cold and will not be swept up on any timescale the experiment can afford. The matched stage was defined by pool depletion, so for such a run the stage does not exist.

## 4. Application
| run | last collision (yr) | last progress row (yr) | gap (Myr) | pool / start | rule met |
|---|---|---|---|---|---|
| p09_f1 (seed 1009, factor 1) | 1.8877e7 | 2.4474e8 | 225.9 | 0.840 | yes |
| every other run | reached stage (done.txt present) | | | | n/a |

Retired: p09_f1 (stage-unreachable), p09_f3 (partner; it reached the stage at 3.8e5 yr and is retired only because the pair is the unit), control pairing p09_f1 versus c09_f1. c09_f1 itself reached the stage and stays in the results directory, but no control pairing uses it.

Remaining sample: **19 pairs, 9 controls, 1 repeat** (49 runs). The P-D12 rule is applied to this sample unchanged. This is a missing-data decision and is reported as one: one of 20 pairs could not be scored.

## 5. Freeze block for the amended instrument
| instrument file | SHA-256 | change |
|---|---|---|
| `analysis/pd12_analysis.py` | `8c3a1f933b608efd2620b6dab10047a564bbac7e4d481e2a0324f0b47e951df1` | none |
| `analysis/pd12_config.json` | `32d3bc9cb19127e2ba4edd4a2bd276a83fc410b2d408efb29008086d6ff557b9` | pair 9 and control pair 9 moved to `retired`; note and `amendment` field added; every other field identical |
| `src/formation_run.c`, `fragmentation.c`, `scripts/setup.sh` | as in P-D12 | none |

## 6. Harness stop, logged as P-D12-responses.md requires
The workflow chain (`.github/workflows/pd12.yml`) was resuming p09_f1 every 5.5 hours with no round limit (288 sessions by 12 December 2026). Stop reason: the run cannot reach the stage and was consuming compute for no possible result. The reason is unrelated to any stripping result, none having been computed. The in-progress round at the time of this commit was cancelled by hand; its partial session wrote nothing that the analysis reads. [CL, approved by CBH]

## 7. Publish-either-way
Unchanged from P-D12: the verdict on the 19-pair sample is reported in the README and the Stage 2 working document at equal prominence whatever it is, together with the fact that pair 9 was retired under this amendment.

*Signed (committed):* Christopher Blake Head (CBH), with Claude [CL] as drafter, 2026-12-12 UTC.
