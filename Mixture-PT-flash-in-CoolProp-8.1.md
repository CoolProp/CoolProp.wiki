CoolProp 8.1 changes how the `HEOS` and `GERG2008` backends do a pressure-temperature flash of a mixture, `AS.update(CoolProp.PT_INPUTS, p, T)` or `PropsSI(..., "P", p, "T", T, "Methane[0.5]&Ethane[0.5]")`.  On the twelve mixtures benchmarked here it is 20 to 190 times faster than 8.0.0 for the median state, and 7 to 185 times faster in total time.  It also no longer fails where 8.0.0 failed on about 1,000 of the 120,000 states.  Against REFPROP 10's `TPFLSH`, using the same equation of state, it is faster for the median state on 11 of the 12 mixtures, and faster in total time on 11.  This page explains what changed, shows the measurements, and lists what is still wrong.

> **Status, 6 November 2026:** 8.1 is not released yet.  This page describes 8.1 as planned: the Chebyshev density solver on by default, and [#3536](https://github.com/CoolProp/CoolProp/pull/3536), [#3537](https://github.com/CoolProp/CoolProp/pull/3537) and [#3538](https://github.com/CoolProp/CoolProp/pull/3538) merged.  The numbers were measured on master 8eb3b778e with those three pull requests merged in and the solver turned on with `COOLPROP_CHEBYSHEV_DENSITY_SOLVER=true`.  On current master the solver is still off by default; see [below](#how-the-density-solve-works-now) for how to turn it on.  The numbers will be re-measured on the release candidate.

**Contents**
* [What changed](#what-changed)
* [How the density solve works now](#how-the-density-solve-works-now)
* [Speed: 8.1 against 8.0](#speed-81-against-80)
* [Speed and accuracy: 8.1 against REFPROP](#speed-and-accuracy-81-against-refprop)
* [Known problems](#known-problems)
* [How the benchmark was run](#how-the-benchmark-was-run)

# What changed

A mixture PT flash has two parts.  The **stability test** asks whether the feed at (T, p) would lower its Gibbs energy by splitting into two phases.  It tries several trial compositions and minimizes the tangent-plane distance for each one.  If the feed is unstable, the **phase split** then solves for the compositions of the two phases and the vapor fraction.  Both parts call the same inner routine over and over: given T, p and a composition, find the density.  A single flash can solve for a density a hundred times or more.

In 8.0.0 that inner routine was expensive.  Before it looked for the density, it located the two stationary points of p(ρ), the spinodals, using Halley's method on dp/dρ = 0.  It started once from ρ ≈ 0 and up to four times from the maximum density, allowing up to 100 iterations each.  Above the critical temperature p(ρ) has no stationary points, so Halley fails there: an exception is thrown and caught, and the routine falls back to stepping through the density in fixed increments.  Every step evaluated the full set of residual Helmholtz derivatives.  Profiling 8.0.0 on a methane/ethane mixture puts 89% of the flash time in this one routine.

The changes in 8.1, in the order they were merged:

| Change | Pull request | Effect |
|---|---|---|
| The density solve evaluates only the δ-derivatives of αʳ that it needs | [#3273](https://github.com/CoolProp/CoolProp/pull/3273) | 1.8 to 2.7× faster, same answers |
| The p,T flash stops recomputing derivatives it already has | [#3360](https://github.com/CoolProp/CoolProp/pull/3360) | 1.2 to 1.3× faster |
| A subcooled liquid no longer returns a spurious middle root; the near-dew split converges | [#3284](https://github.com/CoolProp/CoolProp/pull/3284), [#3357](https://github.com/CoolProp/CoolProp/pull/3357) | correctness |
| The second-order TPD minimizer is skipped for a trial that successive substitution already found stable | [#3427](https://github.com/CoolProp/CoolProp/pull/3427) | fewer density solves: 1.4 to 10× faster |
| A small, nearly pure incipient phase, such as water condensing out of CO₂, is found | [#3272](https://github.com/CoolProp/CoolProp/pull/3272) | correctness, at some cost in speed |
| Near-pure stability trials, and successive substitution started from a flash | [#3451](https://github.com/CoolProp/CoolProp/pull/3451) | recovers most of that cost |
| Strict GERG-2004 and GERG-2008 backends, e.g. `GERG2008::Methane&Ethane` | [#3314](https://github.com/CoolProp/CoolProp/pull/3314) | new backend |
| **Chebyshev density solver**: every density root at once, from Chebyshev tables of the pressure equation | [#3457](https://github.com/CoolProp/CoolProp/pull/3457), [#3460](https://github.com/CoolProp/CoolProp/pull/3460), [#3461](https://github.com/CoolProp/CoolProp/pull/3461), [#3462](https://github.com/CoolProp/CoolProp/pull/3462) | 3 to 22× faster, on top of everything above |
| Warm-started density solves use the δ-only residual; the reducing-function composition derivatives are computed once per state | [#3536](https://github.com/CoolProp/CoolProp/pull/3536), [#3537](https://github.com/CoolProp/CoolProp/pull/3537), [#3538](https://github.com/CoolProp/CoolProp/pull/3538) | up to 1.17× on the mixtures below |
| The Chebyshev density solver is on by default | pending | |

The table below shows how much each step contributed.  It gives the mean time per flash over the same 300 random states per mixture, on the `HEOS` backend, one build at a time, single-threaded.  Each row is master at the merge commit of the pull requests named.

| Build | C1/C2 50/50 | N₂/O₂/Ar | R454B | CO₂/H₂O 99/1 |
|---|---|---|---|---|
| 8.0.0 | 14.1 ms | 11.7 ms | 8.0 ms | 26.8 ms |
| #3273: δ-only derivatives in the density solve | 5.7 ms | 5.2 ms | 4.9 ms | 9.4 ms |
| #3360: no recomputed derivatives | 4.7 ms | 3.9 ms | 3.7 ms | 7.7 ms |
| #3284, #3357, #3427: TPD minimizer skipped when not needed | 1.6 ms | 1.9 ms | 0.35 ms | 5.4 ms |
| #3272: near-pure incipient phases | 1.6 ms | 1.9 ms | 0.35 ms | 6.2 ms |
| #3451: near-pure trials, flash-first successive substitution | 2.4 ms | 1.8 ms | 0.34 ms | 4.1 ms |
| #3462: Chebyshev density solver, turned on | 0.12 ms | 0.38 ms | 0.067 ms | 1.33 ms |
| #3536, #3537, #3538 | 0.11 ms | 0.34 ms | 0.066 ms | 1.36 ms |

#3272 and #3451 trade some speed for correctness, which is why the methane/ethane time goes up between those rows.  Over the same span that mixture finds two more two-phase states, and the one state 8.0.0 failed on now converges.

# How the density solve works now

At a given T and mixture composition x, write the pressure equation in the reduced density δ = ρ/ρr(x), with τ = Tr(x)/T:

    G(δ) = δ Z(δ) − t = 0,    t = p / (ρr R T),    Z = 1 + δ ∂αʳ/∂δ

Every term of a multi-fluid Helmholtz model, whether it belongs to a pure fluid or to a departure function, is a function of τ times a function of δ.  Terms with the same δ-part are grouped.  Z − 1 is then a sum of a few dozen fixed functions of δ, each with a weight that depends only on T and x.

* **Once per set of components**, each of those δ-functions is fitted by Chebyshev series of degree 16 on adaptive pieces of [0, δmax], and the fit error on every piece is measured and bounded.
* **Once per (T, x)**, the fits are combined with their weights into G on every piece.  The non-analytic critical-region terms of IAPWS-95 and Span-Wagner type do not factor into a function of τ times a function of δ.  They are tabulated once per fluid as 2-D Chebyshev tables in (τ, δ), and where a table is not accurate enough the terms are fitted at the actual τ.
* **Once per pressure**, the constant coefficient is shifted by −t, and every real root on every piece is isolated by Bernstein subdivision, with the error bound as the sign tolerance.  Each root is isolated in an interval, or the solver reports that it cannot certify that interval.

This gives every density root at once, without searching for the spinodals.  The root kept is chosen from the mechanically stable roots on the vapor branch (below the first local maximum of δZ) and on the liquid branch (above the last local minimum): the one with the lower Gibbs energy wins, and it is polished by a bracketed Newton iteration on the true equation of state.  The branch rule comes before the Gibbs energy because taking the lowest Gibbs energy over *all* roots can pick a root in a spurious well of αʳ between the branches.

The tables cover a fixed rectangle in (τ, δ), and nothing is extrapolated.  The solver returns no answer outside that rectangle, for models with terms that do not factor (SAFT association, cubic, Gao-B), and when a root cannot be certified.  In those cases the flash falls back to the previous density solver.

The solver is controlled by the configuration key `CHEBYSHEV_DENSITY_SOLVER`, e.g. `CoolProp::set_config_bool(CoolProp::CHEBYSHEV_DENSITY_SOLVER, true)` in C++, or the environment variable `COOLPROP_CHEBYSHEV_DENSITY_SOLVER=true`.  Until it becomes the default it is off unless set; once it is the default, set it to `false` to go back to the previous density solver.

# Speed: 8.1 against 8.0

8.0.0 has no `GERG2008` backend.  To compare like with like, both versions are run here on `HEOS` for every mixture, which uses CoolProp's reference pure-fluid equations of state and its own binary interaction data.

The two versions were run at different times, under different machine loads, on a processor with both performance and efficiency cores.  The absolute times of the two runs are therefore not comparable.  Instead, each CoolProp time is divided by the time REFPROP's `TPFLSH` takes for the same state, measured in the same process immediately after it.  `TPFLSH` uses GERG-2008 for the GERG mixtures, REFPROP's default model for R454B, and EOS-CG for CO₂/water, as in the REFPROP comparison below.

![8.0.0 and 8.1 PT flash time relative to REFPROP TPFLSH, per mixture](images/pt-flash-8.1/v80_v81_summary.png)

| Mixture | 8.0.0 time / TPFLSH time, median | 8.1 time / TPFLSH time, median | 8.1 faster than 8.0.0, median / total | 8.0.0 failures | 8.1 failures |
|---|---|---|---|---|---|
| C1/C2 50/50 | 162 | 0.89 | 182× / 134× | 3 | 0 |
| C1/C2/C3 50/30/20 | 146 | 0.78 | 187× / 127× | 7 | 0 |
| Amarillo natural gas (10 components) | 49 | 0.35 | 143× / 80× | 12 | 0 |
| C1/H2S 50/50 | 76 | 0.48 | 157× / 86× | 0 | 0 |
| humid air, x_w = 0.02 | 73 | 0.63 | 117× / 24× | 487 | 0 |
| R454B | 75 | 0.52 | 143× / 185× | 0 | 0 |
| N2/C1/C2/nC4/nC5 | 78 | 0.70 | 112× / 22× | 50 | 0 |
| CO2/H2 96.77/3.23 | 80 | 1.20 | 67× / 101× | 352 | 0 |
| CO2/N2/O2/He | 47 | 0.65 | 72× / 92× | 38 | 0 |
| N2/O2/Ar (O2-enriched air) | 104 | 4.76 | 22× / 44× | 0 | 0 |
| CO2/H2O 99/1 | 65 | 0.72 | 89× / 24× | 4 | 0 |
| CO2/H2O 50/50 | 1.5 | 0.07 | 22× / 6.7× | 23 | 0 |

A failure is a flash that throws an exception instead of returning a state.  8.0.0 failed on 976 of the 120,000 states, mostly humid air and CO₂/H₂; 8.1 failed on none.

# Speed and accuracy: 8.1 against REFPROP

This comparison uses the same model in both codes wherever both codes have it:
* GERG-2008 for the natural-gas, air and CO₂ mixtures: `GERG2008` in CoolProp, `FLAGS("GERG", 1)` in REFPROP;
* the Gernert-Span EOS-CG model for CO₂/water, which is the default model in both codes.

R454B is CoolProp's `HEOS` against REFPROP's default mixture model.  The two use different binary parameters, so R454B is timed but its answers are not scored.

Each point in the figure is one state, colored by CoolProp's time divided by `TPFLSH`'s time, on a log scale: blue is faster than REFPROP, red is slower.  States that CoolProp returns as two-phase are outlined.  The markers show states where one of the two codes gave a wrong answer, as defined below.

[![CoolProp 8.1 PT flash time relative to REFPROP 10 TPFLSH, per state](images/pt-flash-8.1/v81_vs_refprop.png)](images/pt-flash-8.1/v81_vs_refprop.pdf)

Click the figure, or [open the PDF](images/pt-flash-8.1/v81_vs_refprop.pdf) (4.6 MB), for one page per mixture at full size.  The panel titles leave out states where either code raised an error, so their total-time ratios can differ slightly from the table below.

| Mixture | Model | 8.1 median | TPFLSH median | Median of per-state ratio | Total-time ratio | States where 8.1 is faster |
|---|---|---|---|---|---|---|
| C1/C2 50/50 | GERG-2008 | 38 µs | 71 µs | 1.7× faster | 4.7× faster | 81% |
| C1/C2/C3 50/30/20 | GERG-2008 | 61 µs | 145 µs | 1.8× faster | 4.0× faster | 83% |
| Amarillo natural gas (10 components) | GERG-2008 | 362 µs | 1.2 ms | 3.8× faster | 3.4× faster | 84% |
| C1/H2S 50/50 | GERG-2008 | 32 µs | 66 µs | 2.7× faster | 13× faster | 91% |
| humid air, x_w = 0.02 | GERG-2008 | 210 µs | 314 µs | 4.5× faster | 15× faster | 71% |
| R454B | HEOS against REFPROP default | 62 µs | 99 µs | 1.9× faster | 5.5× faster | 79% |
| N2/C1/C2/nC4/nC5 | GERG-2008 | 463 µs | 846 µs | 1.8× faster | 1.2× faster | 65% |
| CO2/H2 96.77/3.23 | GERG-2008 | 36 µs | 72 µs | 2.1× faster | 10× faster | 92% |
| CO2/N2/O2/He | GERG-2008 | 70 µs | 225 µs | 3.3× faster | 7.6× faster | 99% |
| N2/O2/Ar (O2-enriched air) | GERG-2008 | 206 µs | 90 µs | 3.0× slower | 3.2× faster | 32% |
| CO2/H2O 99/1 | EOS-CG | 334 µs | 207 µs | 1.4× faster | 1.5× slower | 58% |
| CO2/H2O 50/50 | EOS-CG | 238 µs | 4.0 ms | 14× faster | 5.2× faster | 84% |

The total-time ratio is often more favorable to CoolProp than the median, because `TPFLSH` has the longer tail of slow states.  The exceptions are N2/C1/C2/nC4/nC5 and CO₂/H₂O 99/1, where CoolProp has the longer tail.

**How the answers are checked.**  Neither code is assumed to be right.  Every state is checked against a reference computed with REFPROP's own routines only, using no CoolProp code:
1. every single-phase density root is found;
2. a Michelsen stability test is run from many trial compositions;
3. if the feed is unstable, the split is converged and checked.

Each code's answer at each state is then put in one category:

* **ok**: the right phase, and the density within 1e-4 relative of the reference;
* **loose**: the right phase, and the density within 1e-3;
* **wrong**: a false split, or a density more than 1e-3 off;
* **missed split**: the reference finds a split and the code returns a single phase;
* **error**: the code returned an error instead of a state.

| Mixture | 8.1 ok | 8.1 loose | 8.1 wrong | 8.1 missed split | TPFLSH ok | TPFLSH loose | TPFLSH wrong | TPFLSH missed split | TPFLSH error |
|---|---|---|---|---|---|---|---|---|---|
| C1/C2 50/50 | 9999 | 0 | 0 | 0 | 9943 | 27 | 29 | 0 | 0 |
| C1/C2/C3 50/30/20 | 10000 | 0 | 0 | 0 | 9947 | 27 | 26 | 0 | 0 |
| Amarillo natural gas | 10000 | 0 | 0 | 0 | 9875 | 77 | 16 | 22 | 10 |
| C1/H2S 50/50 | 9995 | 0 | 5 | 0 | 9680 | 9 | 8 | 153 | 150 |
| humid air | 10000 | 0 | 0 | 0 | 8677 | 10 | 42 | 1271 | 0 |
| N2/C1/C2/nC4/nC5 | 9997 | 0 | 1 | 0 | 9678 | 2 | 4 | 303 | 11 |
| CO2/H2 | 9983 | 0 | 16 | 0 | 9757 | 1 | 241 | 0 | 0 |
| CO2/N2/O2/He | 9975 | 0 | 25 | 0 | 9828 | 1 | 171 | 0 | 0 |
| N2/O2/Ar | 10000 | 0 | 0 | 0 | 9665 | 77 | 258 | 0 | 0 |
| CO2/H2O 99/1 | 9860 | 7 | 13 | 0 | 8893 | 0 | 54 | 909 | 24 |
| CO2/H2O 50/50 | 9614 | 0 | 73 | 1 | 8836 | 0 | 314 | 0 | 538 |

"Loose" includes states reported as two-phase where the reference is single phase but the density is within 1e-4.  States where the reference itself did not converge are left out: up to 312 per mixture, almost all of them CO₂/water; CoolProp returned no errors.  Most of the splits `TPFLSH` misses are water condensing out of humid air or CO₂, or a second liquid phase.

# Known problems

The table above flags 141 CoolProp answers out of 110,000 (R454B is not scored).  Each of them was examined individually by comparing the Gibbs energy of CoolProp's answer, of the best single-phase root, and of an independent split, and by running a stability test on each split:

* **41 states use an unphysical density root**: 16 in CO₂/H₂ and 25 in CO₂/N₂/O₂/He, at about 240 to 260 K and 15 to 28 MPa.  The CO₂-rich trial phase lands on a density near 10,980 mol/m³, which lies in a loop of GERG-2008's αʳ for CO₂ between the physical branches.  The warm-started density solve inside the stability test and the phase split accepts this root without checking which branch it is on.  On the physical roots the feed is stable, and its single-phase density agrees with the reference.  A fix that adds that branch check is planned.
* **16 states converge to the wrong split**: 12 in CO₂/H₂O 99/1 at low pressure, 2 in C1/H₂S, 1 in N2/C1/C2/nC4/nC5, and 1 in CO₂/H₂O 50/50.  The split converges, but the result is not stable; the flash does not yet run a stability test on its own result.
* **36 CO₂/H₂O states near 250 K and 2 to 17 MPa** are probably three-phase (vapor and two liquids): neither code's two-phase split is stable there.  A two-phase flash cannot represent these states.
* **48 states are wrong in the reference, not in CoolProp**: 45 in CO₂/H₂O 50/50 at low pressure, and 3 in C1/H₂S.  At these states CoolProp, `TPFLSH` and the independent split agree with one another and disagree with the reference.  They are counted against CoolProp above and listed here for completeness.

Speed:
* N2/O2/Ar is 3.0× slower than `TPFLSH` for the median state, though faster in total.  About 18% of its time is spent unwinding exceptions in the warm-started density solves and the split, which use exceptions for normal control flow.
* CO₂/H₂O 99/1 is 1.5× slower than `TPFLSH` in total.  A quarter of its time goes into assembling the Chebyshev tables, which for EOS-CG include the non-analytic terms.
* The slowest areas relative to `TPFLSH`, shown in red in the map above, are N2/O2/Ar above about 130 K, humid air at high pressure, and the Amarillo gas above about 300 K and 5 MPa.

# How the benchmark was run

* **States**: 10,000 per mixture, with T uniform over the mixture's range and p log-uniform from 10 kPa to 30 MPa, drawn from a fixed seed so every run uses the same states.  The states are visited in random order through a single `AbstractState`, so a state gets no useful warm start from the one before it.
* **Timing**: each state is timed three times and the minimum is kept.  CoolProp and `TPFLSH` are timed alternately, state by state, in the same process.  The mixtures run as parallel processes, four at a time for the REFPROP comparison and seven at a time for 8.0.0.  Absolute times therefore depend on the machine load and on which core a process lands on; the ratio to `TPFLSH` does not.
* **Machine**: Apple M1 (4 performance and 4 efficiency cores), macOS 27.2, Apple clang 21, CoolProp built as a static library with `CMAKE_BUILD_TYPE=Release`, REFPROP 10.
* **Builds**: 8.0.0 is tag `v8.0.0` (ae81610e7).  8.1 is master 8eb3b778e with #3536, #3537 and #3538 merged in, run with `COOLPROP_CHEBYSHEV_DENSITY_SOLVER=true`.
* **Code**: the benchmark (`bench_ratio.cpp`), the REFPROP-only reference (`tools/rp_truth_n.cpp`), the scoring (`tools/score_all.py`) and the plotting (`plot_ratio_pT.py`) are in [`dev/autodiff_spike`](https://github.com/CoolProp/CoolProp/tree/afe87c889/dev/autodiff_spike) on the `claude/cheb-density-ptflash` branch.  Two changes made for this page are not in that branch yet: a `BENCH_CP_BACKEND` override, used to run 8.0.0 on `HEOS`, and a `model:` argument for the plot caption.
