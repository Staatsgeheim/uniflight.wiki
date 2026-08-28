# Limitations

Version **1.0.2**. Disclose these instead of implying unsupported fidelity. See also [[Conventions]].

## Built-in model order

- Built-in gravity is point-mass. Harmonics / third-body need an extension or a tabulated gravity model.
- Contact is compliant / penalty-style, not a complementarity DAE solver.
- Chemistry models are engineering corrections, not general finite-rate multi-temperature reacting flow.
- Flexible dynamics are modal, not FEM.
- Slosh is low-order, not CFD / free-surface.
- Engine dynamics are low-order, not turbomachinery / feed-system simulation.
- Terrain / body abstractions do not imply high-resolution shape or gravity fidelity unless you supply the data.
- Distributed HPC is an executor seam (`ExternalExecutorBackend`). Dask / Ray / Slurm are not bundled.
- Plugins are trusted in-process code and are not sandboxed.

## Validation boundary

Internal verification and NESC-style benchmark agreement do not establish mission flight validation, hardware qualification, operational safety, certification, or independent IV&V.

## See also

- [[Home]]
- [[API-Index]]
- [[End-to-End]]
