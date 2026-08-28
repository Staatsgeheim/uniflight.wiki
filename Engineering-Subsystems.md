# Engineering subsystems

Engine transients, modal flexibility, slosh, dynamic gear, and scheduled faults composed onto a vehicle schema.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.engine_dynamics`

### `EngineTransient`

`uniflight.engine_dynamics.EngineTransient`

Second-order engine thrust-state dynamics with hard physical limits.

```python
EngineTransient(self, command: 'float | ScalarProvider', natural_frequency_hz: 'float' = 3.0, damping_ratio: 'float' = 1.0, max_rate: 'float' = inf, max_acceleration: 'float' = inf, power_key: 'str' = 'engine_power', rate_key: 'str' = 'engine_power_rate') -> None
```

Fields:

- `command: float | ScalarProvider`
- `natural_frequency_hz: float` = `3.0`
- `damping_ratio: float` = `1.0`
- `max_rate: float` = `inf`
- `max_acceleration: float` = `inf`
- `power_key: str` = `'engine_power'`
- `rate_key: str` = `'engine_power_rate'`

Methods:

- `__call__(self, state: 'StateView') -> 'float'` — Return the physically bounded engine power for propulsion closures.
- `command_value(self, state: 'StateView') -> 'float'`
- `derivatives(self, state: 'StateView') -> 'dict[str, float]'`

## `uniflight.flexibility`

### `FlexibleAttitudeRateSensor`

`uniflight.flexibility.FlexibleAttitudeRateSensor`

Wrap a rigid attitude/rate sensor with local flexible rotation and rate.

```python
FlexibleAttitudeRateSensor(self, base_sensor: 'AttitudeRateSensor', point_kinematics: 'FlexiblePointKinematics') -> None
```

Fields:

- `base_sensor: AttitudeRateSensor`
- `point_kinematics: FlexiblePointKinematics`

Methods:

- `measure(self, state: 'StateView', rng: 'np.random.Generator') -> 'AttitudeRateMeasurement'`

### `FlexiblePointKinematics`

`uniflight.flexibility.FlexiblePointKinematics`

Linear modal map from generalized coordinates to local deflection/rotation.

```python
FlexiblePointKinematics(self, translation_shape: 'np.ndarray', rotation_shape: 'np.ndarray', displacement_key: 'str' = 'flex_displacement', velocity_key: 'str' = 'flex_velocity') -> None
```

Fields:

- `translation_shape: np.ndarray`
- `rotation_shape: np.ndarray`
- `displacement_key: str` = `'flex_displacement'`
- `velocity_key: str` = `'flex_velocity'`

Methods:

- `evaluate(self, state: 'StateView') -> 'tuple[np.ndarray, np.ndarray, np.ndarray, np.ndarray]'`
- `mode_count` *(property)*

### `ModalFlexibleBody`

`uniflight.flexibility.ModalFlexibleBody`

Linear modal structural dynamics.

```python
ModalFlexibleBody(self, natural_frequency_hz: 'np.ndarray | float', damping_ratio: 'np.ndarray | float', modal_mass: 'np.ndarray | float' = 1.0, generalized_force: 'np.ndarray | GeneralizedForceProvider | None' = None, displacement_key: 'str' = 'flex_displacement', velocity_key: 'str' = 'flex_velocity') -> None
```

Fields:

- `natural_frequency_hz: np.ndarray | float`
- `damping_ratio: np.ndarray | float`
- `modal_mass: np.ndarray | float` = `1.0`
- `generalized_force: np.ndarray | GeneralizedForceProvider | None` = `None`
- `displacement_key: str` = `'flex_displacement'`
- `velocity_key: str` = `'flex_velocity'`

Methods:

- `derivatives(self, state: 'StateView') -> 'dict[str, np.ndarray]'`
- `force(self, state: 'StateView') -> 'np.ndarray'`
- `modal_energy(self, state: 'StateView') -> 'float'`
- `mode_count` *(property)*
- `omega_n` *(property)*

### `TorqueToModalForce`

`uniflight.flexibility.TorqueToModalForce`

Map a body torque into modal generalized force by participation matrix.

```python
TorqueToModalForce(self, torque_provider: 'TorqueProvider | object', participation: 'np.ndarray') -> None
```

Fields:

- `torque_provider: TorqueProvider | object`
- `participation: np.ndarray`

Methods:

- `__call__(self, state: 'StateView') -> 'np.ndarray'` — Call self as a function.

## `uniflight.slosh`

### `LinearSloshSubsystem`

`uniflight.slosh.LinearSloshSubsystem`

Linear transverse slosh modes with reaction wrench on the rigid vehicle.

```python
LinearSloshSubsystem(self, slosh_mass: 'np.ndarray | float', natural_frequency_hz: 'np.ndarray | float', damping_ratio: 'np.ndarray | float', axes_b: 'np.ndarray', tank_position_b: 'np.ndarray', mass_properties: 'MassPropertiesModel', base_acceleration_b: 'np.ndarray | AccelerationProvider | None' = None, displacement_key: 'str' = 'slosh_displacement', velocity_key: 'str' = 'slosh_velocity', source: 'str' = 'linear-slosh') -> None
```

Fields:

- `slosh_mass: np.ndarray | float`
- `natural_frequency_hz: np.ndarray | float`
- `damping_ratio: np.ndarray | float`
- `axes_b: np.ndarray`
- `tank_position_b: np.ndarray`
- `mass_properties: MassPropertiesModel`
- `base_acceleration_b: np.ndarray | AccelerationProvider | None` = `None`
- `displacement_key: str` = `'slosh_displacement'`
- `velocity_key: str` = `'slosh_velocity'`
- `source: str` = `'linear-slosh'`

Methods:

- `derivatives(self, state: 'StateView') -> 'dict[str, np.ndarray]'`
- `modal_energy(self, state: 'StateView') -> 'float'`
- `mode_count` *(property)*
- `omega_n` *(property)*
- `reaction_force_b(self, state: 'StateView') -> 'np.ndarray'`
- `wrench(self, state: 'StateView') -> 'Wrench'`

## `uniflight.gear_dynamics`

### `DynamicGearLeg`

`uniflight.gear_dynamics.DynamicGearLeg`

DynamicGearLeg(foot_b: 'np.ndarray', compression_axis_b: 'np.ndarray', stiffness: 'float', damping: 'float', effective_mass: 'float', max_compression: 'float', friction_coefficient: 'float' = 0.0)

```python
DynamicGearLeg(self, foot_b: 'np.ndarray', compression_axis_b: 'np.ndarray', stiffness: 'float', damping: 'float', effective_mass: 'float', max_compression: 'float', friction_coefficient: 'float' = 0.0) -> None
```

Fields:

- `foot_b: np.ndarray`
- `compression_axis_b: np.ndarray`
- `stiffness: float`
- `damping: float`
- `effective_mass: float`
- `max_compression: float`
- `friction_coefficient: float` = `0.0`

### `DynamicLandingGear`

`uniflight.gear_dynamics.DynamicLandingGear`

Stateful landing-gear struts with terrain-driven compression dynamics.

```python
DynamicLandingGear(self, terrain: 'TerrainModel', mass_properties: 'MassPropertiesModel', legs: 'tuple[DynamicGearLeg, ...]', compression_key: 'str' = 'gear_compression', rate_key: 'str' = 'gear_compression_rate', deployment_key: 'str' = 'gear_deployment', active_threshold: 'float' = 0.95, friction_velocity_scale: 'float' = 0.1, source: 'str' = 'dynamic-landing-gear') -> None
```

Fields:

- `terrain: TerrainModel`
- `mass_properties: MassPropertiesModel`
- `legs: tuple[DynamicGearLeg, ...]`
- `compression_key: str` = `'gear_compression'`
- `rate_key: str` = `'gear_compression_rate'`
- `deployment_key: str` = `'gear_deployment'`
- `active_threshold: float` = `0.95`
- `friction_velocity_scale: float` = `0.1`
- `source: str` = `'dynamic-landing-gear'`

Methods:

- `derivatives(self, state: 'StateView') -> 'dict[str, np.ndarray]'`
- `leg_count` *(property)*
- `wrench(self, state: 'StateView') -> 'Wrench'`

## `uniflight.faults`

### `FaultMode`

`uniflight.faults.FaultMode`

str(object='') -> str str(bytes_or_buffer[, encoding[, errors]]) -> str

Members: `GAIN`, `BIAS`, `STUCK`, `DROPOUT`

### `FaultWindow`

`uniflight.faults.FaultWindow`

FaultWindow(start_time: 'float', end_time: 'float | None', mode: 'FaultMode | str', value: 'float' = 0.0, priority: 'int' = 0)

```python
FaultWindow(self, start_time: 'float', end_time: 'float | None', mode: 'FaultMode | str', value: 'float' = 0.0, priority: 'int' = 0) -> None
```

Fields:

- `start_time: float`
- `end_time: float | None`
- `mode: FaultMode | str`
- `value: float` = `0.0`
- `priority: int` = `0`

Methods:

- `active(self, t: 'float') -> 'bool'`

### `FaultedScalarProvider`

`uniflight.faults.FaultedScalarProvider`

FaultedScalarProvider(nominal: 'float | Callable[[StateView], float]', schedule: 'ScalarFaultSchedule', lower: 'float | None' = None, upper: 'float | None' = None)

```python
FaultedScalarProvider(self, nominal: 'float | Callable[[StateView], float]', schedule: 'ScalarFaultSchedule', lower: 'float | None' = None, upper: 'float | None' = None) -> None
```

Fields:

- `nominal: float | Callable[[StateView], float]`
- `schedule: ScalarFaultSchedule`
- `lower: float | None` = `None`
- `upper: float | None` = `None`

Methods:

- `__call__(self, state: 'StateView') -> 'float'` — Call self as a function.

### `FaultedWrenchModel`

`uniflight.faults.FaultedWrenchModel`

Scale or disable a wrench contribution according to a scalar schedule.

```python
FaultedWrenchModel(self, model: 'object', schedule: 'ScalarFaultSchedule', nominal_scale: 'float' = 1.0, source: 'str' = 'faulted-wrench') -> None
```

Fields:

- `model: object`
- `schedule: ScalarFaultSchedule`
- `nominal_scale: float` = `1.0`
- `source: str` = `'faulted-wrench'`

Methods:

- `wrench(self, state: 'StateView') -> 'Wrench'`

### `ScalarFaultSchedule`

`uniflight.faults.ScalarFaultSchedule`

Deterministic time-window fault transformation for scalar commands.

```python
ScalarFaultSchedule(self, windows: 'tuple[FaultWindow, ...]') -> None
```

Fields:

- `windows: tuple[FaultWindow, ...]`

Methods:

- `apply(self, value: 'float', time: 'float') -> 'float'`

## `uniflight.subsystems`

### `SubsystemBundle`

`uniflight.subsystems.SubsystemBundle`

Declarative grouping of subsystem contributions for vehicle assembly.

```python
SubsystemBundle(self, derivative_models: 'tuple[object, ...]' = (), wrench_models: 'tuple[object, ...]' = (), mass_flow_sources: 'tuple[object, ...]' = ()) -> None
```

Fields:

- `derivative_models: tuple[object, ...]` = `()`
- `wrench_models: tuple[object, ...]` = `()`
- `mass_flow_sources: tuple[object, ...]` = `()`

Methods:

- `combine(*bundles: "'SubsystemBundle'") -> "'SubsystemBundle'"`

### `WrenchSpecificForceBodyProvider`

`uniflight.subsystems.WrenchSpecificForceBodyProvider`

Body-frame specific force from selected non-slosh wrench models.

```python
WrenchSpecificForceBodyProvider(self, wrench_models: 'tuple[object, ...]', mass_properties: 'object') -> None
```

Fields:

- `wrench_models: tuple[object, ...]`
- `mass_properties: object`

Methods:

- `__call__(self, state: 'StateView') -> 'np.ndarray'` — Call self as a function.
