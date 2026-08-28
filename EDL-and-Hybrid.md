# EDL and hybrid modes

Parachutes, landing-gear contact, descent throttle, and discrete mode switching outside the continuous state.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.deployables`

### `FirstOrderDeployable`

`uniflight.deployables.FirstOrderDeployable`

Generic monotone deployable-state dynamics.

```python
FirstOrderDeployable(self, state_key: 'str', command: 'float | CommandProvider', deploy_time_constant: 'float', retract_time_constant: 'float | None' = None) -> None
```

Fields:

- `state_key: str`
- `command: float | CommandProvider`
- `deploy_time_constant: float`
- `retract_time_constant: float | None` = `None`

Methods:

- `derivatives(self, state: 'StateView') -> 'dict[str, float]'`

### `InflatingParachute`

`uniflight.deployables.InflatingParachute`

Reference parachute model with dynamic inflation and 6-DOF wrench output.

```python
InflatingParachute(self, environment: 'PlanetaryEnvironment', mass_properties: 'MassPropertiesModel', maximum_area: 'float', drag_coefficient: 'float | CoefficientProvider', deployment: 'FirstOrderDeployable', attachment_point_b: 'np.ndarray | None' = None, area_exponent: 'float' = 1.0, source: 'str' = 'parachute') -> None
```

Fields:

- `environment: PlanetaryEnvironment`
- `mass_properties: MassPropertiesModel`
- `maximum_area: float`
- `drag_coefficient: float | CoefficientProvider`
- `deployment: FirstOrderDeployable`
- `attachment_point_b: np.ndarray | None` = `None`
- `area_exponent: float` = `1.0`
- `source: str` = `'parachute'`

Methods:

- `derivatives(self, state: 'StateView') -> 'dict[str, float]'`
- `evaluate(self, state: 'StateView') -> 'ParachuteEvaluation'`
- `state_key` *(property)*
- `wrench(self, state: 'StateView') -> 'Wrench'`

### `ParachuteEvaluation`

`uniflight.deployables.ParachuteEvaluation`

ParachuteEvaluation(deployment: 'float', effective_area: 'float', drag_coefficient: 'float', relative_velocity_i: 'np.ndarray', speed: 'float', dynamic_pressure: 'float', drag: 'float', force_i: 'np.ndarray', moment_b_about_cg: 'np.ndarray')

```python
ParachuteEvaluation(self, deployment: 'float', effective_area: 'float', drag_coefficient: 'float', relative_velocity_i: 'np.ndarray', speed: 'float', dynamic_pressure: 'float', drag: 'float', force_i: 'np.ndarray', moment_b_about_cg: 'np.ndarray') -> None
```

Fields:

- `deployment: float`
- `effective_area: float`
- `drag_coefficient: float`
- `relative_velocity_i: np.ndarray`
- `speed: float`
- `dynamic_pressure: float`
- `drag: float`
- `force_i: np.ndarray`
- `moment_b_about_cg: np.ndarray`

## `uniflight.contact`

### `GearLeg`

`uniflight.contact.GearLeg`

GearLeg(stowed_foot_b: 'np.ndarray', deployed_foot_b: 'np.ndarray', stiffness: 'float', damping: 'float', friction_coefficient: 'float' = 0.0)

```python
GearLeg(self, stowed_foot_b: 'np.ndarray', deployed_foot_b: 'np.ndarray', stiffness: 'float', damping: 'float', friction_coefficient: 'float' = 0.0) -> None
```

Fields:

- `stowed_foot_b: np.ndarray`
- `deployed_foot_b: np.ndarray`
- `stiffness: float`
- `damping: float`
- `friction_coefficient: float` = `0.0`

### `LandingGearContact`

`uniflight.contact.LandingGearContact`

Penalty-contact landing gear with regularized Coulomb friction.

```python
LandingGearContact(self, terrain: 'TerrainModel', mass_properties: 'MassPropertiesModel', legs: 'tuple[GearLeg, ...]', deployment_state_key: 'str' = 'gear_deployment', friction_velocity_scale: 'float' = 0.1, active_threshold: 'float' = 0.95, source: 'str' = 'landing-gear-contact') -> None
```

Fields:

- `terrain: TerrainModel`
- `mass_properties: MassPropertiesModel`
- `legs: tuple[GearLeg, ...]`
- `deployment_state_key: str` = `'gear_deployment'`
- `friction_velocity_scale: float` = `0.1`
- `active_threshold: float` = `0.95`
- `source: str` = `'landing-gear-contact'`

Methods:

- `evaluate(self, state: 'StateView') -> 'LandingGearEvaluation'`
- `minimum_foot_agl(self, state: 'StateView') -> 'float'`
- `wrench(self, state: 'StateView') -> 'Wrench'`

### `LandingGearEvaluation`

`uniflight.contact.LandingGearEvaluation`

LandingGearEvaluation(deployment: 'float', legs: 'tuple[LegContactEvaluation, ...]', force_i: 'np.ndarray', moment_b_about_cg: 'np.ndarray', in_contact: 'bool')

```python
LandingGearEvaluation(self, deployment: 'float', legs: 'tuple[LegContactEvaluation, ...]', force_i: 'np.ndarray', moment_b_about_cg: 'np.ndarray', in_contact: 'bool') -> None
```

Fields:

- `deployment: float`
- `legs: tuple[LegContactEvaluation, ...]`
- `force_i: np.ndarray`
- `moment_b_about_cg: np.ndarray`
- `in_contact: bool`

### `LegContactEvaluation`

`uniflight.contact.LegContactEvaluation`

LegContactEvaluation(foot_position_i: 'np.ndarray', foot_velocity_i: 'np.ndarray', terrain: 'TerrainSample', penetration: 'float', normal_speed: 'float', normal_force: 'float', friction_force_i: 'np.ndarray', total_force_i: 'np.ndarray', moment_b_about_cg: 'np.ndarray')

```python
LegContactEvaluation(self, foot_position_i: 'np.ndarray', foot_velocity_i: 'np.ndarray', terrain: 'TerrainSample', penetration: 'float', normal_speed: 'float', normal_force: 'float', friction_force_i: 'np.ndarray', total_force_i: 'np.ndarray', moment_b_about_cg: 'np.ndarray') -> None
```

Fields:

- `foot_position_i: np.ndarray`
- `foot_velocity_i: np.ndarray`
- `terrain: TerrainSample`
- `penetration: float`
- `normal_speed: float`
- `normal_force: float`
- `friction_force_i: np.ndarray`
- `total_force_i: np.ndarray`
- `moment_b_about_cg: np.ndarray`

## `uniflight.guidance`

### `DescentGuidanceEvaluation`

`uniflight.guidance.DescentGuidanceEvaluation`

DescentGuidanceEvaluation(altitude_agl: 'float', radial_speed: 'float', desired_radial_speed: 'float', gravity_magnitude: 'float', commanded_outward_acceleration: 'float', available_thrust: 'float', throttle: 'float')

```python
DescentGuidanceEvaluation(self, altitude_agl: 'float', radial_speed: 'float', desired_radial_speed: 'float', gravity_magnitude: 'float', commanded_outward_acceleration: 'float', available_thrust: 'float', throttle: 'float') -> None
```

Fields:

- `altitude_agl: float`
- `radial_speed: float`
- `desired_radial_speed: float`
- `gravity_magnitude: float`
- `commanded_outward_acceleration: float`
- `available_thrust: float`
- `throttle: float`

### `VerticalDescentThrottle`

`uniflight.guidance.VerticalDescentThrottle`

Reference radial powered-descent guidance law.

```python
VerticalDescentThrottle(self, environment: 'PlanetaryEnvironment', terrain: 'TerrainModel', exhaust_velocity: 'float', mdot_exhaust: 'float', exit_area: 'float' = 0.0, exit_pressure: 'float' = 0.0, max_descent_speed: 'float' = 40.0, touchdown_speed: 'float' = 1.0, speed_slope: 'float' = 0.02, velocity_gain: 'float' = 0.8) -> None
```

Fields:

- `environment: PlanetaryEnvironment`
- `terrain: TerrainModel`
- `exhaust_velocity: float`
- `mdot_exhaust: float`
- `exit_area: float` = `0.0`
- `exit_pressure: float` = `0.0`
- `max_descent_speed: float` = `40.0`
- `touchdown_speed: float` = `1.0`
- `speed_slope: float` = `0.02`
- `velocity_gain: float` = `0.8`

Methods:

- `__call__(self, state: 'StateView') -> 'float'` — Call self as a function.
- `evaluate(self, state: 'StateView') -> 'DescentGuidanceEvaluation'`

## `uniflight.modes`

### `HybridMissionResult`

`uniflight.modes.HybridMissionResult`

HybridMissionResult(times: 'np.ndarray', states: 'np.ndarray', events: 'tuple[EventOccurrence, ...]', modes: 'tuple[ModeInterval, ...]', final_mode: 'str', success: 'bool', message: 'str')

```python
HybridMissionResult(self, times: 'np.ndarray', states: 'np.ndarray', events: 'tuple[EventOccurrence, ...]', modes: 'tuple[ModeInterval, ...]', final_mode: 'str', success: 'bool', message: 'str') -> None
```

Fields:

- `times: np.ndarray`
- `states: np.ndarray`
- `events: tuple[EventOccurrence, ...]`
- `modes: tuple[ModeInterval, ...]`
- `final_mode: str`
- `success: bool`
- `message: str`

### `HybridModeEngine`

`uniflight.modes.HybridModeEngine`

Sequence phase-specific RHS/event sets without embedding mode in X.

```python
HybridModeEngine(self, modes: 'Mapping[str, ModeDefinition]', transition: 'TransitionFunction', integrator: 'ScipyIVPIntegrator | None' = None)
```

Methods:

- `run(self, t_span: 'tuple[float, float]', y0: 'np.ndarray', initial_mode: 'str', max_transitions: 'int' = 100) -> 'HybridMissionResult'`

### `ModeDefinition`

`uniflight.modes.ModeDefinition`

ModeDefinition(name: 'str', rhs: 'Callable[[float, np.ndarray], np.ndarray]', events: 'tuple[Event, ...]')

```python
ModeDefinition(self, name: 'str', rhs: 'Callable[[float, np.ndarray], np.ndarray]', events: 'tuple[Event, ...]') -> None
```

Fields:

- `name: str`
- `rhs: Callable[[float, np.ndarray], np.ndarray]`
- `events: tuple[Event, ...]`

### `ModeInterval`

`uniflight.modes.ModeInterval`

ModeInterval(mode: 'str', start_time: 'float', end_time: 'float', terminal_event: 'str | None')

```python
ModeInterval(self, mode: 'str', start_time: 'float', end_time: 'float', terminal_event: 'str | None') -> None
```

Fields:

- `mode: str`
- `start_time: float`
- `end_time: float`
- `terminal_event: str | None`
