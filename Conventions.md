# Conventions

Version **1.0.2**.

## Numeric kernel

- All kernel values are coherent **SI**.
- `UnitDimension` is metadata only. It does not convert units at runtime.
- Packed state is a 1-D `float64` vector. There is no object graph on the integrator path.
- `StateSchema.layout_hash` identifies a layout. Do not mix packed vectors across schemas.

## Frames

| Token | Meaning |
| --- | --- |
| `I` | Inertial |
| `B` | Body |
| `I<-B` | Attitude quaternion rotating body vectors into inertial |
| `modal` / `B-modal` / `gear` | Subsystem-owned frames |

Quaternions are stored as `(w, x, y, z)` and must stay unit-length. Use `quat_normalize` after discrete jumps if you write your own maps.

## State ownership

Each `StateField` has an `owner` string (`kinematics`, `dynamics`, `mass`, `tps`, …). `DynamicsAssembler` is the single owner of the RHS: models contribute derivatives or wrenches; they do not write the packed vector themselves.

`continuity` is `CONTINUOUS` unless a field is only meaningful between events.

## Events

- A **guard** is `g(t, y) -> float`. A root is `g = 0`.
- `direction`: `-1` decreasing, `+1` increasing, `0` either.
- `priority`: higher runs first when several roots share a time.
- `EventAction.CONTINUE` records the root. `TERMINATE` stops the segment.
- A `jump` map may mutate state. Pure CONTINUE / no-jump roots do not restart into a zero-time loop.
- Simultaneous adaptive roots are collected, direction-checked, and applied in priority order.

## Missions

- `format_version` is `"1.0"` (MDL), not the package version.
- `MissionDocument.raw` is recursively immutable after compile/hash. Use `mutable_copy()` or `pointer_set` on a thawed copy.
- Plugin requirements are exact version pins.

## Non-claims

UniFlight does not claim flight-data correlation, flight heritage, mission certification, NASA endorsement, independent IV&V, or compliance with a particular agency software-assurance process. A NESC check-case comparison is an independent software/model benchmark, not flight validation.

## See also

- [[Home]]
- [[API-Index]]
- [[End-to-End]]
