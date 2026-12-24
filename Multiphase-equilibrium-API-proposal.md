CoolProp needs a way to return more than two phases.  Today a mixture state holds one liquid, one vapor and a vapor fraction `Q`, so a second liquid has nowhere to go, and a split that the solver misses looks the same as a verified single phase.  This page proposes a new call, `AbstractState.equilibrium()`, and asks people who have built such interfaces what they would do differently.

> **Status: proposal, December 2026.**  Nothing here is implemented, and all of it can change.  The three-phase solver itself is separate, later work.  This page is about the interface.

**Comments are welcome from anyone, and especially from developers of the libraries below.**  Please reply in the [discussion thread](https://github.com/CoolProp/CoolProp/discussions/3649).  If we describe your library wrongly, please tell us and we will fix it.

**Contents**
* [Questions for you](#questions-for-you)
* [What it would look like](#what-it-would-look-like)
* [What other libraries do](#what-other-libraries-do)
* [The proposal in detail](#the-proposal-in-detail)
* [What it costs](#what-it-costs)
* [How it fits with `update()`](#how-it-fits-with-update)

# Questions for you

1. **Search control.**  Should a caller choose the *kinds* of phases to look for, a maximum *number*, or a level of effort?  We propose a maximum number, a VLE-only switch and three effort levels.
2. **Trust.**  We want to report "the equations are solved" separately from "each phase was tested for stability".  Is that distinction useful to your users, or just noise?
3. **Tolerances.**  Should a caller set a tolerance on the *answer* (largest fugacity mismatch), on the *solver* (iterations, step size), or neither?
4. **Phase labels.**  How do you name two liquids, or two dense phases near a critical point?  Do users rely on the names?
5. **Failure.**  When a flash does not converge, should it raise an error or return its best attempt, marked as such?
6. **Regrets.**  What in your own multiphase interface would you change if you could start again?
7. **Common ground.**  Would a shared result layout or a shared set of test cases across libraries be worth having?

# What it would look like

The answers in the comments are what we expect; this code does not run yet.

```python
AS = AbstractState("HEOS", "Nitrogen&Methane&Ethane&Butane&Pentane")
AS.set_mole_fractions([0.3797, 0.3225, 0.278, 0.0014, 0.0184])
r = AS.equilibrium(PT_INPUTS, 1.2e6, 112.175, options={"search": "thorough"})

r.converged                   # True
r.stability                   # "no_instability_found"
[ph.kind for ph in r.phases]  # ["liquid_like", "liquid_like"]
r.phases[0].fraction, r.phases[0].x, r.phases[0].rhomolar
r.phases[1].hmolar            # common properties are already there
r.phases[1].state().cpmolar() # any other property of that phase

r2 = AS.equilibrium(PT_INPUTS, 1.2e6, 113.175, guess=r)   # start from a previous answer
```

The call does not change `AS`.  The first use we have in mind is a single flash, where a clear answer matters more than the last bit of speed.

# What other libraries do

This is our reading of source code and documentation on 23 December 2026.  It covers the T-P flash only, and it is not a ranking.  **Please correct it.**

| Library | What comes back | How the search is controlled | Tolerances | How a problem shows |
|---|---|---|---|---|
| [Clapeyron.jl](https://github.com/ClapeyronThermo/Clapeyron.jl/blob/ea04e5c/src/methods/property_solvers/multicomponent/tp_flash/multiphase.jl), `MultiPhaseTPFlash` | `FlashResult`: compositions, fractions, volumes, plus the index of the vapor and of the first solid | a method object: `max_phases`, `full_tpd`, `phase_iters`, initial guesses; phases are added and removed until all are stable | per call (`K_tol`, iteration counts) | we found no convergence flag in the result; progress is logged with `verbose` |
| [NeqSim](https://github.com/equinor/neqsim/blob/0fdbcf5/src/main/java/neqsim/thermo/system/SystemThermo.java) | the fluid object itself is updated, up to 6 phases | `setMultiPhaseCheck` (off by default), an enhanced check, and a maximum number of phases (2 by default) | internal; an optional refinement to a given fugacity tolerance for some models | exceptions, including checks on phase fractions and material balance |
| [thermo](https://github.com/CalebBell/thermo/blob/2bb466e/thermo/flash/flash_vln.py), `FlashVLN` | `EquilibriumState`: gas, liquids, phase fractions | the number of liquid models supplied is the maximum number of liquids | attributes of the flash class | exceptions, plus a `flash_convergence` dictionary documented as subject to change |
| [ThermoPack](https://github.com/thermotools/thermopack/blob/d68c794/addon/pycThermopack/thermopack/thermo.py), Python `two_phase_tpflash` | `x`, `y`, two phase fractions, a phase flag | two phases in this call; phase envelopes and binary diagrams can include further phases | mostly internal | the phase flag, including one for "no physical root" |
| [DARTS-flash](https://gitlab.com/open-darts/darts-flash/-/blob/cf4b0408/cpp/flash/include/dartsflash/flash/flash.hpp), `PTFlash` | a results object with the phases, their amounts and derivatives; hydrates and other solids included | the models supplied decide which phases can appear; a previous result can be the starting point | dozens of named parameters, for the stability test, the split and Rachford-Rice separately | an outcome code: confirmed by the stability test, marginally unstable but accepted, accepted near a critical point, best state found but unconfirmed, or no state found |
| [DWSIM](https://github.com/DanWBR/dwsim/blob/1abf72d/DWSIM.Thermodynamics/FlashAlgorithms/UniversalFlash.vb) (a process simulator) | amounts and compositions of a vapor, two liquids and a solid | the calculation can be forced to a type such as VLE, VLLE or SVLLE; settings for how hard the three-phase stability test looks and which components it tries | settings, per loop | exceptions; an optional validation of the answer, off by default |
| [phasepy](https://github.com/gustavochm/phasepy/blob/9376df1/phasepy/equilibrium/multiflash.py), `multiflash` | compositions, phase fractions and a stability variable for each phase but the first | the caller lists the phases, for example `['L', 'L', 'V']`, and supplies a guess for each | per call (`K_tol`) | with `full_output`, the final errors and iteration count |
| [yaeos](https://github.com/ipqa-research/yaeos/blob/7f488f6/doc/page/usage/phase_equilibrium/multiphase.md), Fortran `pt_mp_flash` | main phases plus one reference phase, their fractions and the density root used for each | automatic, up to three phases; the Python `flash_pt_mp` takes a guess for every phase | internal in Fortran; an iteration limit in Python | its documentation says there is no convergence status; Python returns the iterations and residuals |
| [FeOs](https://github.com/feos-org/feos/blob/8182540/crates/feos-core/src/phase_equilibria/tp_flash.rs), `tp_flash` | two full state objects and phase fractions; the type allows any number of phases | two phases in this call; stability analysis is a separate call | per call (`SolverOptions`) | errors, including one for "no phase split" |
| [teqp](https://github.com/usnistgov/teqp), VLLE functions | densities of each component in each phase | the caller supplies a guess for every phase | per call | a return code |
| TREND, `FLASH3` | arrays with room for 5 phases, each with type, composition and fraction | none in the call that we could see | none in the call that we could see | an error code |
| REFPROP, `REFPROPdll` | `x`, `y`, `q`; `x3` is reserved for a second liquid | we found no documented liquid-liquid search | none in the call | an error code |
| [CAPE-OPEN 1.1](https://www.colan.org/wp-content/uploads/2015/05/CO_Thermo_1.1_Specification_311.pdf) (a standard, not a library) | a list of labelled phases | the caller lists the phases that may appear | none in the call | exceptions |

For TREND we had only a third-party wrapper to read, so that row is the least certain.

**What we take from this:**
* The interfaces that go beyond two phases mostly return a list or array of phases, each with an amount and a composition.  We propose the same.
* Search control differs widely: a maximum number of phases, a list of phases, a type of calculation, a level of effort, or the set of models supplied.  That is question 1.
* Tolerances range from none in the call to dozens of parameters.  That is question 3.
* Many solvers test stability inside, and some repeat the test until every phase passes.  A few report something about it, each in its own way.  DARTS-flash comes closest to what we want: one outcome code says whether the stability test confirmed the answer.  phasepy returns stability variables.  We did not find one that reports convergence and the stability of each phase as two separate answers, and a single code like the one in DARTS-flash may be the better design.  That is question 2, and the claim we would most like checked.
* A feed that does not split is an ordinary answer in some libraries and an error in FeOs.  We propose an ordinary answer with one phase.

We left out [MultiComponentFlash.jl](https://github.com/moyner/MultiComponentFlash.jl) (two phases, built for fast loops) and [Reaktoro](https://github.com/reaktoro/reaktoro), [Cantera](https://github.com/Cantera/cantera) and [pycalphad](https://github.com/pycalphad/pycalphad), which focus on reacting systems or materials.  If something there should change our minds, or if we missed a library, please say so.

# The proposal in detail

**Result.**  Each phase carries its molar fraction, composition, density, enthalpy, entropy, internal energy, Gibbs energy, a label, a stability verdict and the lowest tangent plane distance found.  Phases are sorted by molar density, lightest first.  The result adds the bulk properties, `converged`, the worst stability verdict, the largest fugacity mismatch between phases, the material balance error, and a message when there is something to report.

**Options.**  A dictionary in Python, a struct in C++, a JSON string in C.  Unknown keys raise an error.

| Option | Values | Default | Meaning |
|---|---|---|---|
| `max_phases` | an integer, or none | none | most phases to return; none means as many as the solver supports |
| `splits` | `"any"`, `"vle_only"` | `"any"` | `"vle_only"` leaves out liquid-liquid splits |
| `search` | `"quick"`, `"standard"`, `"thorough"` | `"standard"` | see below |
| `fugacity_tol` | a positive number | 1e-5 | largest difference in ln f between phases that counts as converged |

* `quick` finds phases and does not test the answer.
* `standard` also runs a tangent plane stability test on every phase.
* `thorough` adds a trial phase close to each pure component.

**Stability verdicts.**  `no_instability_found`, `not_tested`, `inconclusive` and `unstable`.  The first is worded with care: a finite search cannot prove stability.

**Convergence and stability are independent.**  A two-phase answer can satisfy every equation and still be metastable, because a third phase would lower the Gibbs energy.  It is returned as converged *and* unstable.

**Labels.**  `vapor_like` or `liquid_like`, from the density of the phase relative to the reducing density at its own composition.  This is a label, not a claim about which side of a critical point the phase is on.

**Failure.**  Bad input raises an error.  A numerical failure returns the best attempt with `converged = False` and the reason.

**C interface.**  One function runs the flash and returns a handle to the result.  Others read phase *k* and free the handle.  Options travel as a JSON string, so new ones do not change any signature.

**First version.**  Pressure and temperature as inputs; the HEOS, GERG, SRK and PR backends; C++, Python and C; no solids, hydrates, electrolytes or reactions.  It finds up to two phases until the three-phase solver exists, but tells you when one of them tests unstable.

# What it costs

Median times in microseconds, from a development version of December 2026 on one Mac.

| Two-phase case | Today's P-T flash | Stability test of both phases |
|---|---|---|
| Methane/ethane, HEOS | 159 | 343 |
| N₂/C₁/C₂/nC₄/nC₅, HEOS | 406 | 1038 |
| N₂/C₁/C₂/nC₄/nC₅, HEOS, two liquids | 6079 | 8518 |
| 10-component natural gas, HEOS | 1390 | 2210 |
| N₂/C₁/C₂/nC₄/nC₅, PR | 574 | 295 |

So we estimate that `standard` takes about 1.5 to 3.6 times as long as today's flash for these states, and that `quick` takes about the same time.  `thorough` has not been measured.

# How it fits with `update()`

`update()` and `Q` keep working as they do now.

1. **First version.**  `equilibrium()` wraps the existing P-T flash and adds the checks and the new result.
2. **Shared core.**  Both calls move onto one internal solver that returns a list of phases.  `update()` fills its two-phase slots from that list and must give the same numbers as before.
3. **Three phases.**  `equilibrium()` returns them.  `update()` has room for only two, so the current idea is that it raises an error pointing to `equilibrium()`.

---
*The survey and a draft of this page were prepared with Claude (Anthropic).*
