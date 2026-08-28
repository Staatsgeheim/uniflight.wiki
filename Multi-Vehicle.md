# Multi-vehicle and DOF

Event-synchronized universe, 3-DOF ↔ 6-DOF promotion/demotion, and rigid two-body separation.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.dof`

### `DOFTransition`

`uniflight.dof.DOFTransition`

Declarative state/schema transition used by universe event handlers.

```python
DOFTransition(self, target_schema: 'StateSchema', defaults: 'Mapping[str, object] | None' = None) -> None
```

Fields:

- `target_schema: StateSchema`
- `defaults: Mapping[str, object] | None` = `None`

Methods:

- `apply(self, source_schema: 'StateSchema', source_state: 'np.ndarray') -> 'np.ndarray'`

### `demote_6dof_to_3dof`

`uniflight.dof.demote_6dof_to_3dof`

Project a 6-DOF state onto translational position/velocity/mass.

```python
demote_6dof_to_3dof(state_6dof: 'np.ndarray', *, source_schema: 'StateSchema | None' = None, target_schema: 'StateSchema | None' = None) -> 'np.ndarray'
```

### `map_state_fields`

`uniflight.dof.map_state_fields`

Map common named fields between schemas and fill new fields explicitly.

```python
map_state_fields(source_schema: 'StateSchema', target_schema: 'StateSchema', source_state: 'np.ndarray', *, defaults: 'Mapping[str, object] | None' = None) -> 'np.ndarray'
```

### `promote_3dof_to_6dof`

`uniflight.dof.promote_3dof_to_6dof`

Lift a 3-DOF state into 6-DOF with an explicit attitude/rate policy.

```python
promote_3dof_to_6dof(state_3dof: 'np.ndarray', *, attitude: 'np.ndarray | None' = None, angular_rate_b: 'np.ndarray | None' = None, source_schema: 'StateSchema | None' = None, target_schema: 'StateSchema | None' = None, up_hint_i: 'np.ndarray | None' = None) -> 'np.ndarray'
```

## `uniflight.universe`

### `MultiVehicleUniverseEngine`

`uniflight.universe.MultiVehicleUniverseEngine`

Event-synchronized concurrent propagation of heterogeneous vehicles.

```python
MultiVehicleUniverseEngine(self, default_integrator: 'object | None' = None, event_time_tolerance: 'float' = 1e-09)
```

Methods:

- `run(self, t_span: 'tuple[float, float]', vehicles: 'tuple[VehicleSpec, ...] | list[VehicleSpec]', *, max_global_events: 'int' = 1000) -> 'UniverseResult'`

### `UniverseEventContext`

`uniflight.universe.UniverseEventContext`

UniverseEventContext(time: 'float', vehicle_id: 'str', event_name: 'str', snapshots: 'Mapping[str, VehicleSnapshot]')

```python
UniverseEventContext(self, time: 'float', vehicle_id: 'str', event_name: 'str', snapshots: 'Mapping[str, VehicleSnapshot]') -> None
```

Fields:

- `time: float`
- `vehicle_id: str`
- `event_name: str`
- `snapshots: Mapping[str, VehicleSnapshot]`

Methods:

- `source` *(property)*

### `UniverseEventOccurrence`

`uniflight.universe.UniverseEventOccurrence`

UniverseEventOccurrence(time: 'float', vehicle_id: 'str', event_name: 'str', priority: 'int', mutation_note: 'str', active_vehicle_ids_after: 'tuple[str, ...]')

```python
UniverseEventOccurrence(self, time: 'float', vehicle_id: 'str', event_name: 'str', priority: 'int', mutation_note: 'str', active_vehicle_ids_after: 'tuple[str, ...]') -> None
```

Fields:

- `time: float`
- `vehicle_id: str`
- `event_name: str`
- `priority: int`
- `mutation_note: str`
- `active_vehicle_ids_after: tuple[str, ...]`

### `UniverseMutation`

`uniflight.universe.UniverseMutation`

Atomic topology/configuration change returned by an event handler.

```python
UniverseMutation(self, remove: 'tuple[str, ...]' = (), upsert: 'tuple[VehicleSpec, ...]' = (), note: 'str' = '') -> None
```

Fields:

- `remove: tuple[str, ...]` = `()`
- `upsert: tuple[VehicleSpec, ...]` = `()`
- `note: str` = `''`

### `UniverseResult`

`uniflight.universe.UniverseResult`

UniverseResult(start_time: 'float', end_time: 'float', segments: 'Mapping[str, tuple[VehicleTrajectorySegment, ...]]', events: 'tuple[UniverseEventOccurrence, ...]', final_vehicles: 'Mapping[str, VehicleSnapshot]', success: 'bool', message: 'str')

```python
UniverseResult(self, start_time: 'float', end_time: 'float', segments: 'Mapping[str, tuple[VehicleTrajectorySegment, ...]]', events: 'tuple[UniverseEventOccurrence, ...]', final_vehicles: 'Mapping[str, VehicleSnapshot]', success: 'bool', message: 'str') -> None
```

Fields:

- `start_time: float`
- `end_time: float`
- `segments: Mapping[str, tuple[VehicleTrajectorySegment, ...]]`
- `events: tuple[UniverseEventOccurrence, ...]`
- `final_vehicles: Mapping[str, VehicleSnapshot]`
- `success: bool`
- `message: str`

### `VehicleEvent`

`uniflight.universe.VehicleEvent`

Vehicle-local guard whose handler may mutate the global universe.

```python
VehicleEvent(self, name: 'str', guard: 'Callable[[float, np.ndarray], float]', direction: 'float' = 0.0, priority: 'int' = 0, handler: 'UniverseHandler | None' = None, one_shot: 'bool' = True) -> None
```

Fields:

- `name: str`
- `guard: Callable[[float, np.ndarray], float]`
- `direction: float` = `0.0`
- `priority: int` = `0`
- `handler: UniverseHandler | None` = `None`
- `one_shot: bool` = `True`

Methods:

- `as_kernel_event(self) -> 'Event'`

### `VehicleSnapshot`

`uniflight.universe.VehicleSnapshot`

VehicleSnapshot(vehicle_id: 'str', schema: 'StateSchema', state: 'np.ndarray', mode: 'str', dof: 'int | None', model_context: 'Mapping[str, Any]')

```python
VehicleSnapshot(self, vehicle_id: 'str', schema: 'StateSchema', state: 'np.ndarray', mode: 'str', dof: 'int | None', model_context: 'Mapping[str, Any]') -> None
```

Fields:

- `vehicle_id: str`
- `schema: StateSchema`
- `state: np.ndarray`
- `mode: str`
- `dof: int | None`
- `model_context: Mapping[str, Any]`

### `VehicleSpec`

`uniflight.universe.VehicleSpec`

Complete runtime definition for one independently propagated vehicle.

```python
VehicleSpec(self, vehicle_id: 'str', schema: 'StateSchema', initial_state: 'np.ndarray', rhs: 'Callable[[float, np.ndarray], np.ndarray]', events: 'tuple[VehicleEvent, ...]' = (), integrator: 'object | None' = None, mode: 'str' = 'default', dof: 'int | None' = None, model_context: 'Mapping[str, Any]' = <factory>) -> None
```

Fields:

- `vehicle_id: str`
- `schema: StateSchema`
- `initial_state: np.ndarray`
- `rhs: Callable[[float, np.ndarray], np.ndarray]`
- `events: tuple[VehicleEvent, ...]` = `()`
- `integrator: object | None` = `None`
- `mode: str` = `'default'`
- `dof: int | None` = `None`
- `model_context: Mapping[str, Any]` *(factory)*

### `VehicleTrajectorySegment`

`uniflight.universe.VehicleTrajectorySegment`

VehicleTrajectorySegment(vehicle_id: 'str', mode: 'str', dof: 'int | None', schema: 'StateSchema', start_time: 'float', end_time: 'float', times: 'np.ndarray', states: 'np.ndarray')

```python
VehicleTrajectorySegment(self, vehicle_id: 'str', mode: 'str', dof: 'int | None', schema: 'StateSchema', start_time: 'float', end_time: 'float', times: 'np.ndarray', states: 'np.ndarray') -> None
```

Fields:

- `vehicle_id: str`
- `mode: str`
- `dof: int | None`
- `schema: StateSchema`
- `start_time: float`
- `end_time: float`
- `times: np.ndarray`
- `states: np.ndarray`

## `uniflight.multibody`

### `DOFSwitchHandler`

`uniflight.multibody.DOFSwitchHandler`

Replace one active vehicle with another schema/dynamics configuration.

```python
DOFSwitchHandler(self, target: 'VehicleConfiguration', defaults: 'Mapping[str, object] | None' = None, state_mapper: 'Callable[[StateSchema, StateSchema, np.ndarray], np.ndarray] | None' = None, note: 'str' = 'DOF/configuration transition') -> None
```

Fields:

- `target: VehicleConfiguration`
- `defaults: Mapping[str, object] | None` = `None`
- `state_mapper: Callable[[StateSchema, StateSchema, np.ndarray], np.ndarray] | None` = `None`
- `note: str` = `'DOF/configuration transition'`

Methods:

- `__call__(self, context: 'UniverseEventContext') -> 'UniverseMutation'` — Call self as a function.

### `RigidChildTemplate`

`uniflight.multibody.RigidChildTemplate`

Configuration and state defaults for a daughter body after separation.

```python
RigidChildTemplate(self, vehicle_id: 'str', configuration: 'VehicleConfiguration', extra_state_defaults: 'Mapping[str, object]' = <factory>) -> None
```

Fields:

- `vehicle_id: str`
- `configuration: VehicleConfiguration`
- `extra_state_defaults: Mapping[str, object]` *(factory)*

Methods:

- `build_state(self, body: 'RigidSeparatedBodyState') -> 'np.ndarray'`

### `RigidSeparationHandler`

`uniflight.multibody.RigidSeparationHandler`

Universe event handler for momentum-consistent two-body 6-DOF staging.

```python
RigidSeparationHandler(self, retained: 'RigidChildTemplate', detached: 'RigidChildTemplate', retained_mass: 'float', detached_mass: 'float', retained_offset_b: 'np.ndarray', detached_offset_b: 'np.ndarray', parent_inertia_b: 'np.ndarray', retained_inertia_b: 'np.ndarray', detached_inertia_b: 'np.ndarray', relative_separation_velocity_i: 'np.ndarray' = <factory>, conserve_angular_momentum: 'bool' = True, note: 'str' = 'rigid two-body separation') -> None
```

Fields:

- `retained: RigidChildTemplate`
- `detached: RigidChildTemplate`
- `retained_mass: float`
- `detached_mass: float`
- `retained_offset_b: np.ndarray`
- `detached_offset_b: np.ndarray`
- `parent_inertia_b: np.ndarray`
- `retained_inertia_b: np.ndarray`
- `detached_inertia_b: np.ndarray`
- `relative_separation_velocity_i: np.ndarray` *(factory)*
- `conserve_angular_momentum: bool` = `True`
- `note: str` = `'rigid two-body separation'`

Methods:

- `__call__(self, context: 'UniverseEventContext') -> 'UniverseMutation'` — Call self as a function.

### `VehicleConfiguration`

`uniflight.multibody.VehicleConfiguration`

Reusable definition of a vehicle mode independent of its current state.

```python
VehicleConfiguration(self, schema: 'StateSchema', rhs: 'Callable[[float, np.ndarray], np.ndarray]', events: 'tuple[VehicleEvent, ...]' = (), integrator: 'object | None' = None, mode: 'str' = 'default', dof: 'int | None' = None, model_context: 'Mapping[str, Any]' = <factory>) -> None
```

Fields:

- `schema: StateSchema`
- `rhs: Callable[[float, np.ndarray], np.ndarray]`
- `events: tuple[VehicleEvent, ...]` = `()`
- `integrator: object | None` = `None`
- `mode: str` = `'default'`
- `dof: int | None` = `None`
- `model_context: Mapping[str, Any]` *(factory)*

Methods:

- `instantiate(self, vehicle_id: 'str', state: 'np.ndarray') -> 'VehicleSpec'`

## `uniflight.separation`

### `JettisonJump`

`uniflight.separation.JettisonJump`

Hybrid jump map removing a fixed mass and optionally resetting fields.

```python
JettisonJump(self, schema: 'StateSchema', jettison_mass: 'float', reset_fields: 'dict[str, float | np.ndarray] | None' = None, minimum_remaining_mass: 'float' = 0.0) -> None
```

Fields:

- `schema: StateSchema`
- `jettison_mass: float`
- `reset_fields: dict[str, float | np.ndarray] | None` = `None`
- `minimum_remaining_mass: float` = `0.0`

Methods:

- `__call__(self, time: 'float', packed: 'np.ndarray') -> 'np.ndarray'` — Call self as a function.

### `RigidSeparatedBodyState`

`uniflight.separation.RigidSeparatedBodyState`

RigidSeparatedBodyState(mass: 'float', position_i: 'np.ndarray', velocity_i: 'np.ndarray', attitude_bi: 'np.ndarray', angular_rate_b: 'np.ndarray', inertia_b: 'np.ndarray')

```python
RigidSeparatedBodyState(self, mass: 'float', position_i: 'np.ndarray', velocity_i: 'np.ndarray', attitude_bi: 'np.ndarray', angular_rate_b: 'np.ndarray', inertia_b: 'np.ndarray') -> None
```

Fields:

- `mass: float`
- `position_i: np.ndarray`
- `velocity_i: np.ndarray`
- `attitude_bi: np.ndarray`
- `angular_rate_b: np.ndarray`
- `inertia_b: np.ndarray`

### `RigidTwoBodySeparationResult`

`uniflight.separation.RigidTwoBodySeparationResult`

RigidTwoBodySeparationResult(retained: 'RigidSeparatedBodyState', detached: 'RigidSeparatedBodyState', linear_momentum_error_i: 'np.ndarray', angular_momentum_error_i: 'np.ndarray', parent_com_error_b: 'np.ndarray', composite_inertia_error_b: 'np.ndarray')

```python
RigidTwoBodySeparationResult(self, retained: 'RigidSeparatedBodyState', detached: 'RigidSeparatedBodyState', linear_momentum_error_i: 'np.ndarray', angular_momentum_error_i: 'np.ndarray', parent_com_error_b: 'np.ndarray', composite_inertia_error_b: 'np.ndarray') -> None
```

Fields:

- `retained: RigidSeparatedBodyState`
- `detached: RigidSeparatedBodyState`
- `linear_momentum_error_i: np.ndarray`
- `angular_momentum_error_i: np.ndarray`
- `parent_com_error_b: np.ndarray`
- `composite_inertia_error_b: np.ndarray`

### `SeparatedBodyState`

`uniflight.separation.SeparatedBodyState`

SeparatedBodyState(mass: 'float', position_i: 'np.ndarray', velocity_i: 'np.ndarray')

```python
SeparatedBodyState(self, mass: 'float', position_i: 'np.ndarray', velocity_i: 'np.ndarray') -> None
```

Fields:

- `mass: float`
- `position_i: np.ndarray`
- `velocity_i: np.ndarray`

### `TwoBodySeparationResult`

`uniflight.separation.TwoBodySeparationResult`

TwoBodySeparationResult(retained: 'SeparatedBodyState', detached: 'SeparatedBodyState', relative_velocity_i: 'np.ndarray', momentum_error_i: 'np.ndarray')

```python
TwoBodySeparationResult(self, retained: 'SeparatedBodyState', detached: 'SeparatedBodyState', relative_velocity_i: 'np.ndarray', momentum_error_i: 'np.ndarray') -> None
```

Fields:

- `retained: SeparatedBodyState`
- `detached: SeparatedBodyState`
- `relative_velocity_i: np.ndarray`
- `momentum_error_i: np.ndarray`

### `separate_two_body`

`uniflight.separation.separate_two_body`

Split a parent into two co-located daughter bodies conserving momentum.

```python
separate_two_body(parent_mass: 'float', parent_position_i: 'np.ndarray', parent_velocity_i: 'np.ndarray', retained_mass: 'float', detached_mass: 'float', relative_separation_velocity_i: 'np.ndarray | None' = None) -> 'TwoBodySeparationResult'
```

### `separate_two_rigid_bodies`

`uniflight.separation.separate_two_rigid_bodies`

Split a rigid parent into two daughter rigid bodies.

```python
separate_two_rigid_bodies(*, parent_mass: 'float', parent_position_i: 'np.ndarray', parent_velocity_i: 'np.ndarray', parent_attitude_bi: 'np.ndarray', parent_angular_rate_b: 'np.ndarray', parent_inertia_b: 'np.ndarray', retained_mass: 'float', detached_mass: 'float', retained_offset_b: 'np.ndarray', detached_offset_b: 'np.ndarray', retained_inertia_b: 'np.ndarray', detached_inertia_b: 'np.ndarray', relative_separation_velocity_i: 'np.ndarray | None' = None, conserve_angular_momentum: 'bool' = True) -> 'RigidTwoBodySeparationResult'
```
