# Reference cases

Bundled landing-case builders used by examples and robustness campaigns. These are research fixtures, not flown vehicles.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.validation_f`

Milestone F/F.1 reference landing scenario used for validation and benchmarks.

### `FLandingResult`

`uniflight.validation_f.FLandingResult`

FLandingResult(result: 'ClosedLoopResult', metrics: 'Mapping[str, float | bool]')

```python
FLandingResult(self, result: 'ClosedLoopResult', metrics: 'Mapping[str, float | bool]') -> None
```

Fields:

- `result: ClosedLoopResult`
- `metrics: Mapping[str, float | bool]`

### `build_f_landing_case`

`uniflight.validation_f.build_f_landing_case`

```python
build_f_landing_case(*, seed: 'int', lateral_y: 'float' = 10.0, lateral_z: 'float' = 0.0, radial_speed: 'float' = -12.0, thrust_scale: 'float' = 1.0, sensor_bias_y: 'float' = 0.0, sample_period: 'float' = 0.5, integrator_kind: 'str' = 'scipy', rk4_step: 'float' = 0.1, record_trajectory: 'bool' = True, record_gnc_records: 'bool | None' = None)
```

### `f_landing_monte_carlo_case`

`uniflight.validation_f.f_landing_monte_carlo_case`

Pickleable module-level case function for multiprocessing campaigns.

```python
f_landing_monte_carlo_case(params: 'Mapping[str, float]', rng: 'np.random.Generator', *, sample_period: 'float' = 0.5, integrator_kind: 'str' = 'rk4', rk4_step: 'float' = 0.1) -> 'Mapping[str, float | bool]'
```

### `run_f_landing`

`uniflight.validation_f.run_f_landing`

```python
run_f_landing(*, seed: 'int' = 7, sample_period: 'float' = 0.5, integrator_kind: 'str' = 'scipy', rk4_step: 'float' = 0.1, record_trajectory: 'bool' = True, record_gnc_records: 'bool | None' = None, **kwargs) -> 'FLandingResult'
```

## `uniflight.validation_g`

Milestone G robust terminal-landing scenario used for validation and campaigns.

### `GLandingResult`

`uniflight.validation_g.GLandingResult`

GLandingResult(result: 'ClosedLoopResult', metrics: 'Mapping[str, float | bool]')

```python
GLandingResult(self, result: 'ClosedLoopResult', metrics: 'Mapping[str, float | bool]') -> None
```

Fields:

- `result: ClosedLoopResult`
- `metrics: Mapping[str, float | bool]`

### `build_g_landing_case`

`uniflight.validation_g.build_g_landing_case`

```python
build_g_landing_case(*, seed: 'int', lateral_y: 'float' = 10.0, lateral_z: 'float' = 0.0, radial_speed: 'float' = -12.0, thrust_scale: 'float' = 1.0, sensor_bias_y: 'float' = 0.0, sample_period: 'float' = 0.5, integrator_kind: 'str' = 'scipy', rk4_step: 'float' = 0.1, record_trajectory: 'bool' = True, record_gnc_records: 'bool | None' = None)
```

### `g_landing_monte_carlo_case`

`uniflight.validation_g.g_landing_monte_carlo_case`

Pickleable module-level case function for multiprocessing campaigns.

```python
g_landing_monte_carlo_case(params: 'Mapping[str, float]', rng: 'np.random.Generator', *, sample_period: 'float' = 0.5, integrator_kind: 'str' = 'rk4', rk4_step: 'float' = 0.1) -> 'Mapping[str, float | bool]'
```

### `run_g_landing`

`uniflight.validation_g.run_g_landing`

```python
run_g_landing(*, seed: 'int' = 7, sample_period: 'float' = 0.5, integrator_kind: 'str' = 'scipy', rk4_step: 'float' = 0.1, record_trajectory: 'bool' = True, record_gnc_records: 'bool | None' = None, **kwargs) -> 'GLandingResult'
```
