# Mission definition language

YAML/TOML missions, JSON Schema, SHA-256 identity, deep-frozen documents, and the compiler.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.mission`

### `CompiledMission`

`uniflight.mission.CompiledMission`

CompiledMission(document: 'MissionDocument', vehicles: 'tuple[VehicleSpec, ...]', engine: 'MultiVehicleUniverseEngine', t_span: 'tuple[float, float]', bodies: 'Mapping[str, SphericalBody]', environments: 'Mapping[str, PlanetaryEnvironment]', data_catalog: 'EngineeringDataCatalog', output_specs: 'tuple[Mapping[str, Any], ...]', registry: 'MissionRegistry | None' = None, models: 'Mapping[str, Any]' = <factory>, plugin_inventory: 'tuple[tuple[str, str, str], ...]' = (), optimization: 'MissionOptimizationDeclaration | None' = None, dispersions: 'tuple[MissionDispersionDeclaration, ...]' = ())

```python
CompiledMission(self, document: 'MissionDocument', vehicles: 'tuple[VehicleSpec, ...]', engine: 'MultiVehicleUniverseEngine', t_span: 'tuple[float, float]', bodies: 'Mapping[str, SphericalBody]', environments: 'Mapping[str, PlanetaryEnvironment]', data_catalog: 'EngineeringDataCatalog', output_specs: 'tuple[Mapping[str, Any], ...]', registry: 'MissionRegistry | None' = None, models: 'Mapping[str, Any]' = <factory>, plugin_inventory: 'tuple[tuple[str, str, str], ...]' = (), optimization: 'MissionOptimizationDeclaration | None' = None, dispersions: 'tuple[MissionDispersionDeclaration, ...]' = ()) -> None
```

Fields:

- `document: MissionDocument`
- `vehicles: tuple[VehicleSpec, ...]`
- `engine: MultiVehicleUniverseEngine`
- `t_span: tuple[float, float]`
- `bodies: Mapping[str, SphericalBody]`
- `environments: Mapping[str, PlanetaryEnvironment]`
- `data_catalog: EngineeringDataCatalog`
- `output_specs: tuple[Mapping[str, Any], ...]`
- `registry: MissionRegistry | None` = `None`
- `models: Mapping[str, Any]` *(factory)*
- `plugin_inventory: tuple[tuple[str, str, str], ...]` = `()`
- `optimization: MissionOptimizationDeclaration | None` = `None`
- `dispersions: tuple[MissionDispersionDeclaration, ...]` = `()`

Methods:

- `run(self) -> 'MissionRunReport'`

### `MissionCompilationError`

`uniflight.mission.MissionCompilationError`

Raised when a valid document cannot be compiled into runtime models.

```python
MissionCompilationError(self, /, *args, **kwargs)
```

### `MissionCompiler`

`uniflight.mission.MissionCompiler`

Compile MDL documents into the trusted UniFlight runtime.

```python
MissionCompiler(self, registry: 'MissionRegistry | None' = None, plugin_manager: 'PluginManager | None' = None) -> 'None'
```

Methods:

- `build_trajectory_problem(self, document: 'MissionDocument') -> 'TrajectoryProblem'`
- `compile(self, document: 'MissionDocument') -> 'CompiledMission'`
- `optimize(self, document: 'MissionDocument')`
- `sample_monte_carlo(self, document: 'MissionDocument', cases: 'int | None' = None, seed: 'int | None' = None) -> 'tuple[Mapping[str, Any], ...]'`

### `MissionDispersionDeclaration`

`uniflight.mission.MissionDispersionDeclaration`

MissionDispersionDeclaration(name: 'str', pointer: 'str', distribution: 'str', parameters: 'Mapping[str, float]')

```python
MissionDispersionDeclaration(self, name: 'str', pointer: 'str', distribution: 'str', parameters: 'Mapping[str, float]') -> None
```

Fields:

- `name: str`
- `pointer: str`
- `distribution: str`
- `parameters: Mapping[str, float]`

### `MissionDocument`

`uniflight.mission.MissionDocument`

MissionDocument(raw: 'Mapping[str, Any]', source_path: 'Path | None' = None, base_directory: 'Path' = WindowsPath('.'), digest_sha256: 'str' = '')

```python
MissionDocument(self, raw: 'Mapping[str, Any]', source_path: 'Path | None' = None, base_directory: 'Path' = WindowsPath('.'), digest_sha256: 'str' = '') -> None
```

Fields:

- `raw: Mapping[str, Any]`
- `source_path: Path | None` = `None`
- `base_directory: Path` = `WindowsPath('.')`
- `digest_sha256: str` = `''`

Methods:

- `mission_id` *(property)*
- `mutable_copy(self) -> 'dict[str, Any]'`
- `with_overrides(self, overrides: 'Mapping[str, Any]') -> "'MissionDocument'"`

### `MissionOptimizationDeclaration`

`uniflight.mission.MissionOptimizationDeclaration`

MissionOptimizationDeclaration(design_variables: 'tuple[DesignVariable, ...]', pointers: 'tuple[str, ...]', objective: 'MetricObjective', constraints: 'tuple[MetricConstraint, ...]', method: 'str' = 'SLSQP', max_iterations: 'int' = 100)

```python
MissionOptimizationDeclaration(self, design_variables: 'tuple[DesignVariable, ...]', pointers: 'tuple[str, ...]', objective: 'MetricObjective', constraints: 'tuple[MetricConstraint, ...]', method: 'str' = 'SLSQP', max_iterations: 'int' = 100) -> None
```

Fields:

- `design_variables: tuple[DesignVariable, ...]`
- `pointers: tuple[str, ...]`
- `objective: MetricObjective`
- `constraints: tuple[MetricConstraint, ...]`
- `method: str` = `'SLSQP'`
- `max_iterations: int` = `100`

### `MissionRegistry`

`uniflight.mission.MissionRegistry`

Version-aware capability registry used by MDL and third-party plugins.

```python
MissionRegistry(self) -> 'None'
```

Methods:

- `available(self, category: 'str') -> 'tuple[str, ...]'`
- `build(self, category: 'str', type_name: 'str', spec: 'Mapping[str, Any]', context: 'Mapping[str, Any]') -> 'Any'`
- `inventory(self) -> 'tuple[Mapping[str, str], ...]'`
- `register(self, category: 'str', type_name: 'str', factory: 'Callable[..., Any]', *, replace: 'bool' = False, owner: 'str' = 'core', owner_version: 'str' = '1.0.2', description: 'str' = '', validator: 'Callable[[Mapping[str, Any]], None] | None' = None) -> 'None'`
- `registration(self, category: 'str', type_name: 'str') -> 'CapabilityRegistration'`

### `MissionRunReport`

`uniflight.mission.MissionRunReport`

MissionRunReport(mission_id: 'str', success: 'bool', message: 'str', start_time: 'float', end_time: 'float', mission_sha256: 'str', dataset_inventory: 'tuple[tuple[str, str, str], ...]', plugin_inventory: 'tuple[tuple[str, str, str], ...]', outputs: 'Mapping[str, float]', final_vehicles: 'Mapping[str, Mapping[str, Any]]', events: 'tuple[Mapping[str, Any], ...]')

```python
MissionRunReport(self, mission_id: 'str', success: 'bool', message: 'str', start_time: 'float', end_time: 'float', mission_sha256: 'str', dataset_inventory: 'tuple[tuple[str, str, str], ...]', plugin_inventory: 'tuple[tuple[str, str, str], ...]', outputs: 'Mapping[str, float]', final_vehicles: 'Mapping[str, Mapping[str, Any]]', events: 'tuple[Mapping[str, Any], ...]') -> None
```

Fields:

- `mission_id: str`
- `success: bool`
- `message: str`
- `start_time: float`
- `end_time: float`
- `mission_sha256: str`
- `dataset_inventory: tuple[tuple[str, str, str], ...]`
- `plugin_inventory: tuple[tuple[str, str, str], ...]`
- `outputs: Mapping[str, float]`
- `final_vehicles: Mapping[str, Mapping[str, Any]]`
- `events: tuple[Mapping[str, Any], ...]`

Methods:

- `to_json_dict(self) -> 'dict[str, Any]'`

### `MissionValidationError`

`uniflight.mission.MissionValidationError`

Raised when a declarative mission is ambiguous or structurally invalid.

```python
MissionValidationError(self, /, *args, **kwargs)
```

### `load_mission`

`uniflight.mission.load_mission`

```python
load_mission(path: 'str | Path') -> 'MissionDocument'
```

### `mission_json_schema`

`uniflight.mission.mission_json_schema`

Return a compact JSON-Schema-like contract for external editors.

```python
mission_json_schema() -> 'Mapping[str, Any]'
```

### `mission_sha256`

`uniflight.mission.mission_sha256`

```python
mission_sha256(raw: 'Mapping[str, Any]') -> 'str'
```

### `pointer_get`

`uniflight.mission.pointer_get`

```python
pointer_get(root: 'Any', pointer: 'str') -> 'Any'
```

### `pointer_set`

`uniflight.mission.pointer_set`

```python
pointer_set(root: 'Any', pointer: 'str', value: 'Any') -> 'None'
```

### `save_report`

`uniflight.mission.save_report`

```python
save_report(report: 'MissionRunReport', path: 'str | Path') -> 'Path'
```

### `validate_mission_dict`

`uniflight.mission.validate_mission_dict`

```python
validate_mission_dict(raw: 'Mapping[str, Any]') -> 'None'
```
