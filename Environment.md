# Environment

Planet-agnostic bodies, gas mixtures, atmospheres, gravity, and terrain. Nothing here is hard-wired to Earth.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.bodies`

### `SphericalBody`

`uniflight.bodies.SphericalBody`

Minimal arbitrary rotating spherical celestial body.

```python
SphericalBody(self, mu: 'float', radius: 'float', rotation_vector_i: 'np.ndarray' = <factory>, name: 'str' = 'unnamed-body') -> None
```

Fields:

- `mu: float`
- `radius: float`
- `rotation_vector_i: np.ndarray` *(factory)*
- `name: str` = `'unnamed-body'`

Methods:

- `altitude(self, position_i: 'np.ndarray') -> 'float'`
- `gravity` *(property)*
- `rotational_velocity_i(self, position_i: 'np.ndarray') -> 'np.ndarray'`
- `surface_normal_i(self, position_i: 'np.ndarray') -> 'np.ndarray'`

## `uniflight.gases`

### `GasMixture`

`uniflight.gases.GasMixture`

Ideal, calorically-perfect gas mixture with Wilke viscosity mixing.

```python
GasMixture(self, species: 'tuple[GasSpecies, ...]', mole_fractions: 'tuple[float, ...]') -> None
```

Fields:

- `species: tuple[GasSpecies, ...]`
- `mole_fractions: tuple[float, ...]`

Methods:

- `cp_mass` *(property)*
- `cp_molar` *(property)*
- `cv_mass` *(property)*
- `density(self, pressure: 'float', temperature: 'float') -> 'float'`
- `effective_collision_diameter` *(property)*
- `gamma` *(property)*
- `mass_fractions` *(property)*
- `mean_free_path(self, pressure: 'float', temperature: 'float') -> 'float'`
- `molar_mass` *(property)*
- `specific_gas_constant` *(property)*
- `speed_of_sound(self, temperature: 'float') -> 'float'`
- `viscosity(self, temperature: 'float') -> 'float'` — Wilke mixture rule using species Sutherland viscosities.
- `x` *(property)*

### `GasSpecies`

`uniflight.gases.GasSpecies`

Thermophysical constants for one neutral gas species.

```python
GasSpecies(self, name: 'str', molar_mass: 'float', cp_molar: 'float', viscosity_ref: 'float', viscosity_ref_temperature: 'float', sutherland_constant: 'float', collision_diameter: 'float') -> None
```

Fields:

- `name: str`
- `molar_mass: float`
- `cp_molar: float`
- `viscosity_ref: float`
- `viscosity_ref_temperature: float`
- `sutherland_constant: float`
- `collision_diameter: float`

Methods:

- `viscosity(self, temperature: 'float') -> 'float'` — Dynamic viscosity from Sutherland's law.

## `uniflight.atmosphere`

### `AtmosphereModel`

`uniflight.atmosphere.AtmosphereModel`

Base class for protocol classes.

```python
AtmosphereModel(self, *args, **kwargs)
```

Methods:

- `query(self, altitude: 'float', time: 'float' = 0.0) -> 'AtmosphereSample'`

### `AtmosphereSample`

`uniflight.atmosphere.AtmosphereSample`

AtmosphereSample(altitude: 'float', temperature: 'float', pressure: 'float', density: 'float', viscosity: 'float', speed_of_sound: 'float', mean_free_path: 'float', mixture: 'GasMixture | None')

```python
AtmosphereSample(self, altitude: 'float', temperature: 'float', pressure: 'float', density: 'float', viscosity: 'float', speed_of_sound: 'float', mean_free_path: 'float', mixture: 'GasMixture | None') -> None
```

Fields:

- `altitude: float`
- `temperature: float`
- `pressure: float`
- `density: float`
- `viscosity: float`
- `speed_of_sound: float`
- `mean_free_path: float`
- `mixture: GasMixture | None`

Methods:

- `is_vacuum` *(property)*

### `IsothermalHydrostaticAtmosphere`

`uniflight.atmosphere.IsothermalHydrostaticAtmosphere`

Isothermal, fixed-composition atmosphere in spherical point-mass gravity.

```python
IsothermalHydrostaticAtmosphere(self, surface_pressure: 'float', temperature: 'float', mixture: 'GasMixture', body_mu: 'float', reference_radius: 'float', ceiling: 'float | None' = None) -> None
```

Fields:

- `surface_pressure: float`
- `temperature: float`
- `mixture: GasMixture`
- `body_mu: float`
- `reference_radius: float`
- `ceiling: float | None` = `None`

Methods:

- `query(self, altitude: 'float', time: 'float' = 0.0) -> 'AtmosphereSample'`

### `VacuumAtmosphere`

`uniflight.atmosphere.VacuumAtmosphere`

VacuumAtmosphere()

```python
VacuumAtmosphere(self) -> None
```

Methods:

- `query(self, altitude: 'float', time: 'float' = 0.0) -> 'AtmosphereSample'`

## `uniflight.environment`

### `EnvironmentSample`

`uniflight.environment.EnvironmentSample`

EnvironmentSample(time: 'float', position_i: 'np.ndarray', altitude: 'float', gravity_i: 'np.ndarray', surface_normal_i: 'np.ndarray', atmosphere: 'AtmosphereSample', fluid_velocity_i: 'np.ndarray', wind_velocity_i: 'np.ndarray')

```python
EnvironmentSample(self, time: 'float', position_i: 'np.ndarray', altitude: 'float', gravity_i: 'np.ndarray', surface_normal_i: 'np.ndarray', atmosphere: 'AtmosphereSample', fluid_velocity_i: 'np.ndarray', wind_velocity_i: 'np.ndarray') -> None
```

Fields:

- `time: float`
- `position_i: np.ndarray`
- `altitude: float`
- `gravity_i: np.ndarray`
- `surface_normal_i: np.ndarray`
- `atmosphere: AtmosphereSample`
- `fluid_velocity_i: np.ndarray`
- `wind_velocity_i: np.ndarray`

### `PlanetaryEnvironment`

`uniflight.environment.PlanetaryEnvironment`

PlanetaryEnvironment(body: 'SphericalBody', atmosphere: 'AtmosphereModel' = VacuumAtmosphere(), wind_model: 'WindModel | None' = None, gravity_model: 'object | None' = None)

```python
PlanetaryEnvironment(self, body: 'SphericalBody', atmosphere: 'AtmosphereModel' = VacuumAtmosphere(), wind_model: 'WindModel | None' = None, gravity_model: 'object | None' = None) -> None
```

Fields:

- `body: SphericalBody`
- `atmosphere: AtmosphereModel` = `VacuumAtmosphere()`
- `wind_model: WindModel | None` = `None`
- `gravity_model: object | None` = `None`

Methods:

- `query(self, position_i: 'np.ndarray', time: 'float' = 0.0) -> 'EnvironmentSample'`

## `uniflight.gravity`

### `PointMassGravity`

`uniflight.gravity.PointMassGravity`

Spherical point-mass gravity for arbitrary central-body gravitational parameter mu.

```python
PointMassGravity(self, mu: 'float') -> None
```

Fields:

- `mu: float`

Methods:

- `acceleration(self, position_i: 'np.ndarray', time: 'float' = 0.0) -> 'np.ndarray'`
- `jacobian(self, position_i: 'np.ndarray', time: 'float' = 0.0) -> 'np.ndarray'` — Analytical gravity-gradient matrix da/dr for point-mass gravity.
- `potential(self, position_i: 'np.ndarray') -> 'float'`

## `uniflight.terrain`

### `RadialTerrain`

`uniflight.terrain.RadialTerrain`

Reference terrain over a spherical body using radial elevation.

```python
RadialTerrain(self, body: 'SphericalBody', elevation: 'float | ElevationProvider' = 0.0) -> None
```

Fields:

- `body: SphericalBody`
- `elevation: float | ElevationProvider` = `0.0`

Methods:

- `query(self, position_i: 'np.ndarray', time: 'float' = 0.0) -> 'TerrainSample'`

### `TerrainModel`

`uniflight.terrain.TerrainModel`

Base class for protocol classes.

```python
TerrainModel(self, *args, **kwargs)
```

Methods:

- `query(self, position_i: 'np.ndarray', time: 'float' = 0.0) -> 'TerrainSample'`

### `TerrainSample`

`uniflight.terrain.TerrainSample`

TerrainSample(position_i: 'np.ndarray', time: 'float', elevation: 'float', agl: 'float', normal_i: 'np.ndarray', surface_point_i: 'np.ndarray', surface_velocity_i: 'np.ndarray')

```python
TerrainSample(self, position_i: 'np.ndarray', time: 'float', elevation: 'float', agl: 'float', normal_i: 'np.ndarray', surface_point_i: 'np.ndarray', surface_velocity_i: 'np.ndarray') -> None
```

Fields:

- `position_i: np.ndarray`
- `time: float`
- `elevation: float`
- `agl: float`
- `normal_i: np.ndarray`
- `surface_point_i: np.ndarray`
- `surface_velocity_i: np.ndarray`
