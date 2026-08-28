# Guidance, navigation, and control

Sampled-data command bus, sensors, EKF, landing GNC, abort limits, and Monte Carlo robustness.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.actuators`

### `BusScalarProvider`

`uniflight.actuators.BusScalarProvider`

BusScalarProvider(bus: 'GNCCommandBus', attribute: 'str')

```python
BusScalarProvider(self, bus: 'GNCCommandBus', attribute: 'str') -> None
```

Fields:

- `bus: GNCCommandBus`
- `attribute: str`

Methods:

- `__call__(self, state: 'StateView') -> 'float'` — Call self as a function.

### `CommandedBodyTorque`

`uniflight.actuators.CommandedBodyTorque`

Ideal bounded body-moment actuator driven by a sampled command bus.

```python
CommandedBodyTorque(self, bus: 'GNCCommandBus', max_torque_b: 'np.ndarray | float', source: 'str' = 'commanded-body-torque') -> None
```

Fields:

- `bus: GNCCommandBus`
- `max_torque_b: np.ndarray | float`
- `source: str` = `'commanded-body-torque'`

Methods:

- `wrench(self, state: 'StateView') -> 'Wrench'`

### `FirstOrderLimitedStateActuator`

`uniflight.actuators.FirstOrderLimitedStateActuator`

First-order actuator state with position and slew-rate limits.

```python
FirstOrderLimitedStateActuator(self, field_name: 'str', command: 'float | CommandProvider', time_constant: 'float', lower: 'float', upper: 'float', rate_limit: 'float' = inf) -> None
```

Fields:

- `field_name: str`
- `command: float | CommandProvider`
- `time_constant: float`
- `lower: float`
- `upper: float`
- `rate_limit: float` = `inf`

Methods:

- `command_value(self, state: 'StateView') -> 'float'`
- `derivatives(self, state: 'StateView') -> 'dict[str, float]'`

### `GNCCommandBus`

`uniflight.actuators.GNCCommandBus`

Zero-order-held commands shared by sampled GNC and continuous plant models.

```python
GNCCommandBus(self, throttle: 'float' = 0.0, pitch_gimbal: 'float' = 0.0, yaw_gimbal: 'float' = 0.0, torque_b: 'np.ndarray' = <factory>) -> None
```

Fields:

- `throttle: float` = `0.0`
- `pitch_gimbal: float` = `0.0`
- `yaw_gimbal: float` = `0.0`
- `torque_b: np.ndarray` *(factory)*

Methods:

- `set(self, *, throttle: 'float | None' = None, pitch_gimbal: 'float | None' = None, yaw_gimbal: 'float | None' = None, torque_b: 'np.ndarray | None' = None) -> 'None'`

### `SecondOrderLimitedStateActuator`

`uniflight.actuators.SecondOrderLimitedStateActuator`

Second-order servo with position, velocity and acceleration limits.

```python
SecondOrderLimitedStateActuator(self, position_key: 'str', rate_key: 'str', command: 'float | CommandProvider', natural_frequency_hz: 'float', damping_ratio: 'float', lower: 'float', upper: 'float', rate_limit: 'float' = inf, acceleration_limit: 'float' = inf) -> None
```

Fields:

- `position_key: str`
- `rate_key: str`
- `command: float | CommandProvider`
- `natural_frequency_hz: float`
- `damping_ratio: float`
- `lower: float`
- `upper: float`
- `rate_limit: float` = `inf`
- `acceleration_limit: float` = `inf`

Methods:

- `__call__(self, state: 'StateView') -> 'float'` — Return the physically bounded actuator position for plant closures.
- `command_value(self, state: 'StateView') -> 'float'`
- `derivatives(self, state: 'StateView') -> 'dict[str, float]'`

### `StateFieldProvider`

`uniflight.actuators.StateFieldProvider`

StateFieldProvider(field_name: 'str')

```python
StateFieldProvider(self, field_name: 'str') -> None
```

Fields:

- `field_name: str`

Methods:

- `__call__(self, state: 'StateView') -> 'float'` — Call self as a function.

## `uniflight.sensors`

### `AttitudeRateMeasurement`

`uniflight.sensors.AttitudeRateMeasurement`

AttitudeRateMeasurement(time: 'float', attitude: 'np.ndarray', angular_rate: 'np.ndarray')

```python
AttitudeRateMeasurement(self, time: 'float', attitude: 'np.ndarray', angular_rate: 'np.ndarray') -> None
```

Fields:

- `time: float`
- `attitude: np.ndarray`
- `angular_rate: np.ndarray`

### `AttitudeRateSensor`

`uniflight.sensors.AttitudeRateSensor`

AttitudeRateSensor(attitude_std_rad: 'float' = 0.0, rate_std: 'float | np.ndarray' = 0.0)

```python
AttitudeRateSensor(self, attitude_std_rad: 'float' = 0.0, rate_std: 'float | np.ndarray' = 0.0) -> None
```

Fields:

- `attitude_std_rad: float` = `0.0`
- `rate_std: float | np.ndarray` = `0.0`

Methods:

- `measure(self, state: 'StateView', rng: 'np.random.Generator') -> 'AttitudeRateMeasurement'`

### `PositionVelocitySensor`

`uniflight.sensors.PositionVelocitySensor`

Generic inertial position/velocity navigation measurement source.

```python
PositionVelocitySensor(self, position_std: 'float | np.ndarray', velocity_std: 'float | np.ndarray', position_bias_i: 'np.ndarray | None' = None, velocity_bias_i: 'np.ndarray | None' = None, name: 'str' = 'position-velocity') -> None
```

Fields:

- `position_std: float | np.ndarray`
- `velocity_std: float | np.ndarray`
- `position_bias_i: np.ndarray | None` = `None`
- `velocity_bias_i: np.ndarray | None` = `None`
- `name: str` = `'position-velocity'`

Methods:

- `covariance` *(property)*
- `measure(self, state: 'StateView', rng: 'np.random.Generator') -> 'SensorMeasurement'`

### `RadarAltimeterSensor`

`uniflight.sensors.RadarAltimeterSensor`

RadarAltimeterSensor(terrain: 'TerrainModel', altitude_std: 'float', bias: 'float' = 0.0, name: 'str' = 'radar-altimeter')

```python
RadarAltimeterSensor(self, terrain: 'TerrainModel', altitude_std: 'float', bias: 'float' = 0.0, name: 'str' = 'radar-altimeter') -> None
```

Fields:

- `terrain: TerrainModel`
- `altitude_std: float`
- `bias: float` = `0.0`
- `name: str` = `'radar-altimeter'`

Methods:

- `measure(self, state: 'StateView', rng: 'np.random.Generator') -> 'SensorMeasurement'`

### `SensorMeasurement`

`uniflight.sensors.SensorMeasurement`

SensorMeasurement(name: 'str', time: 'float', value: 'np.ndarray', covariance: 'np.ndarray')

```python
SensorMeasurement(self, name: 'str', time: 'float', value: 'np.ndarray', covariance: 'np.ndarray') -> None
```

Fields:

- `name: str`
- `time: float`
- `value: np.ndarray`
- `covariance: np.ndarray`

## `uniflight.estimation`

### `EKFUpdate`

`uniflight.estimation.EKFUpdate`

EKFUpdate(innovation: 'np.ndarray', innovation_covariance: 'np.ndarray', kalman_gain: 'np.ndarray', nis: 'float')

```python
EKFUpdate(self, innovation: 'np.ndarray', innovation_covariance: 'np.ndarray', kalman_gain: 'np.ndarray', nis: 'float') -> None
```

Fields:

- `innovation: np.ndarray`
- `innovation_covariance: np.ndarray`
- `kalman_gain: np.ndarray`
- `nis: float`

### `ExtendedKalmanFilter`

`uniflight.estimation.ExtendedKalmanFilter`

Small generic discrete-time EKF with Joseph covariance update.

```python
ExtendedKalmanFilter(self, x0: 'np.ndarray', covariance0: 'np.ndarray')
```

Methods:

- `predict(self, process: 'Callable[[np.ndarray], np.ndarray]', process_covariance: 'np.ndarray', jacobian: 'np.ndarray | None' = None) -> 'None'`
- `update(self, measurement: 'SensorMeasurement', measurement_function: 'VectorFunction', jacobian: 'np.ndarray | None' = None) -> 'EKFUpdate'`

### `KinematicProcessModel`

`uniflight.estimation.KinematicProcessModel`

6-state [r_I,v_I] process model with arbitrary gravity field.

```python
KinematicProcessModel(self, gravity: 'object', acceleration_i: 'np.ndarray | Callable[[], np.ndarray]' = <factory>) -> None
```

Fields:

- `gravity: object`
- `acceleration_i: np.ndarray | Callable[[], np.ndarray]` *(factory)*

Methods:

- `propagate(self, x: 'np.ndarray', dt: 'float') -> 'np.ndarray'`

### `TranslationalNavigationEKF`

`uniflight.estimation.TranslationalNavigationEKF`

Convenience EKF for inertial position/velocity navigation.

```python
TranslationalNavigationEKF(self, x0: 'np.ndarray', covariance0: 'np.ndarray', gravity: 'object', accel_process_std: 'float' = 0.5)
```

Methods:

- `covariance` *(property)*
- `predict(self, dt: 'float', control_acceleration_i: 'np.ndarray') -> 'None'`
- `update_position_velocity(self, measurement: 'SensorMeasurement') -> 'EKFUpdate'`
- `x` *(property)*

### `numerical_jacobian`

`uniflight.estimation.numerical_jacobian`

```python
numerical_jacobian(function: 'VectorFunction', x: 'np.ndarray', rel_step: 'float | None' = None) -> 'np.ndarray'
```

## `uniflight.control`

### `AdaptiveThrustScaleEstimator`

`uniflight.control.AdaptiveThrustScaleEstimator`

Scalar online estimate of effective thrust relative to the nominal model.

```python
AdaptiveThrustScaleEstimator(self, estimate: 'float' = 1.0, adaptation_gain: 'float' = 0.08, minimum: 'float' = 0.8, maximum: 'float' = 1.2, min_commanded_acceleration: 'float' = 0.5, innovation_limit: 'float' = 0.25, _previous_time: 'float | None' = None, _previous_velocity_i: 'np.ndarray | None' = None, _previous_thrust_acceleration_i: 'np.ndarray | None' = None) -> None
```

Fields:

- `estimate: float` = `1.0`
- `adaptation_gain: float` = `0.08`
- `minimum: float` = `0.8`
- `maximum: float` = `1.2`
- `min_commanded_acceleration: float` = `0.5`
- `innovation_limit: float` = `0.25`
- `_previous_time: float | None` = `None`
- `_previous_velocity_i: np.ndarray | None` = `None`
- `_previous_thrust_acceleration_i: np.ndarray | None` = `None`

Methods:

- `commit_command(self, thrust_acceleration_i: 'np.ndarray') -> 'None'`
- `observe(self, time: 'float', estimate_rv: 'np.ndarray', gravity_i: 'np.ndarray') -> 'float'`

### `GNCDecision`

`uniflight.control.GNCDecision`

GNCDecision(throttle_command: 'float', torque_command_b: 'np.ndarray', thrust_direction_i: 'np.ndarray', thrust_acceleration_i: 'np.ndarray', desired_attitude: 'np.ndarray')

```python
GNCDecision(self, throttle_command: 'float', torque_command_b: 'np.ndarray', thrust_direction_i: 'np.ndarray', thrust_acceleration_i: 'np.ndarray', desired_attitude: 'np.ndarray') -> None
```

Fields:

- `throttle_command: float`
- `torque_command_b: np.ndarray`
- `thrust_direction_i: np.ndarray`
- `thrust_acceleration_i: np.ndarray`
- `desired_attitude: np.ndarray`

### `LandingGNCController`

`uniflight.control.LandingGNCController`

LandingGNCController(guidance: 'VectorLandingGuidance', attitude_controller: 'QuaternionPDController', engine_exhaust_velocity: 'float', engine_mdot_exhaust: 'float', bus: 'GNCCommandBus', thrust_scale_estimator: 'AdaptiveThrustScaleEstimator | None' = None)

```python
LandingGNCController(self, guidance: 'VectorLandingGuidance', attitude_controller: 'QuaternionPDController', engine_exhaust_velocity: 'float', engine_mdot_exhaust: 'float', bus: 'GNCCommandBus', thrust_scale_estimator: 'AdaptiveThrustScaleEstimator | None' = None) -> None
```

Fields:

- `guidance: VectorLandingGuidance`
- `attitude_controller: QuaternionPDController`
- `engine_exhaust_velocity: float`
- `engine_mdot_exhaust: float`
- `bus: GNCCommandBus`
- `thrust_scale_estimator: AdaptiveThrustScaleEstimator | None` = `None`

Methods:

- `update(self, truth: 'StateView', estimate_rv: 'np.ndarray', attitude_measurement: 'AttitudeRateMeasurement') -> 'GNCDecision'`

### `QuaternionPDController`

`uniflight.control.QuaternionPDController`

QuaternionPDController(kp: 'float', kd: 'float', max_torque: 'float | np.ndarray')

```python
QuaternionPDController(self, kp: 'float', kd: 'float', max_torque: 'float | np.ndarray') -> None
```

Fields:

- `kp: float`
- `kd: float`
- `max_torque: float | np.ndarray`

Methods:

- `command(self, attitude: 'np.ndarray', angular_rate_b: 'np.ndarray', desired_attitude: 'np.ndarray', desired_rate_b: 'np.ndarray | None' = None) -> 'np.ndarray'`

### `ThrustGuidanceCommand`

`uniflight.control.ThrustGuidanceCommand`

ThrustGuidanceCommand(throttle: 'float', direction_i: 'np.ndarray', thrust_acceleration_i: 'np.ndarray', desired_total_acceleration_i: 'np.ndarray', position_error_i: 'np.ndarray', velocity_error_i: 'np.ndarray')

```python
ThrustGuidanceCommand(self, throttle: 'float', direction_i: 'np.ndarray', thrust_acceleration_i: 'np.ndarray', desired_total_acceleration_i: 'np.ndarray', position_error_i: 'np.ndarray', velocity_error_i: 'np.ndarray') -> None
```

Fields:

- `throttle: float`
- `direction_i: np.ndarray`
- `thrust_acceleration_i: np.ndarray`
- `desired_total_acceleration_i: np.ndarray`
- `position_error_i: np.ndarray`
- `velocity_error_i: np.ndarray`

### `VectorLandingGuidance`

`uniflight.control.VectorLandingGuidance`

Planet-agnostic 3-D terminal guidance with gravity feed-forward.

```python
VectorLandingGuidance(self, environment: 'PlanetaryEnvironment', target_position_i: 'np.ndarray', kp_position: 'float', kd_velocity: 'float', max_thrust_acceleration: 'float', target_velocity_i: 'np.ndarray | None' = None, terminal_sink_rate: 'float' = 0.0, terminal_zone: 'float' = 0.0) -> None
```

Fields:

- `environment: PlanetaryEnvironment`
- `target_position_i: np.ndarray`
- `kp_position: float`
- `kd_velocity: float`
- `max_thrust_acceleration: float`
- `target_velocity_i: np.ndarray | None` = `None`
- `terminal_sink_rate: float` = `0.0`
- `terminal_zone: float` = `0.0`

Methods:

- `evaluate(self, estimate_rv: 'np.ndarray', available_thrust_acceleration: 'float') -> 'ThrustGuidanceCommand'`

### `quaternion_align_body_x`

`uniflight.control.quaternion_align_body_x`

Construct B->I attitude whose +x_B axis points along ``direction_i``.

```python
quaternion_align_body_x(direction_i: 'np.ndarray', up_hint_i: 'np.ndarray | None' = None) -> 'np.ndarray'
```

## `uniflight.aborts`

### `AbortManager`

`uniflight.aborts.AbortManager`

AbortManager(rules: 'tuple[LimitAbortRule, ...]')

```python
AbortManager(self, rules: 'tuple[LimitAbortRule, ...]') -> None
```

Fields:

- `rules: tuple[LimitAbortRule, ...]`

Methods:

- `events(self) -> 'tuple[Event, ...]'`
- `violations(self, state: 'StateView') -> 'tuple[str, ...]'`

### `LimitAbortRule`

`uniflight.aborts.LimitAbortRule`

LimitAbortRule(name: 'str', schema: 'StateSchema', metric: 'Metric', upper: 'float | None' = None, lower: 'float | None' = None, priority: 'int' = 1000)

```python
LimitAbortRule(self, name: 'str', schema: 'StateSchema', metric: 'Metric', upper: 'float | None' = None, lower: 'float | None' = None, priority: 'int' = 1000) -> None
```

Fields:

- `name: str`
- `schema: StateSchema`
- `metric: Metric`
- `upper: float | None` = `None`
- `lower: float | None` = `None`
- `priority: int` = `1000`

Methods:

- `event(self) -> 'Event'`
- `violated(self, state: 'StateView') -> 'bool'`

## `uniflight.montecarlo`

### `Dispersion`

`uniflight.montecarlo.Dispersion`

Methods:

- `sample(self, rng: 'np.random.Generator')`

### `MetricStatistics`

`uniflight.montecarlo.MetricStatistics`

MetricStatistics(mean: 'float', std: 'float', minimum: 'float', maximum: 'float', p05: 'float', median: 'float', p95: 'float')

```python
MetricStatistics(self, mean: 'float', std: 'float', minimum: 'float', maximum: 'float', p05: 'float', median: 'float', p95: 'float') -> None
```

Fields:

- `mean: float`
- `std: float`
- `minimum: float`
- `maximum: float`
- `p05: float`
- `median: float`
- `p95: float`

### `MonteCarloCaseResult`

`uniflight.montecarlo.MonteCarloCaseResult`

MonteCarloCaseResult(index: 'int', seed: 'int', parameters: 'Mapping[str, float]', metrics: 'Mapping[str, float | bool]')

```python
MonteCarloCaseResult(self, index: 'int', seed: 'int', parameters: 'Mapping[str, float]', metrics: 'Mapping[str, float | bool]') -> None
```

Fields:

- `index: int`
- `seed: int`
- `parameters: Mapping[str, float]`
- `metrics: Mapping[str, float | bool]`

### `MonteCarloRunner`

`uniflight.montecarlo.MonteCarloRunner`

Deterministic serial/parallel Monte Carlo runner.

```python
MonteCarloRunner(self, case_function: 'Callable[[Mapping[str, float], np.random.Generator], Mapping[str, float | bool]]', dispersions: 'Mapping[str, Dispersion]', base_seed: 'int' = 0)
```

Methods:

- `run(self, n_cases: 'int', *, workers: 'int' = 1, chunksize: 'int' = 1, progress: 'Callable[[int, int], None] | None' = None) -> 'MonteCarloSummary'`

### `MonteCarloSummary`

`uniflight.montecarlo.MonteCarloSummary`

MonteCarloSummary(cases: 'tuple[MonteCarloCaseResult, ...]', success_rate: 'float', statistics: 'Mapping[str, MetricStatistics]', elapsed_seconds: 'float' = 0.0, workers: 'int' = 1)

```python
MonteCarloSummary(self, cases: 'tuple[MonteCarloCaseResult, ...]', success_rate: 'float', statistics: 'Mapping[str, MetricStatistics]', elapsed_seconds: 'float' = 0.0, workers: 'int' = 1) -> None
```

Fields:

- `cases: tuple[MonteCarloCaseResult, ...]`
- `success_rate: float`
- `statistics: Mapping[str, MetricStatistics]`
- `elapsed_seconds: float` = `0.0`
- `workers: int` = `1`

### `NormalDispersion`

`uniflight.montecarlo.NormalDispersion`

NormalDispersion(mean: 'float', std: 'float')

```python
NormalDispersion(self, mean: 'float', std: 'float') -> None
```

Fields:

- `mean: float`
- `std: float`

Methods:

- `sample(self, rng)`

### `UniformDispersion`

`uniflight.montecarlo.UniformDispersion`

UniformDispersion(low: 'float', high: 'float')

```python
UniformDispersion(self, low: 'float', high: 'float') -> None
```

Fields:

- `low: float`
- `high: float`

Methods:

- `sample(self, rng)`

### `automatic_worker_count`

`uniflight.montecarlo.automatic_worker_count`

Resolve a conservative process count for independent Monte Carlo cases.

```python
automatic_worker_count(n_cases: 'int', reserve_cores: 'int' = 1) -> 'int'
```

## `uniflight.closed_loop`

### `ClosedLoopResult`

`uniflight.closed_loop.ClosedLoopResult`

ClosedLoopResult(times: 'np.ndarray', states: 'np.ndarray', gnc_records: 'tuple[GNCRecord, ...]', events: 'tuple[EventOccurrence, ...]', terminated_by: 'str | None', success: 'bool', message: 'str', integration_segments: 'int' = 0)

```python
ClosedLoopResult(self, times: 'np.ndarray', states: 'np.ndarray', gnc_records: 'tuple[GNCRecord, ...]', events: 'tuple[EventOccurrence, ...]', terminated_by: 'str | None', success: 'bool', message: 'str', integration_segments: 'int' = 0) -> None
```

Fields:

- `times: np.ndarray`
- `states: np.ndarray`
- `gnc_records: tuple[GNCRecord, ...]`
- `events: tuple[EventOccurrence, ...]`
- `terminated_by: str | None`
- `success: bool`
- `message: str`
- `integration_segments: int` = `0`

### `GNCRecord`

`uniflight.closed_loop.GNCRecord`

GNCRecord(time: 'float', estimate_rv: 'np.ndarray', covariance: 'np.ndarray', measurement_rv: 'np.ndarray', throttle_command: 'float', torque_command_b: 'np.ndarray', thrust_direction_i: 'np.ndarray', thrust_scale_estimate: 'float' = 1.0)

```python
GNCRecord(self, time: 'float', estimate_rv: 'np.ndarray', covariance: 'np.ndarray', measurement_rv: 'np.ndarray', throttle_command: 'float', torque_command_b: 'np.ndarray', thrust_direction_i: 'np.ndarray', thrust_scale_estimate: 'float' = 1.0) -> None
```

Fields:

- `time: float`
- `estimate_rv: np.ndarray`
- `covariance: np.ndarray`
- `measurement_rv: np.ndarray`
- `throttle_command: float`
- `torque_command_b: np.ndarray`
- `thrust_direction_i: np.ndarray`
- `thrust_scale_estimate: float` = `1.0`

### `SampledDataClosedLoopEngine`

`uniflight.closed_loop.SampledDataClosedLoopEngine`

Propagate the plant between chronological sampled-data GNC updates.

```python
SampledDataClosedLoopEngine(self, rhs: 'Callable', schema: 'StateSchema', position_velocity_sensor: 'PositionVelocitySensor', attitude_rate_sensor: 'AttitudeRateSensor', navigator: 'TranslationalNavigationEKF', controller: 'LandingGNCController', sample_period: 'float', integrator=None, seed: 'int' = 0, record_trajectory: 'bool' = True, record_gnc_records: 'bool' = True)
```

Methods:

- `run(self, t_span: 'tuple[float, float]', y0: 'np.ndarray', events: 'tuple[Event, ...] | list[Event]' = ()) -> 'ClosedLoopResult'`
