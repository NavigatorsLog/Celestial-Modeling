# Navigator's Log R&D: rocky-planet formation runs

Status: DRAFT [CL], 4 October 2026. Nothing here is frozen or certified yet.

Part of the Tunable Rocky Planet Water Model (Navigator's Log R&D, Christopher Blake Head, ORCID 0009-0004-2308-6051). This repository holds the N-body accretion runs behind decision D10: the model grows its own rocky planets instead of importing published outcomes. The specification and the Stage 2 working document (process inventory, decisions D10 to D12, the P-D12 preregistration) live in Google Docs and are the source of record for every decision.

Decision markers: [CBH] marks a decision by Christopher Blake Head; [CL] marks a decision or proposal that originated with Claude and stands until CBH confirms it.

## Pinned toolchain
- REBOUND 4.4.10 (C version), integrator TRACE.
- Fragmentation module by Childs and Steffen (2022, MNRAS 511:1848), github.com/annacrnn/rebound_fragmentation, commit d67ab2b, used unmodified.
- scripts/setup.sh fetches both, builds src/formation_run.c, and writes SHA-256 hashes to build/build_hashes.txt.

Known issue [CL]: in the module's hit-and-run branch, the interacting fraction beta is computed without density, so it is not the pure fraction its paper defines. P-D12 uses the module unmodified; any fix would be a new instrument and needs a new preregistration.

## What runs
- src/formation_run.c: 154-body Chambers (2013) bimodal disk (14 embryos of 0.093 and 140 planetesimals of 0.0093 Earth masses, 0.3 to 2.0 AU), Jupiter and Saturn on current orbits, 6-day step, density 3 g/cm3, minimum fragment mass half a planetesimal. Arguments: seed, expansion factor, simulated-time cap, wall-clock limit. It saves and resumes on its own, so long runs are split into sessions.
- Two inputs are inferred, not read from the source, and are flagged in the code: the body masses (from the published total) and the surface density starting from zero at 0.3 AU.

## Files
- src/formation_run.c (v2): the simulation. v2 adds collision_log.csv (it separates hit-and-run from partial accretion, which the module's own report gives the same code), a small-body pool column, and an optional stop rule. Physics is unchanged from v1; a same-seed check reproduced v1's collision sequence exactly.
- analysis/b0_summary.py: exploratory B0 summary.
- analysis/pd12_analysis.py and analysis/pd12_config.json: the P-D12 analysis and its run list. Frozen and certified (see preregistrations/P-D12.md). Amended 12 December 2026 by preregistrations/P-D12a.md: run p09_f1 could never reach the matched stage (no collision for 226 Myr, pool frozen above the threshold), so pair 9 and control pair 9 were retired under a result-blind rule before any statistic was computed; 49 runs remain (19 pairs, 9 controls, 1 repeat).
- .github/workflows/b0.yml (v3), publish-results.yml, pd12.yml. pd12.yml refuses to run until pd12_config.json says certified, and chains its own 5.5-hour rounds until every run reaches the matched stage.

## Runs planned
1. B0 (exploratory): one real-size and one 3x run from seed 900001, one 6-hour session each, via the "B0 benchmark" workflow. It measures cost and sets the P-D12 matched-stage fraction. It is never evidence about inflation, and its seed is never reused.
2. P-D12 (confirmatory, preregistered): 20 paired runs (real size and 3x, same seed per pair), 10 extra real-size control runs, and one same-seed repeat. The analysis script is frozen and hashed, and the preregistration must pass its certification check, before any P-D12 run starts.

## Publish either way
## P-D12 verdict: INSTRUMENT FAILURE (12 December 2026)

The frozen analysis (pd12_analysis.py, SHA-256 8c3a1f93..., config 32d3bc9c... after amendment P-D12a) was run once, on 12 December 2026, and returned **INSTRUMENT FAILURE**: the reproducibility ceiling failed. The same-seed repeat (rep_p01_f1) does not reproduce its original (p01_f1). The two collision logs agree for the first 41 collisions, to 2.147 Myr, then diverge; the original reached the matched stage at 5.70 Myr, the repeat at 4.47 Myr. Under the preregistration this ends P-D12: no pair statistic (R, dF) was examined and none is reported. The result file is results/pd12/VERDICT.json.

What this means in plain language: the test was built so that it would refuse to give an answer if the simulation could not give the same answer twice from the same starting point. It could not, so the test gives no answer about radius inflation, and that is the correct outcome, not a failure of the method.

Diagnosis, from the logs only [CL]: the divergence point lies inside a session for both runs, so it is not a resume bug at the boundary itself. Two causes remain and cannot be separated with the saved files: (1) the runs were resumed at different simulated times (p01_f1 at 1.64 and 2.27 Myr around the divergence, the repeat at 1.84 Myr), so the saved state may not be bit-complete; (2) each run's sessions landed on five different processor models (AMD EPYC 7763, 9V45, 9V74; Intel Xeon 8573C, 6973P), while the October bit-identity check covered only EPYC 7763 against Xeon 8370C or 8573C. Any fix is a new instrument and needs a new preregistration. Separately, run p09_f1 never reached the stage and was retired under P-D12a before the analysis ran; that retirement is now beside the point but stays on record.

## License
GPL-3.0 [CBH], see LICENSE. It matches the GPL-3.0 fragmentation module compiled into formation_run.
