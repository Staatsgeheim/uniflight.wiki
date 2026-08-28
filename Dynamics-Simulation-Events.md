# Dynamics, simulation, and events

Single-owner RHS assembly, SciPy / RK4 integrators, hybrid event roots, and the simulation kernel.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.dynamics`

### `DerivativeModel`

`uniflight.dynamics.DerivativeModel`

Base class for protocol classes.

```python
DerivativeModel(self, *args, **kwargs)
```

Methods:

- `derivatives(self, state: 'StateView') -> 'dict[str, np.ndarray | float]'`

### `DynamicsAssembler`

`uniflight.dynamics.DynamicsAssembler`

Adds derivative contributions while enforcing one owner per state derivative.

```python
DynamicsAssembler(self, schema: 'StateSchema', models: 'list[DerivativeModel]')
```

Methods:

- `rhs(self, time: 'float', packed: 'np.ndarray') -> 'np.ndarray'`

### `IdealRocket`

`uniflight.dynamics.IdealRocket`

Ideal constant-exhaust-speed rocket acceleration model for kernel verification.

```python
IdealRocket(self, exhaust_velocity: 'float', mdot_exhaust: 'float', direction_i: 'np.ndarray') -> None
```

Fields:

- `exhaust_velocity: float`
- `mdot_exhaust: float`
- `direction_i: np.ndarray`

Methods:

- `acceleration(self, state: 'StateView') -> 'np.ndarray'`
- `derivatives(self, state: 'StateView') -> 'dict[str, float]'`

### `QuaternionKinematics`

`uniflight.dynamics.QuaternionKinematics`

Scalar-first quaternion q_BI with body angular rate expressed in B.

```python
QuaternionKinematics(self) -> None
```

Methods:

- `derivatives(self, state: 'StateView') -> 'dict[str, np.ndarray]'`

### `RigidBody6DOFDynamics`

`uniflight.dynamics.RigidBody6DOFDynamics`

Own position, velocity, and body angular-rate derivatives.

```python
RigidBody6DOFDynamics(self, mass_properties: 'MassPropertiesModel', gravity: 'object | None' = None, wrench_models: 'tuple[WrenchModel, ...]' = (), external_acceleration_models: 'tuple[object, ...]' = ()) -> None
```

Fields:

- `mass_properties: MassPropertiesModel`
- `gravity: object | None` = `None`
- `wrench_models: tuple[WrenchModel, ...]` = `()`
- `external_acceleration_models: tuple[object, ...]` = `()`

Methods:

- `derivatives(self, state: 'StateView') -> 'dict[str, np.ndarray]'`

### `TranslationalKinematics`

`uniflight.dynamics.TranslationalKinematics`

TranslationalKinematics(gravity: 'object | None' = None, acceleration_models: 'tuple[object, ...]' = ())

```python
TranslationalKinematics(self, gravity: 'object | None' = None, acceleration_models: 'tuple[object, ...]' = ()) -> None
```

Fields:

- `gravity: object | None` = `None`
- `acceleration_models: tuple[object, ...]` = `()`

Methods:

- `derivatives(self, state: 'StateView') -> 'dict[str, np.ndarray]'`

## `uniflight.integrators`

### `FixedStepRK4Config`

`uniflight.integrators.FixedStepRK4Config`

Configuration for deterministic campaign integration.

```python
FixedStepRK4Config(self, step: 'float' = 0.05, event_time_tolerance: 'float' = 1e-08, event_guard_tolerance: 'float' = 1e-10, max_event_iterations: 'int' = 50, save_every_step: 'bool' = False) -> None
```

Fields:

- `step: float` = `0.05`
- `event_time_tolerance: float` = `1e-08`
- `event_guard_tolerance: float` = `1e-10`
- `max_event_iterations: int` = `50`
- `save_every_step: bool` = `False`

### `FixedStepRK4Integrator`

`uniflight.integrators.FixedStepRK4Integrator`

Low-overhead deterministic RK4 integrator with hybrid-event detection.

```python
FixedStepRK4Integrator(self, config: 'FixedStepRK4Config | None' = None, state_projector: 'Callable[[np.ndarray], np.ndarray] | None' = None)
```

Methods:

- `solve_segment(self, rhs: 'Callable', t_span: 'tuple[float, float]', y0: 'np.ndarray', events: 'list[Event] | tuple[Event, ...]' = ()) -> 'FixedStepSegmentSolution'`

### `FixedStepSegmentSolution`

`uniflight.integrators.FixedStepSegmentSolution`

FixedStepSegmentSolution(success: 'bool', message: 'str', t: 'np.ndarray', y: 'np.ndarray', t_events: 'list[np.ndarray]', y_events: 'list[np.ndarray]', nfev: 'int')

```python
FixedStepSegmentSolution(self, success: 'bool', message: 'str', t: 'np.ndarray', y: 'np.ndarray', t_events: 'list[np.ndarray]', y_events: 'list[np.ndarray]', nfev: 'int') -> None
```

Fields:

- `success: bool`
- `message: str`
- `t: np.ndarray`
- `y: np.ndarray`
- `t_events: list[np.ndarray]`
- `y_events: list[np.ndarray]`
- `nfev: int`

### `ScipyIVPIntegrator`

`uniflight.integrators.ScipyIVPIntegrator`

Adaptive SciPy integration path used as the high-accuracy reference.

```python
ScipyIVPIntegrator(self, config: 'SolverConfig | None' = None)
```

Methods:

- `solve_segment(self, rhs: 'Callable', t_span: 'tuple[float, float]', y0: 'np.ndarray', events: 'list[Event] | tuple[Event, ...]' = ())`

### `SolverConfig`

`uniflight.integrators.SolverConfig`

SolverConfig(method: 'str' = 'DOP853', rtol: 'float' = 1e-10, atol: 'float | np.ndarray' = 1e-12, max_step: 'float' = inf, dense_output: 'bool' = True, event_time_tolerance: 'float' = 1e-10, event_guard_tolerance: 'float' = 1e-10)

```python
SolverConfig(self, method: 'str' = 'DOP853', rtol: 'float' = 1e-10, atol: 'float | np.ndarray' = 1e-12, max_step: 'float' = inf, dense_output: 'bool' = True, event_time_tolerance: 'float' = 1e-10, event_guard_tolerance: 'float' = 1e-10) -> None
```

Fields:

- `method: str` = `'DOP853'`
- `rtol: float` = `1e-10`
- `atol: float | np.ndarray` = `1e-12`
- `max_step: float` = `inf`
- `dense_output: bool` = `True`
- `event_time_tolerance: float` = `1e-10`
- `event_guard_tolerance: float` = `1e-10`

## `uniflight.simulation`

### `SimulationEngine`

`uniflight.simulation.SimulationEngine`

```python
SimulationEngine(self, rhs, integrator=None)
```

Methods:

- `run(self, t_span: 'tuple[float, float]', y0: 'np.ndarray', events: 'list[Event] | tuple[Event, ...]' = ()) -> 'SimulationResult'`

### `SimulationResult`

`uniflight.simulation.SimulationResult`

SimulationResult(times: 'np.ndarray', states: 'np.ndarray', events: 'tuple[EventOccurrence, ...]', terminated_by: 'str | None', success: 'bool', message: 'str')

```python
SimulationResult(self, times: 'np.ndarray', states: 'np.ndarray', events: 'tuple[EventOccurrence, ...]', terminated_by: 'str | None', success: 'bool', message: 'str') -> None
```

Fields:

- `times: np.ndarray`
- `states: np.ndarray`
- `events: tuple[EventOccurrence, ...]`
- `terminated_by: str | None`
- `success: bool`
- `message: str`

## `uniflight.events`

### `EventAction`

`uniflight.events.EventAction`

Create a collection of name/value pairs.

Members: `CONTINUE`, `TERMINATE`

### `Event`

`uniflight.events.Event`

Event(name: 'str', guard: 'Guard', direction: 'float' = 0.0, priority: 'int' = 0, action: 'EventAction' = <EventAction.CONTINUE: 1>, jump: 'JumpMap | None' = None)

```python
Event(self, name: 'str', guard: 'Guard', direction: 'float' = 0.0, priority: 'int' = 0, action: 'EventAction' = <EventAction.CONTINUE: 1>, jump: 'JumpMap | None' = None) -> None
```

Fields:

- `name: str`
- `guard: Guard`
- `direction: float` = `0.0`
- `priority: int` = `0`
- `action: EventAction` = `<EventAction.CONTINUE: 1>`
- `jump: JumpMap | None` = `None`

### `EventOccurrence`

`uniflight.events.EventOccurrence`

EventOccurrence(name: 'str', time: 'float', state_before: 'np.ndarray', state_after: 'np.ndarray', priority: 'int')

```python
EventOccurrence(self, name: 'str', time: 'float', state_before: 'np.ndarray', state_after: 'np.ndarray', priority: 'int') -> None
```

Fields:

- `name: str`
- `time: float`
- `state_before: np.ndarray`
- `state_after: np.ndarray`
- `priority: int`
