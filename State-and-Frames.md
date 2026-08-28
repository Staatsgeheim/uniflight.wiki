# State and frames

Packed state, SI metadata, and the inertial/body frame graph. Every vehicle RHS consumes a `StateSchema` layout hash and a packed `float64` vector.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.state`

### `StateField`

`uniflight.state.StateField`

StateField(key: 'str', shape: 'tuple[int, ...]', unit: 'UnitDimension', frame: 'str | None' = None, owner: 'str' = 'core', continuity: 'str' = 'CONTINUOUS')

```python
StateField(self, key: 'str', shape: 'tuple[int, ...]', unit: 'UnitDimension', frame: 'str | None' = None, owner: 'str' = 'core', continuity: 'str' = 'CONTINUOUS') -> None
```

Fields:

- `key: str`
- `shape: tuple[int, ...]`
- `unit: UnitDimension`
- `frame: str | None` = `None`
- `owner: str` = `'core'`
- `continuity: str` = `'CONTINUOUS'`

Methods:

- `size` *(property)*

### `StateSchema`

`uniflight.state.StateSchema`

```python
StateSchema(self, fields: 'tuple[StateField, ...] | list[StateField]')
```

Methods:

- `field(self, key: 'str') -> 'StateField'`
- `pack(self, values: 'Mapping[str, object]') -> 'np.ndarray'`
- `sl(self, key: 'str') -> 'slice'`
- `unpack(self, packed: 'np.ndarray') -> 'dict[str, object]'`

### `StateView`

`uniflight.state.StateView`

```python
StateView(self, time: 'float', packed: 'np.ndarray', schema: 'StateSchema')
```

Methods:

- `get(self, key: 'str')`
- `packed` *(property)*

### `augment_engineering_schema`

`uniflight.state.augment_engineering_schema`

Append Milestone-J subsystem states to any existing vehicle schema.

```python
augment_engineering_schema(base_schema: 'StateSchema', *, flex_modes: 'int' = 0, slosh_modes: 'int' = 0, gear_legs: 'int' = 0, engine_dynamics: 'bool' = True, second_order_gimbals: 'bool' = True) -> 'StateSchema'
```

### `core_3dof_schema`

`uniflight.state.core_3dof_schema`

```python
core_3dof_schema() -> 'StateSchema'
```

### `core_6dof_schema`

`uniflight.state.core_6dof_schema`

```python
core_6dof_schema() -> 'StateSchema'
```

### `edl_6dof_schema`

`uniflight.state.edl_6dof_schema`

Milestone-E 6-DOF entry/descent/landing state.

```python
edl_6dof_schema() -> 'StateSchema'
```

### `engineering_6dof_schema`

`uniflight.state.engineering_6dof_schema`

Convenience Milestone-J engineering schema built on the 6-DOF core.

```python
engineering_6dof_schema(*, flex_modes: 'int' = 2, slosh_modes: 'int' = 2, gear_legs: 'int' = 3) -> 'StateSchema'
```

### `entry_6dof_schema`

`uniflight.state.entry_6dof_schema`

Milestone-D 6-DOF entry state with a minimal thermal/TPS extension.

```python
entry_6dof_schema() -> 'StateSchema'
```

### `gnc_edl_6dof_schema`

`uniflight.state.gnc_edl_6dof_schema`

Milestone-F EDL truth state with bounded actuator states.

```python
gnc_edl_6dof_schema() -> 'StateSchema'
```

## `uniflight.frames`

### `FrameGraph`

`uniflight.frames.FrameGraph`

```python
FrameGraph(self)
```

Methods:

- `add_transform(self, source: 'str', target: 'str', provider: 'Transform | TransformProvider') -> 'None'`
- `transform(self, source: 'str', target: 'str', time: 'float') -> 'Transform'`

### `Transform`

`uniflight.frames.Transform`

Rigid transform mapping coordinates from source frame to target frame.

```python
Transform(self, rotation: 'np.ndarray', translation: 'np.ndarray', angular_velocity: 'np.ndarray') -> None
```

Fields:

- `rotation: np.ndarray`
- `translation: np.ndarray`
- `angular_velocity: np.ndarray`

Methods:

- `identity() -> "'Transform'"`
- `inverse(self) -> "'Transform'"`
- `point(self, p: 'Vec') -> 'Vec'`
- `tensor(self, T: 'np.ndarray') -> 'np.ndarray'`
- `then(self, next_tf: "'Transform'") -> "'Transform'"` — Compose source->mid (self) then mid->target (next_tf).
- `vector(self, v: 'Vec') -> 'Vec'`

### `body_to_inertial_matrix`

`uniflight.frames.body_to_inertial_matrix`

Return R_IB, mapping body-frame components into inertial components.

```python
body_to_inertial_matrix(attitude: 'Vec') -> 'np.ndarray'
```

### `inertial_to_body_matrix`

`uniflight.frames.inertial_to_body_matrix`

Return R_BI, mapping inertial-frame components into body components.

```python
inertial_to_body_matrix(attitude: 'Vec') -> 'np.ndarray'
```

### `matrix_to_quat`

`uniflight.frames.matrix_to_quat`

```python
matrix_to_quat(R: 'np.ndarray') -> 'Vec'
```

### `quat_conjugate`

`uniflight.frames.quat_conjugate`

```python
quat_conjugate(q: 'Vec') -> 'Vec'
```

### `quat_multiply`

`uniflight.frames.quat_multiply`

```python
quat_multiply(a: 'Vec', b: 'Vec') -> 'Vec'
```

### `quat_normalize`

`uniflight.frames.quat_normalize`

```python
quat_normalize(q: 'Vec') -> 'Vec'
```

### `quat_to_matrix`

`uniflight.frames.quat_to_matrix`

```python
quat_to_matrix(q: 'Vec') -> 'np.ndarray'
```

### `rotate_body_to_inertial`

`uniflight.frames.rotate_body_to_inertial`

```python
rotate_body_to_inertial(attitude: 'Vec', vector_b: 'Vec') -> 'Vec'
```

### `rotate_inertial_to_body`

`uniflight.frames.rotate_inertial_to_body`

```python
rotate_inertial_to_body(attitude: 'Vec', vector_i: 'Vec') -> 'Vec'
```

## `uniflight.units`

### `UnitDimension`

`uniflight.units.UnitDimension`

Human-readable SI metadata. Numeric kernel values are always coherent SI.

```python
UnitDimension(self, symbol: 'str', si_unit: 'str') -> None
```

Fields:

- `symbol: str`
- `si_unit: str`

## `uniflight.invariants`

### `quaternion_norm_error`

`uniflight.invariants.quaternion_norm_error`

```python
quaternion_norm_error(q: 'np.ndarray') -> 'float'
```

### `specific_angular_momentum`

`uniflight.invariants.specific_angular_momentum`

```python
specific_angular_momentum(position: 'np.ndarray', velocity: 'np.ndarray') -> 'np.ndarray'
```

### `specific_energy`

`uniflight.invariants.specific_energy`

```python
specific_energy(mu: 'float', position: 'np.ndarray', velocity: 'np.ndarray') -> 'float'
```
