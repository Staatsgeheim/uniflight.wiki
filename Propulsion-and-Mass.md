# Propulsion and mass

Variable-mass properties, mass-flow aggregation, ideal rockets, and gimballed 6-DOF engines.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.mass_properties`

### `AffineMassProperties`

`uniflight.mass_properties.AffineMassProperties`

Simple mass-dependent CG and inertia closure for reference simulations.

```python
AffineMassProperties(self, reference_mass: 'float', inertia_ref_b: 'np.ndarray', inertia_slope_b_per_kg: 'np.ndarray', cg_ref_b: 'np.ndarray', cg_slope_b_per_kg: 'np.ndarray', mass_rate_provider: 'object | None' = None) -> None
```

Fields:

- `reference_mass: float`
- `inertia_ref_b: np.ndarray`
- `inertia_slope_b_per_kg: np.ndarray`
- `cg_ref_b: np.ndarray`
- `cg_slope_b_per_kg: np.ndarray`
- `mass_rate_provider: object | None` = `None`

Methods:

- `evaluate(self, state: 'StateView') -> 'MassProperties'`

### `ConstantMassProperties`

`uniflight.mass_properties.ConstantMassProperties`

Constant CG/inertia model whose mass is read from the canonical state.

```python
ConstantMassProperties(self, inertia_b: 'np.ndarray', cg_b: 'np.ndarray | None' = None) -> None
```

Fields:

- `inertia_b: np.ndarray`
- `cg_b: np.ndarray | None` = `None`

Methods:

- `evaluate(self, state: 'StateView') -> 'MassProperties'`

### `MassProperties`

`uniflight.mass_properties.MassProperties`

MassProperties(mass: 'float', cg_b: 'np.ndarray', inertia_b: 'np.ndarray', inertia_rate_b: 'np.ndarray')

```python
MassProperties(self, mass: 'float', cg_b: 'np.ndarray', inertia_b: 'np.ndarray', inertia_rate_b: 'np.ndarray') -> None
```

Fields:

- `mass: float`
- `cg_b: np.ndarray`
- `inertia_b: np.ndarray`
- `inertia_rate_b: np.ndarray`

### `MassPropertiesModel`

`uniflight.mass_properties.MassPropertiesModel`

Base class for protocol classes.

```python
MassPropertiesModel(self, *args, **kwargs)
```

Methods:

- `evaluate(self, state: 'StateView') -> 'MassProperties'`

## `uniflight.massflow`

### `MassFlowAggregator`

`uniflight.massflow.MassFlowAggregator`

Single owner for the canonical ``mass`` derivative.

```python
MassFlowAggregator(self, sources: 'tuple[MassFlowSource, ...]') -> None
```

Fields:

- `sources: tuple[MassFlowSource, ...]`

Methods:

- `derivatives(self, state: 'StateView') -> 'dict[str, float]'`

### `MassFlowSource`

`uniflight.massflow.MassFlowSource`

Signed vehicle mass-rate source in kg/s.

```python
MassFlowSource(self, *args, **kwargs)
```

Methods:

- `mass_rate(self, state: 'StateView') -> 'float'`

## `uniflight.propulsion`

### `GimballedRocketEngine`

`uniflight.propulsion.GimballedRocketEngine`

Pressure-corrected body-mounted rocket with two-axis TVC.

```python
GimballedRocketEngine(self, environment: 'PlanetaryEnvironment', mass_properties: 'MassPropertiesModel', exhaust_velocity: 'float', mdot_exhaust: 'float', exit_area: 'float' = 0.0, exit_pressure: 'float' = 0.0, mount_position_b: 'np.ndarray | None' = None, base_direction_b: 'np.ndarray | None' = None, throttle: 'float | ThrottleProvider' = 1.0, pitch_gimbal: 'float | AngleProvider' = 0.0, yaw_gimbal: 'float | AngleProvider' = 0.0, dry_mass: 'float' = 0.0, source: 'str' = 'gimballed-rocket') -> None
```

Fields:

- `environment: PlanetaryEnvironment`
- `mass_properties: MassPropertiesModel`
- `exhaust_velocity: float`
- `mdot_exhaust: float`
- `exit_area: float` = `0.0`
- `exit_pressure: float` = `0.0`
- `mount_position_b: np.ndarray | None` = `None`
- `base_direction_b: np.ndarray | None` = `None`
- `throttle: float | ThrottleProvider` = `1.0`
- `pitch_gimbal: float | AngleProvider` = `0.0`
- `yaw_gimbal: float | AngleProvider` = `0.0`
- `dry_mass: float` = `0.0`
- `source: str` = `'gimballed-rocket'`

Methods:

- `derivatives(self, state: 'StateView') -> 'dict[str, float]'`
- `evaluate(self, state: 'StateView') -> 'Rocket6DOFEvaluation'`
- `mass_rate(self, state: 'StateView') -> 'float'`
- `wrench(self, state: 'StateView') -> 'Wrench'`

### `Rocket6DOFEvaluation`

`uniflight.propulsion.Rocket6DOFEvaluation`

Rocket6DOFEvaluation(ambient_pressure: 'float', throttle: 'float', mass_flow: 'float', thrust: 'float', pitch_gimbal: 'float', yaw_gimbal: 'float', direction_b: 'np.ndarray', force_b: 'np.ndarray', force_i: 'np.ndarray', moment_b_about_cg: 'np.ndarray')

```python
Rocket6DOFEvaluation(self, ambient_pressure: 'float', throttle: 'float', mass_flow: 'float', thrust: 'float', pitch_gimbal: 'float', yaw_gimbal: 'float', direction_b: 'np.ndarray', force_b: 'np.ndarray', force_i: 'np.ndarray', moment_b_about_cg: 'np.ndarray') -> None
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

### `RocketEngine`

`uniflight.propulsion.RocketEngine`

Pressure-corrected rocket engine for point-mass flight.

```python
RocketEngine(self, environment: 'PlanetaryEnvironment', exhaust_velocity: 'float', mdot_exhaust: 'float', exit_area: 'float' = 0.0, exit_pressure: 'float' = 0.0, direction_i: 'np.ndarray | DirectionProvider | None' = None, throttle: 'float | ThrottleProvider' = 1.0, dry_mass: 'float' = 0.0) -> None
```

Fields:

- `environment: PlanetaryEnvironment`
- `exhaust_velocity: float`
- `mdot_exhaust: float`
- `exit_area: float` = `0.0`
- `exit_pressure: float` = `0.0`
- `direction_i: np.ndarray | DirectionProvider | None` = `None`
- `throttle: float | ThrottleProvider` = `1.0`
- `dry_mass: float` = `0.0`

Methods:

- `acceleration(self, state: 'StateView') -> 'np.ndarray'`
- `derivatives(self, state: 'StateView') -> 'dict[str, float]'`
- `evaluate(self, state: 'StateView') -> 'RocketEvaluation'`
- `mass_rate(self, state: 'StateView') -> 'float'`

### `RocketEvaluation`

`uniflight.propulsion.RocketEvaluation`

RocketEvaluation(ambient_pressure: 'float', throttle: 'float', mass_flow: 'float', thrust: 'float', direction_i: 'np.ndarray', force_i: 'np.ndarray')

```python
RocketEvaluation(self, ambient_pressure: 'float', throttle: 'float', mass_flow: 'float', thrust: 'float', direction_i: 'np.ndarray', force_i: 'np.ndarray') -> None
```

Fields:

- `ambient_pressure: float`
- `throttle: float`
- `mass_flow: float`
- `thrust: float`
- `direction_i: np.ndarray`
- `force_i: np.ndarray`
