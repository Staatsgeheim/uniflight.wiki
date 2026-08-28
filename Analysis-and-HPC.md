# Analysis and HPC

Sweeps, mission Monte Carlo, Sobol, multistart optimization, process backends, and SQLite restart.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.analysis`

### `AnalysisCase`

`uniflight.analysis.AnalysisCase`

AnalysisCase(index: 'int', kind: 'str', overrides: 'Mapping[str, Any]', parameters: 'Mapping[str, Any]', case_id: 'str' = '')

```python
AnalysisCase(self, index: 'int', kind: 'str', overrides: 'Mapping[str, Any]', parameters: 'Mapping[str, Any]', case_id: 'str' = '') -> None
```

Fields:

- `index: int`
- `kind: str`
- `overrides: Mapping[str, Any]`
- `parameters: Mapping[str, Any]`
- `case_id: str` = `''`

### `CampaignExecution`

`uniflight.analysis.CampaignExecution`

CampaignExecution(campaign_id: 'str', kind: 'str', requested_cases: 'int', executed_cases: 'int', resumed_cases: 'int', failed_cases: 'int', elapsed_seconds: 'float', workers: 'int', store_path: 'str')

```python
CampaignExecution(self, campaign_id: 'str', kind: 'str', requested_cases: 'int', executed_cases: 'int', resumed_cases: 'int', failed_cases: 'int', elapsed_seconds: 'float', workers: 'int', store_path: 'str') -> None
```

Fields:

- `campaign_id: str`
- `kind: str`
- `requested_cases: int`
- `executed_cases: int`
- `resumed_cases: int`
- `failed_cases: int`
- `elapsed_seconds: float`
- `workers: int`
- `store_path: str`

### `MissionCampaignRunner`

`uniflight.analysis.MissionCampaignRunner`

Execute deterministic mission cases with checkpoint/restart.

```python
MissionCampaignRunner(self, mission_path: 'str | Path', *, backend: 'ExecutionBackend | None' = None, store: 'SQLiteResultStore | None' = None)
```

Methods:

- `run_cases(self, cases: 'Sequence[AnalysisCase]', *, campaign_id: 'str', kind: 'str', worker: 'Callable[[_MissionPayload], StoredCase]' = <function _run_mission_case at 0x0000025429526480>, progress: 'Callable[[int, int, StoredCase], None] | None' = None, metadata: 'Mapping[str, Any] | None' = None) -> 'CampaignExecution'`

### `MissionMonteCarlo`

`uniflight.analysis.MissionMonteCarlo`

```python
MissionMonteCarlo(self, variables: 'Sequence[MonteCarloVariable]', *, cases: 'int', seed: 'int' = 0, mission_seed_pointer: 'str | None' = None)
```

Methods:

- `cases(self) -> 'tuple[AnalysisCase, ...]'`

### `MonteCarloVariable`

`uniflight.analysis.MonteCarloVariable`

MonteCarloVariable(name: 'str', pointer: 'str', dispersion: 'Dispersion')

```python
MonteCarloVariable(self, name: 'str', pointer: 'str', dispersion: 'Dispersion') -> None
```

Fields:

- `name: str`
- `pointer: str`
- `dispersion: Dispersion`

### `OptimizationBatch`

`uniflight.analysis.OptimizationBatch`

Parallel multistart optimization using the mission H declaration.

```python
OptimizationBatch(self, starts: 'Sequence[OptimizationStart]')
```

Methods:

- `cases(self, document: 'MissionDocument') -> 'tuple[AnalysisCase, ...]'`

### `OptimizationStart`

`uniflight.analysis.OptimizationStart`

OptimizationStart(name: 'str', initial_values: 'Mapping[str, float]')

```python
OptimizationStart(self, name: 'str', initial_values: 'Mapping[str, float]') -> None
```

Fields:

- `name: str`
- `initial_values: Mapping[str, float]`

### `ParameterSweep`

`uniflight.analysis.ParameterSweep`

```python
ParameterSweep(self, variables: 'Sequence[SweepVariable]', *, mode: 'str' = 'cartesian')
```

Methods:

- `cases(self) -> 'tuple[AnalysisCase, ...]'`

### `SobolIndices`

`uniflight.analysis.SobolIndices`

SobolIndices(names: 'tuple[str, ...]', first_order: 'np.ndarray', total_order: 'np.ndarray', variance: 'float', base_samples: 'int')

```python
SobolIndices(self, names: 'tuple[str, ...]', first_order: 'np.ndarray', total_order: 'np.ndarray', variance: 'float', base_samples: 'int') -> None
```

Fields:

- `names: tuple[str, ...]`
- `first_order: np.ndarray`
- `total_order: np.ndarray`
- `variance: float`
- `base_samples: int`

Methods:

- `to_json_dict(self) -> 'Mapping[str, Any]'`

### `SobolSensitivity`

`uniflight.analysis.SobolSensitivity`

Saltelli A/B/A_Bi design with first/total-order estimators.

```python
SobolSensitivity(self, variables: 'Sequence[SobolVariable]', *, base_samples: 'int' = 128, seed: 'int' = 0)
```

Methods:

- `analyze(self, stored_cases: 'Sequence[StoredCase]', metric: 'str') -> 'SobolIndices'`
- `cases(self) -> 'tuple[AnalysisCase, ...]'`

### `SobolVariable`

`uniflight.analysis.SobolVariable`

SobolVariable(name: 'str', pointer: 'str', lower: 'float', upper: 'float')

```python
SobolVariable(self, name: 'str', pointer: 'str', lower: 'float', upper: 'float') -> None
```

Fields:

- `name: str`
- `pointer: str`
- `lower: float`
- `upper: float`

### `SweepVariable`

`uniflight.analysis.SweepVariable`

SweepVariable(name: 'str', pointer: 'str', values: 'tuple[float, ...]')

```python
SweepVariable(self, name: 'str', pointer: 'str', values: 'tuple[float, ...]') -> None
```

Fields:

- `name: str`
- `pointer: str`
- `values: tuple[float, ...]`

### `summarize_numeric_metrics`

`uniflight.analysis.summarize_numeric_metrics`

```python
summarize_numeric_metrics(cases: 'Sequence[StoredCase]') -> 'Mapping[str, Mapping[str, float]]'
```

## `uniflight.hpc`

### `ExecutionBackend`

`uniflight.hpc.ExecutionBackend`

Base class for protocol classes.

```python
ExecutionBackend(self, *args, **kwargs)
```

Methods:

- `map(self, function: 'Callable[[T], R]', items: 'Sequence[T]') -> 'Iterator[R]'`
- `workers` *(property)*

### `ExternalExecutorBackend`

`uniflight.hpc.ExternalExecutorBackend`

Adapter for any concurrent.futures-compatible executor.

```python
ExternalExecutorBackend(self, executor: 'Executor', workers: 'int | None' = None)
```

Methods:

- `map(self, function, items)`
- `workers` *(property)*

### `ProcessBackend`

`uniflight.hpc.ProcessBackend`

Portable spawn-based local multiprocessing backend.

```python
ProcessBackend(self, max_workers: 'int' = 0, reserve_cores: 'int' = 1, chunksize: 'int' = 1) -> None
```

Fields:

- `max_workers: int` = `0`
- `reserve_cores: int` = `1`
- `chunksize: int` = `1`

Methods:

- `map(self, function, items)`
- `workers` *(property)*

### `SerialBackend`

`uniflight.hpc.SerialBackend`

SerialBackend()

```python
SerialBackend(self) -> None
```

Methods:

- `map(self, function, items)`
- `workers` *(property)*

## `uniflight.result_store`

### `SQLiteResultStore`

`uniflight.result_store.SQLiteResultStore`

Transactional campaign/result store and restart checkpoint.

```python
SQLiteResultStore(self, path: 'str | Path')
```

Methods:

- `begin_campaign(self, campaign_id: 'str', kind: 'str', *, mission_sha256: 'str | None' = None, metadata: 'Mapping[str, Any] | None' = None) -> 'None'`
- `campaign_metadata(self, campaign_id: 'str') -> 'Mapping[str, Any]'`
- `cases(self, campaign_id: 'str') -> 'tuple[StoredCase, ...]'`
- `close(self) -> 'None'`
- `completed_case_ids(self, campaign_id: 'str') -> 'set[str]'`
- `export_json(self, campaign_id: 'str', path: 'str | Path') -> 'Path'`
- `summary(self, campaign_id: 'str') -> 'Mapping[str, Any]'`
- `write_case(self, campaign_id: 'str', case: 'StoredCase') -> 'None'`

### `StoredCase`

`uniflight.result_store.StoredCase`

StoredCase(case_id: 'str', index: 'int', kind: 'str', status: 'str', parameters: 'Mapping[str, Any]', metrics: 'Mapping[str, Any]', error: 'str | None', elapsed_seconds: 'float | None')

```python
StoredCase(self, case_id: 'str', index: 'int', kind: 'str', status: 'str', parameters: 'Mapping[str, Any]', metrics: 'Mapping[str, Any]', error: 'str | None', elapsed_seconds: 'float | None') -> None
```

Fields:

- `case_id: str`
- `index: int`
- `kind: str`
- `status: str`
- `parameters: Mapping[str, Any]`
- `metrics: Mapping[str, Any]`
- `error: str | None`
- `elapsed_seconds: float | None`
