# CLI

Version **1.0.2**. Installed by `pip install uniflight`.

## `uniflight-mission`

Declarative Mission Definition Language runner.

```text
uniflight-mission validate   MISSION
uniflight-mission inspect    MISSION
uniflight-mission run        MISSION [--output PATH]
uniflight-mission optimize   MISSION [--output PATH]
uniflight-mission sample     MISSION [--cases N] [--seed N] [--output PATH]
uniflight-mission schema     [--output PATH]
uniflight-mission plugins
uniflight-mission capabilities MISSION
```

| Command | What it does | Exit |
| --- | --- | --- |
| `validate` | Parse, resolve references, compile | `0` if valid |
| `inspect` | JSON summary of the compiled mission | `0` |
| `run` | Execute the compiled universe | `0` success, `2` failed run |
| `optimize` | Run the mission `optimization` block | `0` success, `3` failed opt |
| `sample` | Draw declared dispersions without flying | `0` |
| `schema` | Emit Draft 2020-12 MDL JSON Schema | `0` |
| `plugins` | List installed entry points (no import) | `0` |
| `capabilities` | Core vs plugin capability ownership | `0` |

Python surface: `uniflight.mission_cli.main(argv=None) -> int`.

## `uniflight-analysis`

Campaign execution over a compiled mission.

```text
uniflight-analysis sweep      MISSION ANALYSIS_ID [--backend serial|process] [--workers N] [--chunksize N] [--store SQLITE]
uniflight-analysis monte-carlo MISSION ANALYSIS_ID [same exec flags]
uniflight-analysis sobol      MISSION ANALYSIS_ID [same exec flags]
uniflight-analysis optimize   MISSION ANALYSIS_ID [same exec flags]
```

Defaults for backend, workers, chunksize, and store come from the mission `analysis.execution` block when flags are omitted.

Python surface: `uniflight.analysis_cli.main(argv=None) -> int`.

## `uniflight-verify`

```text
uniflight-verify run [--output JSON] [--markdown MD]
uniflight-verify compare-csv REFERENCE ACTUAL [--time-column time] [--channels ...]
                 [--abs-tol 1e-9] [--rel-tol 1e-9] [--scale-floor 0] [--output JSON]
```

`run` executes the built-in formal suite. Two NASA/NESC external manifests stay **skipped** until you supply reference files. They are not counted as passes.

Python surface: `uniflight.verify_cli.main(argv=None) -> int`.

## See also

- [[Home]]
- [[API-Index]]
- [[End-to-End]]
