# Optimization and targeting

Design spaces, finite-difference Jacobians, SLSQP targeting, multiple shooting, and batch evaluation.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.optimization`

Milestone H: generic trajectory targeting and optimization.

### `BatchEvaluationResult`

`uniflight.optimization.BatchEvaluationResult`

BatchEvaluationResult(inputs: 'tuple[np.ndarray, ...]', outputs: 'tuple[object, ...]', workers: 'int')

```python
BatchEvaluationResult(self, inputs: 'tuple[np.ndarray, ...]', outputs: 'tuple[object, ...]', workers: 'int') -> None
```

Fields:

- `inputs: tuple[np.ndarray, ...]`
- `outputs: tuple[object, ...]`
- `workers: int`

### `DesignSpace`

`uniflight.optimization.DesignSpace`

```python
DesignSpace(self, variables: 'Sequence[DesignVariable]')
```

Methods:

- `as_mapping(self, physical: 'ArrayLike') -> 'dict[str, float]'`
- `bounds_physical` *(property)*
- `bounds_scaled` *(property)*
- `initial_physical` *(property)*
- `initial_scaled` *(property)*
- `names` *(property)*
- `size` *(property)*
- `to_physical(self, scaled: 'ArrayLike') -> 'np.ndarray'`
- `to_scaled(self, physical: 'ArrayLike') -> 'np.ndarray'`

### `DesignVariable`

`uniflight.optimization.DesignVariable`

One bounded scalar design variable.

```python
DesignVariable(self, name: 'str', initial: 'float', lower: 'float' = -inf, upper: 'float' = inf, scale: 'float' = 1.0) -> None
```

Fields:

- `name: str`
- `initial: float`
- `lower: float` = `-inf`
- `upper: float` = `inf`
- `scale: float` = `1.0`

### `FiniteDifferenceConfig`

`uniflight.optimization.FiniteDifferenceConfig`

FiniteDifferenceConfig(relative_step: 'float' = 1e-05, absolute_step: 'float' = 1e-08)

```python
FiniteDifferenceConfig(self, relative_step: 'float' = 1e-05, absolute_step: 'float' = 1e-08) -> None
```

Fields:

- `relative_step: float` = `1e-05`
- `absolute_step: float` = `1e-08`

### `MetricConstraint`

`uniflight.optimization.MetricConstraint`

Bounded nonlinear constraint on a named scalar/vector metric.

```python
MetricConstraint(self, metric: 'str', lower: 'float | np.ndarray' = -inf, upper: 'float | np.ndarray' = inf, scale: 'float | np.ndarray' = 1.0, name: 'str | None' = None) -> None
```

Fields:

- `metric: str`
- `lower: float | np.ndarray` = `-inf`
- `upper: float | np.ndarray` = `inf`
- `scale: float | np.ndarray` = `1.0`
- `name: str | None` = `None`

Methods:

- `bounds(self, metrics: 'Metrics') -> 'tuple[np.ndarray, np.ndarray]'`
- `components(self, metrics: 'Metrics') -> 'np.ndarray'`

### `MetricObjective`

`uniflight.optimization.MetricObjective`

Scalar objective constructed from a named evaluator metric.

```python
MetricObjective(self, metric: 'str', sense: 'str' = 'minimize', weight: 'float' = 1.0, reference: 'float' = 0.0, scale: 'float' = 1.0) -> None
```

Fields:

- `metric: str`
- `sense: str` = `'minimize'`
- `weight: float` = `1.0`
- `reference: float` = `0.0`
- `scale: float` = `1.0`

Methods:

- `value(self, metrics: 'Metrics') -> 'float'`

### `MultipleShootingTranscription`

`uniflight.optimization.MultipleShootingTranscription`

Continuity-defect generator for a multiple-shooting trajectory.

```python
MultipleShootingTranscription(self, propagators: 'tuple[Callable[[np.ndarray, Mapping[str, float]], np.ndarray], ...]', state_size: 'int') -> None
```

Fields:

- `propagators: tuple[Callable[[np.ndarray, Mapping[str, float]], np.ndarray], ...]`
- `state_size: int`

Methods:

- `defects(self, nodes: 'np.ndarray', parameters: 'Mapping[str, float]') -> 'np.ndarray'`
- `flatten_nodes(self, nodes: 'np.ndarray') -> 'np.ndarray'`
- `segment_count` *(property)*
- `unflatten_nodes(self, packed: 'ArrayLike') -> 'np.ndarray'`

### `OptimizationResult`

`uniflight.optimization.OptimizationResult`

OptimizationResult(success: 'bool', message: 'str', design: 'Mapping[str, float]', objective: 'float', metrics: 'Metrics', max_constraint_violation: 'float', nfev: 'int', nit: 'int | None', method: 'str', raw_result: 'object')

```python
OptimizationResult(self, success: 'bool', message: 'str', design: 'Mapping[str, float]', objective: 'float', metrics: 'Metrics', max_constraint_violation: 'float', nfev: 'int', nit: 'int | None', method: 'str', raw_result: 'object') -> None
```

Fields:

- `success: bool`
- `message: str`
- `design: Mapping[str, float]`
- `objective: float`
- `metrics: Metrics`
- `max_constraint_violation: float`
- `nfev: int`
- `nit: int | None`
- `method: str`
- `raw_result: object`

### `OptimizationSettings`

`uniflight.optimization.OptimizationSettings`

OptimizationSettings(method: 'str' = 'SLSQP', maxiter: 'int' = 200, ftol: 'float' = 1e-09, constraint_tolerance: 'float' = 1e-07, use_finite_difference_jacobian: 'bool' = True, fallback_method: 'str | None' = 'COBYLA', fd: 'FiniteDifferenceConfig' = <factory>)

```python
OptimizationSettings(self, method: 'str' = 'SLSQP', maxiter: 'int' = 200, ftol: 'float' = 1e-09, constraint_tolerance: 'float' = 1e-07, use_finite_difference_jacobian: 'bool' = True, fallback_method: 'str | None' = 'COBYLA', fd: 'FiniteDifferenceConfig' = <factory>) -> None
```

Fields:

- `method: str` = `'SLSQP'`
- `maxiter: int` = `200`
- `ftol: float` = `1e-09`
- `constraint_tolerance: float` = `1e-07`
- `use_finite_difference_jacobian: bool` = `True`
- `fallback_method: str | None` = `'COBYLA'`
- `fd: FiniteDifferenceConfig` *(factory)*

### `ProblemEvaluation`

`uniflight.optimization.ProblemEvaluation`

ProblemEvaluation(physical_design: 'np.ndarray', parameters: 'Mapping[str, float]', metrics: 'Metrics', objective: 'float')

```python
ProblemEvaluation(self, physical_design: 'np.ndarray', parameters: 'Mapping[str, float]', metrics: 'Metrics', objective: 'float') -> None
```

Fields:

- `physical_design: np.ndarray`
- `parameters: Mapping[str, float]`
- `metrics: Metrics`
- `objective: float`

### `TargetingResult`

`uniflight.optimization.TargetingResult`

TargetingResult(success: 'bool', message: 'str', design: 'Mapping[str, float]', residual: 'np.ndarray', residual_norm: 'float', nfev: 'int', raw_result: 'object')

```python
TargetingResult(self, success: 'bool', message: 'str', design: 'Mapping[str, float]', residual: 'np.ndarray', residual_norm: 'float', nfev: 'int', raw_result: 'object') -> None
```

Fields:

- `success: bool`
- `message: str`
- `design: Mapping[str, float]`
- `residual: np.ndarray`
- `residual_norm: float`
- `nfev: int`
- `raw_result: object`

### `TargetingSettings`

`uniflight.optimization.TargetingSettings`

TargetingSettings(xtol: 'float' = 1e-10, ftol: 'float' = 1e-10, gtol: 'float' = 1e-10, max_nfev: 'int' = 200, fd: 'FiniteDifferenceConfig' = <factory>)

```python
TargetingSettings(self, xtol: 'float' = 1e-10, ftol: 'float' = 1e-10, gtol: 'float' = 1e-10, max_nfev: 'int' = 200, fd: 'FiniteDifferenceConfig' = <factory>) -> None
```

Fields:

- `xtol: float` = `1e-10`
- `ftol: float` = `1e-10`
- `gtol: float` = `1e-10`
- `max_nfev: int` = `200`
- `fd: FiniteDifferenceConfig` *(factory)*

### `TrajectoryEvaluator`

`uniflight.optimization.TrajectoryEvaluator`

Base class for protocol classes.

```python
TrajectoryEvaluator(self, *args, **kwargs)
```

Methods:

- `__call__(self, parameters: 'Mapping[str, float]') -> 'Metrics'` — Call self as a function.

### `TrajectoryOptimizer`

`uniflight.optimization.TrajectoryOptimizer`

```python
TrajectoryOptimizer(self, settings: 'OptimizationSettings | None' = None)
```

Methods:

- `solve(self, problem: 'TrajectoryProblem') -> 'OptimizationResult'`

### `TrajectoryProblem`

`uniflight.optimization.TrajectoryProblem`

Black-box simulation optimization problem.

```python
TrajectoryProblem(self, design_space: 'DesignSpace', evaluator: 'TrajectoryEvaluator', objective: 'MetricObjective | Callable[[Metrics], float]', constraints: 'Sequence[MetricConstraint]' = (), *, cache_size: 'int' = 128)
```

Methods:

- `clear_cache(self) -> 'None'`
- `constraint_values(self, scaled: 'ArrayLike') -> 'list[tuple[MetricConstraint, np.ndarray, np.ndarray, np.ndarray]]'`
- `evaluate_physical(self, physical: 'ArrayLike') -> 'ProblemEvaluation'`
- `evaluate_scaled(self, scaled: 'ArrayLike') -> 'ProblemEvaluation'`

### `TrajectoryTargeter`

`uniflight.optimization.TrajectoryTargeter`

Bounded nonlinear least-squares targeter.

```python
TrajectoryTargeter(self, design_space: 'DesignSpace', residual: 'Callable[[Mapping[str, float]], ArrayLike]', settings: 'TargetingSettings | None' = None)
```

Methods:

- `solve(self) -> 'TargetingResult'`

### `finite_difference_jacobian`

`uniflight.optimization.finite_difference_jacobian`

Bound-aware central finite-difference Jacobian.

```python
finite_difference_jacobian(fun: 'Callable[[np.ndarray], ArrayLike]', x: 'ArrayLike', *, bounds: 'tuple[ArrayLike, ArrayLike] | None' = None, config: 'FiniteDifferenceConfig | None' = None) -> 'np.ndarray'
```

### `parallel_batch_evaluate`

`uniflight.optimization.parallel_batch_evaluate`

Evaluate independent optimization candidates in separate processes.

```python
parallel_batch_evaluate(function: 'Callable[[np.ndarray], object]', candidates: 'Sequence[ArrayLike]', *, workers: 'int' = 0, chunksize: 'int' = 1) -> 'BatchEvaluationResult'
```

## `uniflight.validation_h`

Milestone H deterministic trajectory-design reference cases.

### `build_radial_ascent_optimizer`

`uniflight.validation_h.build_radial_ascent_optimizer`

```python
build_radial_ascent_optimizer()
```

### `build_radial_ascent_targeter`

`uniflight.validation_h.build_radial_ascent_targeter`

```python
build_radial_ascent_targeter(*, mdot: 'float' = 5.0)
```

### `evaluate_radial_ascent`

`uniflight.validation_h.evaluate_radial_ascent`

Fast optimization metric path.

```python
evaluate_radial_ascent(parameters: 'Mapping[str, float]') -> 'Mapping[str, float]'
```

### `evaluate_radial_ascent_event`

`uniflight.validation_h.evaluate_radial_ascent_event`

Reference path that explicitly propagates to the apogee event.

```python
evaluate_radial_ascent_event(parameters: 'Mapping[str, float]') -> 'Mapping[str, float]'
```
