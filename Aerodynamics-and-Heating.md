# Aerodynamics and heating

Continuum, Newtonian hypersonic, and free-molecular aero; chemistry corrections; Sutton–Graves / radiative heating; lumped ablating TPS.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.flow`

### `BodyFlowState`

`uniflight.flow.BodyFlowState`

Canonical 6-DOF aerodynamic flow state.

```python
BodyFlowState(self, base: 'FlowState', relative_velocity_b: 'np.ndarray', alpha: 'float', beta: 'float', rotation_bw: 'np.ndarray') -> None
```

Fields:

- `base: FlowState`
- `relative_velocity_b: np.ndarray`
- `alpha: float`
- `beta: float`
- `rotation_bw: np.ndarray`

Methods:

- `dynamic_pressure` *(property)*
- `knudsen` *(property)*
- `mach` *(property)*
- `relative_velocity_i` *(property)*
- `reynolds` *(property)*
- `speed` *(property)*

### `FlowState`

`uniflight.flow.FlowState`

FlowState(relative_velocity_i: 'np.ndarray', speed: 'float', dynamic_pressure: 'float', mach: 'float', reynolds: 'float', knudsen: 'float')

```python
FlowState(self, relative_velocity_i: 'np.ndarray', speed: 'float', dynamic_pressure: 'float', mach: 'float', reynolds: 'float', knudsen: 'float') -> None
```

Fields:

- `relative_velocity_i: np.ndarray`
- `speed: float`
- `dynamic_pressure: float`
- `mach: float`
- `reynolds: float`
- `knudsen: float`

### `compute_body_flow_state`

`uniflight.flow.compute_body_flow_state`

```python
compute_body_flow_state(velocity_i: 'np.ndarray', attitude_b_to_i: 'np.ndarray', env: 'EnvironmentSample', reference_length: 'float') -> 'BodyFlowState'
```

### `compute_flow_state`

`uniflight.flow.compute_flow_state`

```python
compute_flow_state(velocity_i: 'np.ndarray', env: 'EnvironmentSample', reference_length: 'float') -> 'FlowState'
```

### `wind_to_body_matrix`

`uniflight.flow.wind_to_body_matrix`

Return R_BW for the declared aerospace alpha/beta convention.

```python
wind_to_body_matrix(alpha: 'float', beta: 'float') -> 'np.ndarray'
```

## `uniflight.wrenches`

### `Wrench`

`uniflight.wrenches.Wrench`

Force/moment contribution for one rigid vehicle.

```python
Wrench(self, force_i: 'np.ndarray', moment_b: 'np.ndarray', source: 'str' = 'unnamed') -> None
```

Fields:

- `force_i: np.ndarray`
- `moment_b: np.ndarray`
- `source: str` = `'unnamed'`

Methods:

- `zero(source: 'str' = 'zero') -> "'Wrench'"`

### `WrenchModel`

`uniflight.wrenches.WrenchModel`

Base class for protocol classes.

```python
WrenchModel(self, *args, **kwargs)
```

Methods:

- `wrench(self, state: 'StateView') -> 'Wrench'`

## `uniflight.aerodynamics`

### `Aero6DOFEvaluation`

`uniflight.aerodynamics.Aero6DOFEvaluation`

Aero6DOFEvaluation(environment: 'EnvironmentSample', flow: 'BodyFlowState', geometry: 'GeometryEvaluation', coefficients: 'AeroCoefficients', force_w: 'np.ndarray', force_b: 'np.ndarray', force_i: 'np.ndarray', coefficient_moment_b: 'np.ndarray', moment_b_about_cg: 'np.ndarray')

```python
Aero6DOFEvaluation(self, environment: 'EnvironmentSample', flow: 'BodyFlowState', geometry: 'GeometryEvaluation', coefficients: 'AeroCoefficients', force_w: 'np.ndarray', force_b: 'np.ndarray', force_i: 'np.ndarray', coefficient_moment_b: 'np.ndarray', moment_b_about_cg: 'np.ndarray') -> None
```

Fields:

- `environment: EnvironmentSample`
- `flow: BodyFlowState`
- `geometry: GeometryEvaluation`
- `coefficients: AeroCoefficients`
- `force_w: np.ndarray`
- `force_b: np.ndarray`
- `force_i: np.ndarray`
- `coefficient_moment_b: np.ndarray`
- `moment_b_about_cg: np.ndarray`

### `AeroCoefficientModel6DOF`

`uniflight.aerodynamics.AeroCoefficientModel6DOF`

Base class for protocol classes.

```python
AeroCoefficientModel6DOF(self, *args, **kwargs)
```

Methods:

- `__call__(self, flow: 'BodyFlowState') -> 'AeroCoefficients'` — Call self as a function.

### `AeroCoefficients`

`uniflight.aerodynamics.AeroCoefficients`

Wind-axis force coefficients and body-axis moment coefficients.

```python
AeroCoefficients(self, cd: 'float', cl: 'float' = 0.0, cy: 'float' = 0.0, c_roll: 'float' = 0.0, c_pitch: 'float' = 0.0, c_yaw: 'float' = 0.0) -> None
```

Fields:

- `cd: float`
- `cl: float` = `0.0`
- `cy: float` = `0.0`
- `c_roll: float` = `0.0`
- `c_pitch: float` = `0.0`
- `c_yaw: float` = `0.0`

### `AeroEvaluation`

`uniflight.aerodynamics.AeroEvaluation`

AeroEvaluation(environment: 'EnvironmentSample', flow: 'FlowState', cd: 'float', force_i: 'np.ndarray')

```python
AeroEvaluation(self, environment: 'EnvironmentSample', flow: 'FlowState', cd: 'float', force_i: 'np.ndarray') -> None
```

Fields:

- `environment: EnvironmentSample`
- `flow: FlowState`
- `cd: float`
- `force_i: np.ndarray`

### `ConstantAeroCoefficients`

`uniflight.aerodynamics.ConstantAeroCoefficients`

ConstantAeroCoefficients(coefficients: 'AeroCoefficients')

```python
ConstantAeroCoefficients(self, coefficients: 'AeroCoefficients') -> None
```

Fields:

- `coefficients: AeroCoefficients`

Methods:

- `__call__(self, flow: 'BodyFlowState') -> 'AeroCoefficients'` — Call self as a function.

### `ConstantDragCoefficient`

`uniflight.aerodynamics.ConstantDragCoefficient`

ConstantDragCoefficient(cd: 'float')

```python
ConstantDragCoefficient(self, cd: 'float') -> None
```

Fields:

- `cd: float`

Methods:

- `__call__(self, flow: 'FlowState') -> 'float'` — Call self as a function.

### `ConstantReferenceGeometry`

`uniflight.aerodynamics.ConstantReferenceGeometry`

ConstantReferenceGeometry(reference_area: 'float', reference_length: 'float', reference_span: 'float', reference_chord: 'float', aerodynamic_center_b: 'np.ndarray')

```python
ConstantReferenceGeometry(self, reference_area: 'float', reference_length: 'float', reference_span: 'float', reference_chord: 'float', aerodynamic_center_b: 'np.ndarray') -> None
```

Fields:

- `reference_area: float`
- `reference_length: float`
- `reference_span: float`
- `reference_chord: float`
- `aerodynamic_center_b: np.ndarray`

Methods:

- `evaluate(self, flow: 'BodyFlowState', state: 'StateView') -> 'GeometryEvaluation'`

### `ContinuumAerodynamics6DOF`

`uniflight.aerodynamics.ContinuumAerodynamics6DOF`

ContinuumAerodynamics6DOF(environment: 'PlanetaryEnvironment', geometry: 'GeometryModel', coefficient_model: 'AeroCoefficientModel6DOF', mass_properties: 'MassPropertiesModel', max_knudsen: 'float | None' = None, source: 'str' = 'continuum-aero-6dof')

```python
ContinuumAerodynamics6DOF(self, environment: 'PlanetaryEnvironment', geometry: 'GeometryModel', coefficient_model: 'AeroCoefficientModel6DOF', mass_properties: 'MassPropertiesModel', max_knudsen: 'float | None' = None, source: 'str' = 'continuum-aero-6dof') -> None
```

Fields:

- `environment: PlanetaryEnvironment`
- `geometry: GeometryModel`
- `coefficient_model: AeroCoefficientModel6DOF`
- `mass_properties: MassPropertiesModel`
- `max_knudsen: float | None` = `None`
- `source: str` = `'continuum-aero-6dof'`

Methods:

- `evaluate(self, state: 'StateView') -> 'Aero6DOFEvaluation'`
- `wrench(self, state: 'StateView') -> 'Wrench'`

### `ContinuumDrag`

`uniflight.aerodynamics.ContinuumDrag`

Milestone-B point-mass continuum drag model.

```python
ContinuumDrag(self, environment: 'PlanetaryEnvironment', reference_area: 'float', reference_length: 'float', coefficient: 'DragCoefficientModel', max_knudsen: 'float | None' = None) -> None
```

Fields:

- `environment: PlanetaryEnvironment`
- `reference_area: float`
- `reference_length: float`
- `coefficient: DragCoefficientModel`
- `max_knudsen: float | None` = `None`

Methods:

- `acceleration(self, state: 'StateView') -> 'np.ndarray'`
- `evaluate(self, state: 'StateView') -> 'AeroEvaluation'`
- `force_i(self, state: 'StateView') -> 'np.ndarray'`

### `DragCoefficientModel`

`uniflight.aerodynamics.DragCoefficientModel`

Base class for protocol classes.

```python
DragCoefficientModel(self, *args, **kwargs)
```

Methods:

- `__call__(self, flow: 'FlowState') -> 'float'` — Call self as a function.

### `EllipsoidProjectedGeometry`

`uniflight.aerodynamics.EllipsoidProjectedGeometry`

Attitude-dependent reference area from an ellipsoid projection.

```python
EllipsoidProjectedGeometry(self, semi_axes_b: 'np.ndarray', reference_length: 'float', reference_span: 'float', reference_chord: 'float', aerodynamic_center_b: 'np.ndarray') -> None
```

Fields:

- `semi_axes_b: np.ndarray`
- `reference_length: float`
- `reference_span: float`
- `reference_chord: float`
- `aerodynamic_center_b: np.ndarray`

Methods:

- `evaluate(self, flow: 'BodyFlowState', state: 'StateView') -> 'GeometryEvaluation'`

### `GeometryEvaluation`

`uniflight.aerodynamics.GeometryEvaluation`

GeometryEvaluation(reference_area: 'float', reference_length: 'float', reference_span: 'float', reference_chord: 'float', aerodynamic_center_b: 'np.ndarray')

```python
GeometryEvaluation(self, reference_area: 'float', reference_length: 'float', reference_span: 'float', reference_chord: 'float', aerodynamic_center_b: 'np.ndarray') -> None
```

Fields:

- `reference_area: float`
- `reference_length: float`
- `reference_span: float`
- `reference_chord: float`
- `aerodynamic_center_b: np.ndarray`

### `GeometryModel`

`uniflight.aerodynamics.GeometryModel`

Base class for protocol classes.

```python
GeometryModel(self, *args, **kwargs)
```

Methods:

- `evaluate(self, flow: 'BodyFlowState', state: 'StateView') -> 'GeometryEvaluation'`

### `GridAeroCoefficientDatabase`

`uniflight.aerodynamics.GridAeroCoefficientDatabase`

Trilinear Mach/alpha/beta coefficient database.

```python
GridAeroCoefficientDatabase(self, mach: 'np.ndarray', alpha: 'np.ndarray', beta: 'np.ndarray', cd: 'np.ndarray', cl: 'np.ndarray', cy: 'np.ndarray', c_roll: 'np.ndarray', c_pitch: 'np.ndarray', c_yaw: 'np.ndarray') -> None
```

Fields:

- `mach: np.ndarray`
- `alpha: np.ndarray`
- `beta: np.ndarray`
- `cd: np.ndarray`
- `cl: np.ndarray`
- `cy: np.ndarray`
- `c_roll: np.ndarray`
- `c_pitch: np.ndarray`
- `c_yaw: np.ndarray`
- `_cd_interp: object`
- `_cl_interp: object`
- `_cy_interp: object`
- `_c_roll_interp: object`
- `_c_pitch_interp: object`
- `_c_yaw_interp: object`

Methods:

- `__call__(self, flow: 'BodyFlowState') -> 'AeroCoefficients'` — Call self as a function.

### `LinearStabilityAerodynamics`

`uniflight.aerodynamics.LinearStabilityAerodynamics`

Low-order coefficient closure useful for verification/reference flight.

```python
LinearStabilityAerodynamics(self, cd0: 'float', cd_alpha2: 'float' = 0.0, cd_beta2: 'float' = 0.0, cl_alpha: 'float' = 0.0, cy_beta: 'float' = 0.0, c_roll_beta: 'float' = 0.0, c_pitch_alpha: 'float' = 0.0, c_yaw_beta: 'float' = 0.0) -> None
```

Fields:

- `cd0: float`
- `cd_alpha2: float` = `0.0`
- `cd_beta2: float` = `0.0`
- `cl_alpha: float` = `0.0`
- `cy_beta: float` = `0.0`
- `c_roll_beta: float` = `0.0`
- `c_pitch_alpha: float` = `0.0`
- `c_yaw_beta: float` = `0.0`

Methods:

- `__call__(self, flow: 'BodyFlowState') -> 'AeroCoefficients'` — Call self as a function.

### `MachTableDragCoefficient`

`uniflight.aerodynamics.MachTableDragCoefficient`

MachTableDragCoefficient(mach: 'np.ndarray', cd: 'np.ndarray')

```python
MachTableDragCoefficient(self, mach: 'np.ndarray', cd: 'np.ndarray') -> None
```

Fields:

- `mach: np.ndarray`
- `cd: np.ndarray`

Methods:

- `__call__(self, flow: 'FlowState') -> 'float'` — Call self as a function.

## `uniflight.hypersonics`

### `MachBlendedAeroCoefficients`

`uniflight.hypersonics.MachBlendedAeroCoefficients`

Smoothly blend any low- and high-Mach 6-DOF coefficient closures.

```python
MachBlendedAeroCoefficients(self, low_mach_model: 'AeroCoefficientModel6DOF', high_mach_model: 'AeroCoefficientModel6DOF', mach_start: 'float', mach_end: 'float') -> None
```

Fields:

- `low_mach_model: AeroCoefficientModel6DOF`
- `high_mach_model: AeroCoefficientModel6DOF`
- `mach_start: float`
- `mach_end: float`

Methods:

- `__call__(self, flow: 'BodyFlowState') -> 'AeroCoefficients'` — Call self as a function.
- `blend_fraction(self, mach: 'float') -> 'float'`

### `NewtonianHypersonicCoefficients`

`uniflight.hypersonics.NewtonianHypersonicCoefficients`

Low-order Newtonian-inspired high-Mach coefficient closure.

```python
NewtonianHypersonicCoefficients(self, cd0: 'float' = 1.0, normal_force_scale: 'float' = 2.0, pitch_stability: 'float' = 0.0, yaw_stability: 'float' = 0.0, roll_beta: 'float' = 0.0) -> None
```

Fields:

- `cd0: float` = `1.0`
- `normal_force_scale: float` = `2.0`
- `pitch_stability: float` = `0.0`
- `yaw_stability: float` = `0.0`
- `roll_beta: float` = `0.0`

Methods:

- `__call__(self, flow: 'BodyFlowState') -> 'AeroCoefficients'` — Call self as a function.

## `uniflight.rarefied`

### `FreeMolecularAerodynamics6DOF`

`uniflight.rarefied.FreeMolecularAerodynamics6DOF`

Reference free-molecular wrench closure.

```python
FreeMolecularAerodynamics6DOF(self, environment: 'PlanetaryEnvironment', geometry: 'GeometryModel', coefficient_model: 'AeroCoefficientModel6DOF', mass_properties: 'MassPropertiesModel', min_knudsen: 'float | None' = None, source: 'str' = 'free-molecular-aero-6dof') -> None
```

Fields:

- `environment: PlanetaryEnvironment`
- `geometry: GeometryModel`
- `coefficient_model: AeroCoefficientModel6DOF`
- `mass_properties: MassPropertiesModel`
- `min_knudsen: float | None` = `None`
- `source: str` = `'free-molecular-aero-6dof'`

Methods:

- `evaluate(self, state: 'StateView') -> 'Aero6DOFEvaluation'`
- `wrench(self, state: 'StateView') -> 'Wrench'`

### `RegimeAeroEvaluation`

`uniflight.rarefied.RegimeAeroEvaluation`

RegimeAeroEvaluation(knudsen: 'float', rarefied_fraction: 'float', regime: 'str', continuum: 'Aero6DOFEvaluation', rarefied: 'Aero6DOFEvaluation', force_i: 'np.ndarray', moment_b_about_cg: 'np.ndarray')

```python
RegimeAeroEvaluation(self, knudsen: 'float', rarefied_fraction: 'float', regime: 'str', continuum: 'Aero6DOFEvaluation', rarefied: 'Aero6DOFEvaluation', force_i: 'np.ndarray', moment_b_about_cg: 'np.ndarray') -> None
```

Fields:

- `knudsen: float`
- `rarefied_fraction: float`
- `regime: str`
- `continuum: Aero6DOFEvaluation`
- `rarefied: Aero6DOFEvaluation`
- `force_i: np.ndarray`
- `moment_b_about_cg: np.ndarray`

### `RegimeBlendedAerodynamics6DOF`

`uniflight.rarefied.RegimeBlendedAerodynamics6DOF`

Smooth continuum -> transitional -> free-molecular dispatcher.

```python
RegimeBlendedAerodynamics6DOF(self, continuum: 'object', rarefied: 'FreeMolecularAerodynamics6DOF', continuum_knudsen: 'float' = 0.01, free_molecular_knudsen: 'float' = 10.0, source: 'str' = 'regime-blended-aero-6dof') -> None
```

Fields:

- `continuum: object`
- `rarefied: FreeMolecularAerodynamics6DOF`
- `continuum_knudsen: float` = `0.01`
- `free_molecular_knudsen: float` = `10.0`
- `source: str` = `'regime-blended-aero-6dof'`

Methods:

- `evaluate(self, state: 'StateView') -> 'RegimeAeroEvaluation'`
- `rarefied_fraction(self, knudsen: 'float') -> 'float'`
- `wrench(self, state: 'StateView') -> 'Wrench'`

## `uniflight.chemistry`

### `ChemistryCorrectionModel`

`uniflight.chemistry.ChemistryCorrectionModel`

Base class for protocol classes.

```python
ChemistryCorrectionModel(self, *args, **kwargs)
```

Methods:

- `evaluate(self, environment: 'EnvironmentSample', flow: 'FlowState') -> 'ThermochemicalCorrection'`

### `FrozenChemistry`

`uniflight.chemistry.FrozenChemistry`

Frozen-composition reference closure with no chemistry heat sink.

```python
FrozenChemistry(self) -> None
```

Methods:

- `evaluate(self, environment: 'EnvironmentSample', flow: 'FlowState') -> 'ThermochemicalCorrection'`

### `ThermochemicalCorrection`

`uniflight.chemistry.ThermochemicalCorrection`

Low-order thermochemical correction returned to entry closures.

```python
ThermochemicalCorrection(self, stagnation_temperature: 'float', dissociation_fraction: 'float', ionization_fraction: 'float', convective_heat_multiplier: 'float') -> None
```

Fields:

- `stagnation_temperature: float`
- `dissociation_fraction: float`
- `ionization_fraction: float`
- `convective_heat_multiplier: float`

### `ThresholdDissociationCorrection`

`uniflight.chemistry.ThresholdDissociationCorrection`

Smooth reference hook for endothermic high-temperature chemistry.

```python
ThresholdDissociationCorrection(self, onset_temperature: 'float', full_temperature: 'float', max_heat_sink: 'float' = 0.25, ionization_onset_temperature: 'float | None' = None, ionization_full_temperature: 'float | None' = None) -> None
```

Fields:

- `onset_temperature: float`
- `full_temperature: float`
- `max_heat_sink: float` = `0.25`
- `ionization_onset_temperature: float | None` = `None`
- `ionization_full_temperature: float | None` = `None`

Methods:

- `evaluate(self, environment: 'EnvironmentSample', flow: 'FlowState') -> 'ThermochemicalCorrection'`

## `uniflight.heating`

### `AerothermalEvaluation`

`uniflight.heating.AerothermalEvaluation`

AerothermalEvaluation(environment: 'EnvironmentSample', flow: 'FlowState', chemistry: 'ThermochemicalCorrection', convective_heat_flux: 'float', radiative_heat_flux: 'float', total_heat_flux: 'float')

```python
AerothermalEvaluation(self, environment: 'EnvironmentSample', flow: 'FlowState', chemistry: 'ThermochemicalCorrection', convective_heat_flux: 'float', radiative_heat_flux: 'float', total_heat_flux: 'float') -> None
```

Fields:

- `environment: EnvironmentSample`
- `flow: FlowState`
- `chemistry: ThermochemicalCorrection`
- `convective_heat_flux: float`
- `radiative_heat_flux: float`
- `total_heat_flux: float`

### `AerothermalModel`

`uniflight.heating.AerothermalModel`

Base class for protocol classes.

```python
AerothermalModel(self, *args, **kwargs)
```

Methods:

- `evaluate(self, state: 'StateView') -> 'AerothermalEvaluation'`

### `PowerLawRadiativeHeating`

`uniflight.heating.PowerLawRadiativeHeating`

Replaceable empirical radiative-heating closure.

```python
PowerLawRadiativeHeating(self, coefficient: 'float' = 0.0, density_exponent: 'float' = 1.0, speed_exponent: 'float' = 3.0) -> None
```

Fields:

- `coefficient: float` = `0.0`
- `density_exponent: float` = `1.0`
- `speed_exponent: float` = `3.0`

Methods:

- `heat_flux(self, environment: 'EnvironmentSample', flow: 'FlowState') -> 'float'`

### `SuttonGravesHeating`

`uniflight.heating.SuttonGravesHeating`

Generalized stagnation-point convective entry-heating closure.

```python
SuttonGravesHeating(self, environment: 'PlanetaryEnvironment', reference_length: 'float', nose_radius: 'float', coefficient: 'float', chemistry: 'ChemistryCorrectionModel' = FrozenChemistry(), radiative_model: 'PowerLawRadiativeHeating' = PowerLawRadiativeHeating(coefficient=0.0, density_exponent=1.0, speed_exponent=3.0)) -> None
```

Fields:

- `environment: PlanetaryEnvironment`
- `reference_length: float`
- `nose_radius: float`
- `coefficient: float`
- `chemistry: ChemistryCorrectionModel` = `FrozenChemistry()`
- `radiative_model: PowerLawRadiativeHeating` = `PowerLawRadiativeHeating(coefficient=0.0, density_exponent=1.0, speed_exponent=3.0)`

Methods:

- `evaluate(self, state: 'StateView') -> 'AerothermalEvaluation'`

## `uniflight.tps`

### `LumpedAblatingTPS`

`uniflight.tps.LumpedAblatingTPS`

Lumped thermal-protection reference model with recession mass loss.

```python
LumpedAblatingTPS(self, heating_model: 'AerothermalModel', heated_area: 'float', thermal_mass: 'float', specific_heat: 'float', emissivity: 'float', ablation_temperature: 'float', effective_heat_of_ablation: 'float', temperature_key: 'str' = 'tps_temperature', heat_load_key: 'str' = 'heat_load', tps_mass_key: 'str' = 'tps_mass') -> None
```

Fields:

- `heating_model: AerothermalModel`
- `heated_area: float`
- `thermal_mass: float`
- `specific_heat: float`
- `emissivity: float`
- `ablation_temperature: float`
- `effective_heat_of_ablation: float`
- `temperature_key: str` = `'tps_temperature'`
- `heat_load_key: str` = `'heat_load'`
- `tps_mass_key: str` = `'tps_mass'`

Methods:

- `derivatives(self, state: 'StateView') -> 'dict[str, float]'`
- `evaluate(self, state: 'StateView') -> 'TPSEvaluation'`
- `mass_rate(self, state: 'StateView') -> 'float'` — Signed total-vehicle mass rate due to TPS ablation (kg/s).

### `TPSEvaluation`

`uniflight.tps.TPSEvaluation`

TPSEvaluation(aerothermal: 'AerothermalEvaluation', temperature: 'float', tps_mass: 'float', incident_power: 'float', emitted_power: 'float', net_power_before_ablation: 'float', ablation_mass_rate: 'float', temperature_rate: 'float')

```python
TPSEvaluation(self, aerothermal: 'AerothermalEvaluation', temperature: 'float', tps_mass: 'float', incident_power: 'float', emitted_power: 'float', net_power_before_ablation: 'float', ablation_mass_rate: 'float', temperature_rate: 'float') -> None
```

Fields:

- `aerothermal: AerothermalEvaluation`
- `temperature: float`
- `tps_mass: float`
- `incident_power: float`
- `emitted_power: float`
- `net_power_before_ablation: float`
- `ablation_mass_rate: float`
- `temperature_rate: float`
