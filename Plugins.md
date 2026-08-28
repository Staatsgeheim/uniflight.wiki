# Plugins

Entry-point discovery, exact version pins, and namespaced capability registration.

Version **1.0.2**. Import from `uniflight` unless a module path is shown.


## `uniflight.plugins`

### `CapabilityRegistration`

`uniflight.plugins.CapabilityRegistration`

CapabilityRegistration(category: 'str', type_name: 'str', factory: 'Callable[..., Any]', owner: 'str', owner_version: 'str', description: 'str' = '', validator: 'Callable[[Mapping[str, Any]], None] | None' = None)

```python
CapabilityRegistration(self, category: 'str', type_name: 'str', factory: 'Callable[..., Any]', owner: 'str', owner_version: 'str', description: 'str' = '', validator: 'Callable[[Mapping[str, Any]], None] | None' = None) -> None
```

Fields:

- `category: str`
- `type_name: str`
- `factory: Callable[..., Any]`
- `owner: str`
- `owner_version: str`
- `description: str` = `''`
- `validator: Callable[[Mapping[str, Any]], None] | None` = `None`

### `LoadedPlugin`

`uniflight.plugins.LoadedPlugin`

LoadedPlugin(descriptor: 'PluginDescriptor', entry_point: 'str' = '', distribution: 'str' = '')

```python
LoadedPlugin(self, descriptor: 'PluginDescriptor', entry_point: 'str' = '', distribution: 'str' = '') -> None
```

Fields:

- `descriptor: PluginDescriptor`
- `entry_point: str` = `''`
- `distribution: str` = `''`

Methods:

- `inventory_tuple(self) -> 'tuple[str, str, str]'`

### `PluginCompatibilityError`

`uniflight.plugins.PluginCompatibilityError`

Unspecified run-time error.

```python
PluginCompatibilityError(self, /, *args, **kwargs)
```

### `PluginDescriptor`

`uniflight.plugins.PluginDescriptor`

PluginDescriptor(plugin_id: 'str', version: 'str', register: "Callable[['PluginRegistrar'], None]", api_version: 'str' = '1.0', description: 'str' = '', homepage: 'str' = '', metadata: 'Mapping[str, Any]' = <factory>)

```python
PluginDescriptor(self, plugin_id: 'str', version: 'str', register: "Callable[['PluginRegistrar'], None]", api_version: 'str' = '1.0', description: 'str' = '', homepage: 'str' = '', metadata: 'Mapping[str, Any]' = <factory>) -> None
```

Fields:

- `plugin_id: str`
- `version: str`
- `register: Callable[['PluginRegistrar'], None]`
- `api_version: str` = `'1.0'`
- `description: str` = `''`
- `homepage: str` = `''`
- `metadata: Mapping[str, Any]` *(factory)*

### `PluginDiscoveryError`

`uniflight.plugins.PluginDiscoveryError`

Unspecified run-time error.

```python
PluginDiscoveryError(self, /, *args, **kwargs)
```

### `PluginError`

`uniflight.plugins.PluginError`

Unspecified run-time error.

```python
PluginError(self, /, *args, **kwargs)
```

### `PluginManager`

`uniflight.plugins.PluginManager`

Discover, compatibility-check and load UniFlight plugins.

```python
PluginManager(self, *, entry_point_group: 'str' = 'uniflight.plugins') -> 'None'
```

Methods:

- `discover(self, *, refresh: 'bool' = False) -> 'Mapping[str, Any]'`
- `inventory(self) -> 'tuple[tuple[str, str, str], ...]'`
- `load(self, plugin_id: 'str', registry: 'Any') -> 'LoadedPlugin'`
- `load_all(self, registry: 'Any') -> 'tuple[LoadedPlugin, ...]'`
- `load_requirements(self, requirements: 'Iterable[PluginRequirement]', registry: 'Any') -> 'tuple[LoadedPlugin, ...]'`
- `loaded` *(property)*

### `PluginRegistrar`

`uniflight.plugins.PluginRegistrar`

Namespaced registration facade exposed to third-party plugins.

```python
PluginRegistrar(self, registry: 'Any', descriptor: 'PluginDescriptor') -> 'None'
```

Methods:

- `register(self, category: 'str', name: 'str', factory: 'Callable[..., Any]', *, description: 'str' = '', validator: 'Callable[[Mapping[str, Any]], None] | None' = None) -> 'str'`

### `PluginRequirement`

`uniflight.plugins.PluginRequirement`

PluginRequirement(plugin_id: 'str', version: 'str', required: 'bool' = True)

```python
PluginRequirement(self, plugin_id: 'str', version: 'str', required: 'bool' = True) -> None
```

Fields:

- `plugin_id: str`
- `version: str`
- `required: bool` = `True`

### `PluginRequirementError`

`uniflight.plugins.PluginRequirementError`

Unspecified run-time error.

```python
PluginRequirementError(self, /, *args, **kwargs)
```

### `installed_plugin_summary`

`uniflight.plugins.installed_plugin_summary`

```python
installed_plugin_summary(manager: 'PluginManager | None' = None) -> 'tuple[Mapping[str, str], ...]'
```
