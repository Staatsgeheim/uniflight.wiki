# End-to-end

Version **1.0.2**. Four complete paths from install to a result. Details live on the layer pages.

## 0. Install

```bash
python -m pip install uniflight
python -c "import uniflight; print(uniflight.__version__)"
```

From a clone:

```bash
python -m pip install --no-build-isolation -e ".[dev]"
```

## 1. Point-mass trajectory (Python)

Nothing here assumes Earth. `mu` and `radius` are yours.

```python
import numpy as np
from uniflight import (
    core_3dof_schema,
    PointMassGravity,
    TranslationalKinematics,
    DynamicsAssembler,
    SimulationEngine,
)

mu, radius = 8.0e11, 1.2e6
schema = core_3dof_schema()
y0 = schema.pack({
    "position": np.array([radius, 0.0, 0.0]),
    "velocity": np.array([0.0, 900.0, 300.0]),
    "mass": 1000.0,
})
rhs = DynamicsAssembler(schema, [TranslationalKinematics(PointMassGravity(mu))]).rhs
result = SimulationEngine(rhs).run((0.0, 1200.0), y0)
final = schema.unpack(result.states[-1])
print(result.success, np.linalg.norm(final["position"]), np.linalg.norm(final["velocity"]))
```

Classes: [[State-and-Frames]], [[Environment]], [[Dynamics-Simulation-Events]].

Bundled script: `examples/suborbital_point_mass.py`.

## 2. Coupled 6-DOF atmospheric flight

Compose a schema, environment, aero, a gimballed rocket, and `RigidBody6DOFDynamics`, then integrate.

```python
from uniflight import (
    core_6dof_schema, SphericalBody, GasMixture, GasSpecies,
    IsothermalHydrostaticAtmosphere, PlanetaryEnvironment,
    ConstantMassProperties, ContinuumAerodynamics6DOF,
    LinearStabilityAerodynamics, ConstantReferenceGeometry,
    GimballedRocketEngine, RigidBody6DOFDynamics, DynamicsAssembler,
    SimulationEngine, SolverConfig, ScipyIVPIntegrator,
)
```

See `examples/sixdof_atmospheric_flight.py` for a complete fictional-body construction. Layer pages: [[Aerodynamics-and-Heating]], [[Propulsion-and-Mass]].

## 3. Declarative mission

```bash
uniflight-mission validate missions/nereid_l.yaml
uniflight-mission inspect  missions/nereid_l.yaml
uniflight-mission run      missions/nereid_l.yaml --output reports/mission.json
```

Equivalent Python:

```python
from uniflight import load_mission, MissionCompiler, save_report

doc = load_mission("missions/nereid_l.yaml")
compiled = MissionCompiler().compile(doc)
report = compiled.run()
save_report(report, "reports/mission.json")
print(doc.mission_id, doc.digest_sha256, report.success)
```

A mission is YAML or TOML with `format_version: "1.0"`. Typical roots: `mission`, `datasets`, `bodies`, `atmospheres`, `environments`, `solvers`, `vehicles`, `events`, `outputs`, `optimization`, `analysis`, `plugins`.

Do not mutate `MissionDocument.raw`. Use `mutable_copy()` for overrides.

See [[Missions]] and [[CLI]].

## 4. Verify numerics

```bash
uniflight-verify run --output reports/verify.json
```

```python
from uniflight.verification_cases import run_builtin_verification
report = run_builtin_verification()
print(report.to_dict()["summary"])
```

Twelve internal cases should pass. Two external NASA/NESC manifests are skipped until you provide reference CSVs:

```bash
uniflight-verify compare-csv reference.csv actual.csv --channels altitude speed
```

See [[Verification]].

## 5. Campaign analysis

Declare sweeps / Monte Carlo / Sobol / optimization in the mission, then:

```bash
uniflight-analysis sweep missions/nereid_n_analysis.yaml my-sweep --backend process
```

Python: `MissionCampaignRunner` + `ParameterSweep` / `MissionMonteCarlo` / `SobolSensitivity` / `OptimizationBatch` + `SQLiteResultStore`. See [[Analysis-and-HPC]].

## Composition rule

```text
StateSchema  →  pack y0
Models       →  DynamicsAssembler.rhs
Events       →  SimulationEngine.run  or  MultiVehicleUniverseEngine
Mission MDL  →  MissionCompiler.compile  →  compiled.run()
```

Pick one execution surface. Do not bypass the assembler by writing packed derivatives in user code unless you are extending a model class.

## See also

- [[Home]]
- [[API-Index]]
- [[End-to-End]]
