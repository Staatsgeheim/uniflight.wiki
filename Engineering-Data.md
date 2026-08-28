# Engineering data

Provenance-aware tables, interpolation / extrapolation policy, and tabulated physics model adapters.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.engineering_data`

### `ExtrapolationPolicy`

`uniflight.engineering_data.ExtrapolationPolicy`

str(object='') -> str str(bytes_or_buffer[, encoding[, errors]]) -> str

Members: `ERROR`, `CLAMP`, `EXTRAPOLATE`

### `InterpolationMethod`

`uniflight.engineering_data.InterpolationMethod`

str(object='') -> str str(bytes_or_buffer[, encoding[, errors]]) -> str

Members: `LINEAR`, `NEAREST`

### `ValidityPolicy`

`uniflight.engineering_data.ValidityPolicy`

str(object='') -> str str(bytes_or_buffer[, encoding[, errors]]) -> str

Members: `ERROR`, `FLAG`

### `AxisMetadata`

`uniflight.engineering_data.AxisMetadata`

Description of one regular-grid axis.

```python
AxisMetadata(self, name: 'str', values: 'np.ndarray', unit: 'str' = '1', description: 'str' = '', extrapolation: 'ExtrapolationPolicy' = <ExtrapolationPolicy.CLAMP: 'clamp'>, period: 'float | None' = None) -> None
```

Fields:

- `name: str`
- `values: np.ndarray`
- `unit: str` = `'1'`
- `description: str` = `''`
- `extrapolation: ExtrapolationPolicy` = `<ExtrapolationPolicy.CLAMP: 'clamp'>`
- `period: float | None` = `None`

Methods:

- `lower` *(property)*
- `upper` *(property)*
- `wrap(self, value: 'float') -> 'float'`

### `DataProvenance`

`uniflight.engineering_data.DataProvenance`

Provenance attached to a dataset or engineering table.

```python
DataProvenance(self, dataset_id: 'str', version: 'str', source: 'str' = '', authors: 'tuple[str, ...]' = (), citation: 'str' = '', license: 'str' = '', created_utc: 'str' = '', source_sha256: 'str' = '', notes: 'str' = '') -> None
```

Fields:

- `dataset_id: str`
- `version: str`
- `source: str` = `''`
- `authors: tuple[str, ...]` = `()`
- `citation: str` = `''`
- `license: str` = `''`
- `created_utc: str` = `''`
- `source_sha256: str` = `''`
- `notes: str` = `''`

Methods:

- `sha256_file(path: 'str | Path') -> 'str'`

### `EngineeringDataCatalog`

`uniflight.engineering_data.EngineeringDataCatalog`

In-memory provenance-aware dataset registry.

```python
EngineeringDataCatalog(self, _tables: 'dict[tuple[str, str], EngineeringTable]' = <factory>) -> None
```

Fields:

- `_tables: dict[tuple[str, str], EngineeringTable]` *(factory)*

Methods:

- `inventory(self) -> 'tuple[tuple[str, str, str], ...]'`
- `load_npz(self, path: 'str | Path', *, replace_existing: 'bool' = False, verify_checksum: 'bool' = True) -> 'EngineeringTable'`
- `register(self, table: 'EngineeringTable', *, replace_existing: 'bool' = False) -> 'None'`
- `resolve(self, dataset_id: 'str', version: 'str | None' = None) -> 'EngineeringTable'`
- `versions(self, dataset_id: 'str') -> 'tuple[str, ...]'`

### `EngineeringTable`

`uniflight.engineering_data.EngineeringTable`

Arbitrary N-D rectilinear engineering lookup table.

```python
EngineeringTable(self, axes: 'tuple[AxisMetadata, ...]', outputs: 'Mapping[str, np.ndarray]', output_metadata: 'Mapping[str, OutputMetadata]' = <factory>, interpolation: 'InterpolationMethod' = <InterpolationMethod.LINEAR: 'linear'>, validity: 'ValidityEnvelope | None' = None, provenance: 'DataProvenance | None' = None, description: 'str' = '') -> None
```

Fields:

- `axes: tuple[AxisMetadata, ...]`
- `outputs: Mapping[str, np.ndarray]`
- `output_metadata: Mapping[str, OutputMetadata]` *(factory)*
- `interpolation: InterpolationMethod` = `<InterpolationMethod.LINEAR: 'linear'>`
- `validity: ValidityEnvelope | None` = `None`
- `provenance: DataProvenance | None` = `None`
- `description: str` = `''`
- `_interpolators: dict[str, RegularGridInterpolator]`

Methods:

- `axis_names` *(property)*
- `content_sha256(self) -> 'str'`
- `derivative(self, output: 'str', coordinates: 'Mapping[str, float] | Sequence[float]', axis: 'str', step: 'float | None' = None) -> 'float'` — Finite-difference partial derivative of a table output.
- `from_npz(path: 'str | Path', *, verify_checksum: 'bool' = True) -> "'EngineeringTable'"`
- `output_names` *(property)*
- `query(self, coordinates: 'Mapping[str, float] | Sequence[float]') -> 'TableQueryResult'`
- `query_many(self, points: 'Iterable[Mapping[str, float] | Sequence[float]]') -> 'tuple[TableQueryResult, ...]'`
- `shape` *(property)*
- `to_npz(self, path: 'str | Path') -> 'Path'`

### `OutputMetadata`

`uniflight.engineering_data.OutputMetadata`

OutputMetadata(name: 'str', unit: 'str' = '1', description: 'str' = '', uncertainty: 'UncertaintyMetadata | None' = None)

```python
OutputMetadata(self, name: 'str', unit: 'str' = '1', description: 'str' = '', uncertainty: 'UncertaintyMetadata | None' = None) -> None
```

Fields:

- `name: str`
- `unit: str` = `'1'`
- `description: str` = `''`
- `uncertainty: UncertaintyMetadata | None` = `None`

### `TableQueryResult`

`uniflight.engineering_data.TableQueryResult`

TableQueryResult(requested_coordinates: 'Mapping[str, float]', effective_coordinates: 'Mapping[str, float]', values: 'Mapping[str, float]', standard_uncertainty: 'Mapping[str, float]', in_table_domain: 'bool', validity_ok: 'bool', adjusted_axes: 'tuple[str, ...]', extrapolated_axes: 'tuple[str, ...]', validity_violations: 'tuple[str, ...]', dataset_id: 'str | None' = None, dataset_version: 'str | None' = None)

```python
TableQueryResult(self, requested_coordinates: 'Mapping[str, float]', effective_coordinates: 'Mapping[str, float]', values: 'Mapping[str, float]', standard_uncertainty: 'Mapping[str, float]', in_table_domain: 'bool', validity_ok: 'bool', adjusted_axes: 'tuple[str, ...]', extrapolated_axes: 'tuple[str, ...]', validity_violations: 'tuple[str, ...]', dataset_id: 'str | None' = None, dataset_version: 'str | None' = None) -> None
```

Fields:

- `requested_coordinates: Mapping[str, float]`
- `effective_coordinates: Mapping[str, float]`
- `values: Mapping[str, float]`
- `standard_uncertainty: Mapping[str, float]`
- `in_table_domain: bool`
- `validity_ok: bool`
- `adjusted_axes: tuple[str, ...]`
- `extrapolated_axes: tuple[str, ...]`
- `validity_violations: tuple[str, ...]`
- `dataset_id: str | None` = `None`
- `dataset_version: str | None` = `None`

Methods:

- `value(self, name: 'str') -> 'float'`

### `UncertaintyMetadata`

`uniflight.engineering_data.UncertaintyMetadata`

Lightweight uncertainty annotation for one table output.

```python
UncertaintyMetadata(self, distribution: 'str' = 'unspecified', absolute_sigma: 'float' = 0.0, relative_sigma: 'float' = 0.0, confidence: 'float | None' = None, correlation_group: 'str | None' = None, notes: 'str' = '') -> None
```

Fields:

- `distribution: str` = `'unspecified'`
- `absolute_sigma: float` = `0.0`
- `relative_sigma: float` = `0.0`
- `confidence: float | None` = `None`
- `correlation_group: str | None` = `None`
- `notes: str` = `''`

Methods:

- `standard_uncertainty(self, value: 'float') -> 'float'`

### `ValidityBound`

`uniflight.engineering_data.ValidityBound`

ValidityBound(axis: 'str', lower: 'float | None' = None, upper: 'float | None' = None)

```python
ValidityBound(self, axis: 'str', lower: 'float | None' = None, upper: 'float | None' = None) -> None
```

Fields:

- `axis: str`
- `lower: float | None` = `None`
- `upper: float | None` = `None`

### `ValidityEnvelope`

`uniflight.engineering_data.ValidityEnvelope`

ValidityEnvelope(bounds: 'tuple[ValidityBound, ...]', policy: 'ValidityPolicy' = <ValidityPolicy.FLAG: 'flag'>, description: 'str' = '')

```python
ValidityEnvelope(self, bounds: 'tuple[ValidityBound, ...]', policy: 'ValidityPolicy' = <ValidityPolicy.FLAG: 'flag'>, description: 'str' = '') -> None
```

Fields:

- `bounds: tuple[ValidityBound, ...]`
- `policy: ValidityPolicy` = `<ValidityPolicy.FLAG: 'flag'>`
- `description: str` = `''`

Methods:

- `violations(self, coordinates: 'Mapping[str, float]') -> 'tuple[str, ...]'`

### `load_long_form_csv`

`uniflight.engineering_data.load_long_form_csv`

Load a complete Cartesian N-D grid from a human-readable long-form CSV.

```python
load_long_form_csv(path: 'str | Path', *, axis_names: 'Sequence[str]', output_names: 'Sequence[str]', axis_units: 'Mapping[str, str] | None' = None, output_metadata: 'Mapping[str, OutputMetadata] | None' = None, extrapolation: 'Mapping[str, ExtrapolationPolicy | str] | ExtrapolationPolicy | str' = <ExtrapolationPolicy.CLAMP: 'clamp'>, interpolation: 'InterpolationMethod | str' = <InterpolationMethod.LINEAR: 'linear'>, validity: 'ValidityEnvelope | None' = None, provenance: 'DataProvenance | None' = None, delimiter: 'str' = ',', description: 'str' = '') -> 'EngineeringTable'
```

### `save_long_form_csv`

`uniflight.engineering_data.save_long_form_csv`

Write a table to long-form CSV. Metadata remains in the native NPZ manifest.

```python
save_long_form_csv(table: 'EngineeringTable', path: 'str | Path', *, delimiter: 'str' = ',') -> 'Path'
```

## `uniflight.data_models`

### `EngineeringTableAeroCoefficients`

`uniflight.data_models.EngineeringTableAeroCoefficients`

N-D engineering table exposed as a 6-DOF aerodynamic coefficient model.

```python
EngineeringTableAeroCoefficients(self, table: 'EngineeringTable', field_map: 'Mapping[str, str]' = <factory>, axis_resolvers: 'Mapping[str, Callable[[BodyFlowState], float]]' = <factory>) -> None
```

Fields:

- `table: EngineeringTable`
- `field_map: Mapping[str, str]` *(factory)*
- `axis_resolvers: Mapping[str, Callable[[BodyFlowState], float]]` *(factory)*

Methods:

- `__call__(self, flow: 'BodyFlowState') -> 'AeroCoefficients'` — Call self as a function.
- `query(self, flow: 'BodyFlowState') -> 'tuple[AeroCoefficients, TableQueryResult]'`

### `MaterialEvaluation`

`uniflight.data_models.MaterialEvaluation`

MaterialEvaluation(properties: 'Mapping[str, float]', query: 'TableQueryResult')

```python
MaterialEvaluation(self, properties: 'Mapping[str, float]', query: 'TableQueryResult') -> None
```

Fields:

- `properties: Mapping[str, float]`
- `query: TableQueryResult`

Methods:

- `get(self, name: 'str') -> 'float'`

### `RocketPerformanceEvaluation`

`uniflight.data_models.RocketPerformanceEvaluation`

RocketPerformanceEvaluation(thrust: 'float', mass_flow: 'float', query: 'TableQueryResult')

```python
RocketPerformanceEvaluation(self, thrust: 'float', mass_flow: 'float', query: 'TableQueryResult') -> None
```

Fields:

- `thrust: float`
- `mass_flow: float`
- `query: TableQueryResult`

### `TabulatedAerothermalModel`

`uniflight.data_models.TabulatedAerothermalModel`

TabulatedAerothermalModel(environment: 'PlanetaryEnvironment', reference_length: 'float', table: 'EngineeringTable', convective_output: 'str' = 'convective_heat_flux', radiative_output: 'str' = 'radiative_heat_flux', axis_resolvers: 'Mapping[str, Callable[[EnvironmentSample, FlowState], float]]' = <factory>)

```python
TabulatedAerothermalModel(self, environment: 'PlanetaryEnvironment', reference_length: 'float', table: 'EngineeringTable', convective_output: 'str' = 'convective_heat_flux', radiative_output: 'str' = 'radiative_heat_flux', axis_resolvers: 'Mapping[str, Callable[[EnvironmentSample, FlowState], float]]' = <factory>) -> None
```

Fields:

- `environment: PlanetaryEnvironment`
- `reference_length: float`
- `table: EngineeringTable`
- `convective_output: str` = `'convective_heat_flux'`
- `radiative_output: str` = `'radiative_heat_flux'`
- `axis_resolvers: Mapping[str, Callable[[EnvironmentSample, FlowState], float]]` *(factory)*

Methods:

- `evaluate(self, state: 'StateView') -> 'AerothermalEvaluation'`
- `evaluate_with_query(self, state: 'StateView') -> 'tuple[AerothermalEvaluation, TableQueryResult]'`

### `TabulatedAtmosphere`

`uniflight.data_models.TabulatedAtmosphere`

Atmosphere model backed by an N-D engineering table.

```python
TabulatedAtmosphere(self, table: 'EngineeringTable', mixture: 'GasMixture | None' = None, altitude_axis: 'str' = 'altitude', time_axis: 'str | None' = None) -> None
```

Fields:

- `table: EngineeringTable`
- `mixture: GasMixture | None` = `None`
- `altitude_axis: str` = `'altitude'`
- `time_axis: str | None` = `None`

Methods:

- `query(self, altitude: 'float', time: 'float' = 0.0) -> 'AtmosphereSample'`

### `TabulatedCartesianGravity`

`uniflight.data_models.TabulatedCartesianGravity`

General Cartesian vector gravity field on an N-D table.

```python
TabulatedCartesianGravity(self, table: 'EngineeringTable', x_axis: 'str' = 'x', y_axis: 'str' = 'y', z_axis: 'str' = 'z', time_axis: 'str | None' = None, gx_output: 'str' = 'gx', gy_output: 'str' = 'gy', gz_output: 'str' = 'gz') -> None
```

Fields:

- `table: EngineeringTable`
- `x_axis: str` = `'x'`
- `y_axis: str` = `'y'`
- `z_axis: str` = `'z'`
- `time_axis: str | None` = `None`
- `gx_output: str` = `'gx'`
- `gy_output: str` = `'gy'`
- `gz_output: str` = `'gz'`

Methods:

- `acceleration(self, position_i: 'np.ndarray', time: 'float' = 0.0) -> 'np.ndarray'`
- `jacobian(self, position_i: 'np.ndarray', time: 'float' = 0.0) -> 'np.ndarray'`

### `TabulatedGimballedRocketEngine`

`uniflight.data_models.TabulatedGimballedRocketEngine`

TabulatedGimballedRocketEngine(environment: 'PlanetaryEnvironment', mass_properties: 'MassPropertiesModel', performance: 'TabulatedRocketPerformance', mount_position_b: 'np.ndarray' = <factory>, base_direction_b: 'np.ndarray' = <factory>, throttle: 'float | Callable[[StateView], float]' = 1.0, pitch_gimbal: 'float | Callable[[StateView], float]' = 0.0, yaw_gimbal: 'float | Callable[[StateView], float]' = 0.0, dry_mass: 'float' = 0.0, extra_coordinates: 'Mapping[str, float | Callable[[StateView], float]]' = <factory>, source: 'str' = 'tabulated-gimballed-rocket')

```python
TabulatedGimballedRocketEngine(self, environment: 'PlanetaryEnvironment', mass_properties: 'MassPropertiesModel', performance: 'TabulatedRocketPerformance', mount_position_b: 'np.ndarray' = <factory>, base_direction_b: 'np.ndarray' = <factory>, throttle: 'float | Callable[[StateView], float]' = 1.0, pitch_gimbal: 'float | Callable[[StateView], float]' = 0.0, yaw_gimbal: 'float | Callable[[StateView], float]' = 0.0, dry_mass: 'float' = 0.0, extra_coordinates: 'Mapping[str, float | Callable[[StateView], float]]' = <factory>, source: 'str' = 'tabulated-gimballed-rocket') -> None
```

Fields:

- `environment: PlanetaryEnvironment`
- `mass_properties: MassPropertiesModel`
- `performance: TabulatedRocketPerformance`
- `mount_position_b: np.ndarray` *(factory)*
- `base_direction_b: np.ndarray` *(factory)*
- `throttle: float | Callable[[StateView], float]` = `1.0`
- `pitch_gimbal: float | Callable[[StateView], float]` = `0.0`
- `yaw_gimbal: float | Callable[[StateView], float]` = `0.0`
- `dry_mass: float` = `0.0`
- `extra_coordinates: Mapping[str, float | Callable[[StateView], float]]` *(factory)*
- `source: str` = `'tabulated-gimballed-rocket'`

Methods:

- `derivatives(self, state: 'StateView') -> 'dict[str, float]'`
- `evaluate(self, state: 'StateView') -> 'TabulatedRocket6DOFEvaluation'`
- `mass_rate(self, state: 'StateView') -> 'float'`
- `wrench(self, state: 'StateView') -> 'Wrench'`

### `TabulatedMaterialLumpedTPS`

`uniflight.data_models.TabulatedMaterialLumpedTPS`

Lumped TPS whose thermophysical properties come from a material table.

```python
TabulatedMaterialLumpedTPS(self, heating_model: 'object', material: 'TabulatedMaterialProperties', heated_area: 'float', thermal_mass: 'float', temperature_key: 'str' = 'tps_temperature', heat_load_key: 'str' = 'heat_load', tps_mass_key: 'str' = 'tps_mass', extra_conditions: 'Mapping[str, float | Callable[[StateView], float]]' = <factory>) -> None
```

Fields:

- `heating_model: object`
- `material: TabulatedMaterialProperties`
- `heated_area: float`
- `thermal_mass: float`
- `temperature_key: str` = `'tps_temperature'`
- `heat_load_key: str` = `'heat_load'`
- `tps_mass_key: str` = `'tps_mass'`
- `extra_conditions: Mapping[str, float | Callable[[StateView], float]]` *(factory)*

Methods:

- `derivatives(self, state: 'StateView') -> 'dict[str, float]'`
- `evaluate(self, state: 'StateView') -> 'TPSEvaluation'`
- `mass_rate(self, state: 'StateView') -> 'float'`

### `TabulatedMaterialProperties`

`uniflight.data_models.TabulatedMaterialProperties`

TabulatedMaterialProperties(table: 'EngineeringTable')

```python
TabulatedMaterialProperties(self, table: 'EngineeringTable') -> None
```

Fields:

- `table: EngineeringTable`

Methods:

- `query(self, **conditions: 'float') -> 'MaterialEvaluation'`

### `TabulatedRadialGravity`

`uniflight.data_models.TabulatedRadialGravity`

Radially symmetric gravity magnitude from an engineering table.

```python
TabulatedRadialGravity(self, table: 'EngineeringTable', gravity_output: 'str' = 'gravity', radial_axis: 'str' = 'radius', reference_radius: 'float | None' = None, potential_output: 'str | None' = 'potential') -> None
```

Fields:

- `table: EngineeringTable`
- `gravity_output: str` = `'gravity'`
- `radial_axis: str` = `'radius'`
- `reference_radius: float | None` = `None`
- `potential_output: str | None` = `'potential'`

Methods:

- `acceleration(self, position_i: 'np.ndarray', time: 'float' = 0.0) -> 'np.ndarray'`
- `jacobian(self, position_i: 'np.ndarray', time: 'float' = 0.0) -> 'np.ndarray'`
- `potential(self, position_i: 'np.ndarray') -> 'float'`

### `TabulatedRocket6DOFEvaluation`

`uniflight.data_models.TabulatedRocket6DOFEvaluation`

TabulatedRocket6DOFEvaluation(ambient_pressure: 'float', throttle: 'float', mass_flow: 'float', thrust: 'float', pitch_gimbal: 'float', yaw_gimbal: 'float', direction_b: 'np.ndarray', force_b: 'np.ndarray', force_i: 'np.ndarray', moment_b_about_cg: 'np.ndarray', table_query: 'TableQueryResult')

```python
TabulatedRocket6DOFEvaluation(self, ambient_pressure: 'float', throttle: 'float', mass_flow: 'float', thrust: 'float', pitch_gimbal: 'float', yaw_gimbal: 'float', direction_b: 'np.ndarray', force_b: 'np.ndarray', force_i: 'np.ndarray', moment_b_about_cg: 'np.ndarray', table_query: 'TableQueryResult') -> None
```

Fields:

- `ambient_pressure: float`
- `throttle: float`
- `mass_flow: float`
- `thrust: float`
- `pitch_gimbal: float`
- `yaw_gimbal: float`
- `direction_b: np.ndarray`
- `force_b: np.ndarray`
- `force_i: np.ndarray`
- `moment_b_about_cg: np.ndarray`
- `table_query: TableQueryResult`

### `TabulatedRocketPerformance`

`uniflight.data_models.TabulatedRocketPerformance`

Tabulated propulsion performance as a function of ambient/control state.

```python
TabulatedRocketPerformance(self, table: 'EngineeringTable', thrust_output: 'str' = 'thrust', mass_flow_output: 'str' = 'mass_flow') -> None
```

Fields:

- `table: EngineeringTable`
- `thrust_output: str` = `'thrust'`
- `mass_flow_output: str` = `'mass_flow'`

Methods:

- `evaluate(self, ambient_pressure: 'float', throttle: 'float', **coordinates: 'float') -> 'RocketPerformanceEvaluation'`

### `TabulatedSphericalTerrain`

`uniflight.data_models.TabulatedSphericalTerrain`

TabulatedSphericalTerrain(body: 'object', table: 'EngineeringTable', elevation_output: 'str' = 'elevation', latitude_axis: 'str' = 'latitude', longitude_axis: 'str' = 'longitude', slope_aware_normal: 'bool' = True)

```python
TabulatedSphericalTerrain(self, body: 'object', table: 'EngineeringTable', elevation_output: 'str' = 'elevation', latitude_axis: 'str' = 'latitude', longitude_axis: 'str' = 'longitude', slope_aware_normal: 'bool' = True) -> None
```

Fields:

- `body: object`
- `table: EngineeringTable`
- `elevation_output: str` = `'elevation'`
- `latitude_axis: str` = `'latitude'`
- `longitude_axis: str` = `'longitude'`
- `slope_aware_normal: bool` = `True`

Methods:

- `query(self, position_i: 'np.ndarray', time: 'float' = 0.0) -> 'TerrainSample'`
