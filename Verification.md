# Verification

Tolerance policies, built-in formal cases, regression baselines, and CSV time-history comparison.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.verification`

### `ReferenceTimeHistory`

`uniflight.verification.ReferenceTimeHistory`

ReferenceTimeHistory(time: 'np.ndarray', channels: 'Mapping[str, np.ndarray]')

```python
ReferenceTimeHistory(self, time: 'np.ndarray', channels: 'Mapping[str, np.ndarray]') -> None
```

Fields:

- `time: np.ndarray`
- `channels: Mapping[str, np.ndarray]`

Methods:

- `from_csv(path: 'str | Path', *, time_column: 'str' = 'time', channels: 'Sequence[str] | None' = None) -> "'ReferenceTimeHistory'"`

### `RegressionBaseline`

`uniflight.verification.RegressionBaseline`

RegressionBaseline(baseline_id: 'str', values: 'Mapping[str, float]', tolerances: 'Mapping[str, TolerancePolicy]', provenance: 'Mapping[str, object]' = <factory>)

```python
RegressionBaseline(self, baseline_id: 'str', values: 'Mapping[str, float]', tolerances: 'Mapping[str, TolerancePolicy]', provenance: 'Mapping[str, object]' = <factory>) -> None
```

Fields:

- `baseline_id: str`
- `values: Mapping[str, float]`
- `tolerances: Mapping[str, TolerancePolicy]`
- `provenance: Mapping[str, object]` *(factory)*

Methods:

- `compare(self, actual: 'Mapping[str, float]') -> 'tuple[VerificationResult, ...]'`

### `TolerancePolicy`

`uniflight.verification.TolerancePolicy`

Explicit scalar tolerance policy used by verification comparisons.

```python
TolerancePolicy(self, absolute: 'float' = 0.0, relative: 'float' = 0.0, scale_floor: 'float' = 0.0) -> None
```

Fields:

- `absolute: float` = `0.0`
- `relative: float` = `0.0`
- `scale_floor: float` = `0.0`

Methods:

- `accepts(self, error: 'float', reference_scale: 'float') -> 'bool'`
- `allowed(self, reference_scale: 'float') -> 'float'`

### `VerificationReport`

`uniflight.verification.VerificationReport`

VerificationReport(results: 'tuple[VerificationResult, ...]', metadata: 'Mapping[str, object]' = <factory>)

```python
VerificationReport(self, results: 'tuple[VerificationResult, ...]', metadata: 'Mapping[str, object]' = <factory>) -> None
```

Fields:

- `results: tuple[VerificationResult, ...]`
- `metadata: Mapping[str, object]` *(factory)*

Methods:

- `failed` *(property)*
- `passed` *(property)*
- `skipped` *(property)*
- `success` *(property)*
- `to_dict(self) -> 'dict[str, object]'`
- `write_json(self, path: 'str | Path') -> 'Path'`
- `write_markdown(self, path: 'str | Path') -> 'Path'`

### `VerificationResult`

`uniflight.verification.VerificationResult`

VerificationResult(case_id: 'str', title: 'str', category: 'str', status: 'str', error: 'float | None' = None, tolerance: 'float | None' = None, reference: 'float | None' = None, actual: 'float | None' = None, details: 'Mapping[str, object]' = <factory>)

```python
VerificationResult(self, case_id: 'str', title: 'str', category: 'str', status: 'str', error: 'float | None' = None, tolerance: 'float | None' = None, reference: 'float | None' = None, actual: 'float | None' = None, details: 'Mapping[str, object]' = <factory>) -> None
```

Fields:

- `case_id: str`
- `title: str`
- `category: str`
- `status: str`
- `error: float | None` = `None`
- `tolerance: float | None` = `None`
- `reference: float | None` = `None`
- `actual: float | None` = `None`
- `details: Mapping[str, object]` *(factory)*

Methods:

- `passed` *(property)*
- `skipped` *(property)*
- `to_dict(self) -> 'dict[str, object]'`

### `compare_time_histories`

`uniflight.verification.compare_time_histories`

```python
compare_time_histories(reference: 'ReferenceTimeHistory', actual: 'ReferenceTimeHistory', *, channels: 'Sequence[str] | None' = None, tolerance: 'TolerancePolicy' = TolerancePolicy(absolute=1e-09, relative=1e-09, scale_floor=0.0)) -> 'tuple[VerificationResult, ...]'
```

### `observed_order`

`uniflight.verification.observed_order`

```python
observed_order(step_sizes: 'Sequence[float]', errors: 'Sequence[float]') -> 'float'
```

### `scalar_result`

`uniflight.verification.scalar_result`

```python
scalar_result(case_id: 'str', title: 'str', category: 'str', *, actual: 'float', reference: 'float', policy: 'TolerancePolicy', details: 'Mapping[str, object] | None' = None) -> 'VerificationResult'
```

## `uniflight.verification_cases`

### `case_adaptive_mms`

`uniflight.verification_cases.case_adaptive_mms`

```python
case_adaptive_mms() -> 'VerificationResult'
```

### `case_cross_integrator`

`uniflight.verification_cases.case_cross_integrator`

```python
case_cross_integrator() -> 'VerificationResult'
```

### `case_event_root`

`uniflight.verification_cases.case_event_root`

```python
case_event_root() -> 'VerificationResult'
```

### `case_frame_roundtrip`

`uniflight.verification_cases.case_frame_roundtrip`

```python
case_frame_roundtrip() -> 'VerificationResult'
```

### `case_gravity_jacobian`

`uniflight.verification_cases.case_gravity_jacobian`

```python
case_gravity_jacobian() -> 'VerificationResult'
```

### `case_kepler`

`uniflight.verification_cases.case_kepler`

```python
case_kepler() -> 'VerificationResult'
```

### `case_quaternion`

`uniflight.verification_cases.case_quaternion`

```python
case_quaternion() -> 'VerificationResult'
```

### `case_quaternion_longrun`

`uniflight.verification_cases.case_quaternion_longrun`

```python
case_quaternion_longrun() -> 'VerificationResult'
```

### `case_rk4_order`

`uniflight.verification_cases.case_rk4_order`

```python
case_rk4_order() -> 'VerificationResult'
```

### `case_separation`

`uniflight.verification_cases.case_separation`

```python
case_separation() -> 'VerificationResult'
```

### `case_symmetric_torque_free`

`uniflight.verification_cases.case_symmetric_torque_free`

```python
case_symmetric_torque_free() -> 'VerificationResult'
```

### `case_tsiolkovsky`

`uniflight.verification_cases.case_tsiolkovsky`

```python
case_tsiolkovsky() -> 'VerificationResult'
```

### `external_manifests`

`uniflight.verification_cases.external_manifests`

```python
external_manifests() -> 'tuple[VerificationResult, ...]'
```

### `run_builtin_verification`

`uniflight.verification_cases.run_builtin_verification`

```python
run_builtin_verification() -> 'VerificationReport'
```
