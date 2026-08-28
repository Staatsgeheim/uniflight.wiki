# UniFlight wiki

Planet-agnostic **3-DOF / 6-DOF** research flight-dynamics engine. Bodies, atmospheres, and gravity are supplied by you — nothing in the kernel is hard-wired to Earth.

Package version: **1.0.2**.

This wiki is the class / API reference and the end-to-end usage map. The [repository README](https://github.com/Staatsgeheim/uniflight) is the product overview.

It is a research / engineering simulator. It does **not** claim flight heritage, operational-mission validation, certification, or independent IV&V.

## End-to-end paths

| You want to… | Start here |
| --- | --- |
| Install and run the three CLIs | [[CLI]] |
| Propagate a trajectory in Python | [[End-to-End]] |
| Understand packed state, frames, SI units | [[State-and-Frames]], [[Conventions]] |
| Compile and run a YAML/TOML mission | [[Missions]], [[CLI]] |
| Look up a class or function | [[API-Index]] |

## API by layer

1. [[State-and-Frames]] — `StateSchema`, quaternions, unit metadata
2. [[Environment]] — body, gas, atmosphere, gravity, terrain
3. [[Aerodynamics-and-Heating]] — continuum / hypersonic / free-molecular, TPS
4. [[Propulsion-and-Mass]] — rockets, gimbals, variable mass
5. [[Dynamics-Simulation-Events]] — RHS assembler, integrators, hybrid events
6. [[EDL-and-Hybrid]] — parachutes, gear contact, mode engine
7. [[GNC]] — sampled-data loop, sensors, EKF, aborts, Monte Carlo
8. [[Engineering-Subsystems]] — flex, slosh, engine transient, faults
9. [[Multi-Vehicle]] — universe engine, DOF switch, separation
10. [[Engineering-Data]] — tables, provenance, tabulated models
11. [[Missions]] — MDL 1.0 compiler and documents
12. [[Plugins]] — entry points and capability pins
13. [[Optimization]] — targeting, SLSQP, multiple shooting
14. [[Analysis-and-HPC]] — sweeps, Sobol, SQLite store
15. [[Verification]] — built-in suite and CSV compare
16. [[Reference-Cases]] — bundled landing fixtures

## Also

- [[Conventions]] — SI, frames, ownership rules, non-claims
- [[Limitations]] — model-order boundaries you must disclose
