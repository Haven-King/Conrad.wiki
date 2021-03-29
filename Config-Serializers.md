Conrad aims to be an open config library that empowers users to create great mods with great configs. Part of this is giving you the ability to use whatever file extension or format you'd like. To facilitate this goal, Conrad exposes the `ConfigSerializer` class, which you can implement in whichever way you please. Each serializer has an intermediate representation. This is the representation a config file appears in when loaded from a file.

## Built-in Serializers
Conrad ships 3½ serializers:
| Class Name | Intermediate Representation | Description |
|-|-|-|
|`FlatOwenSerializer`| `OwenElement` | Uses [the OWEN specification](https://github.com/Haven-King/OWEN) with flattened keys |
|`OwenTreeSerializer`| `OwenElement` | Uses [the OWEN specification](https://github.com/Haven-King/OWEN) with a nested object structure similar to JSON
|`GsonSerializer`| `JsonObject` | Uses [the GSON library](https://github.com/google/gson) to write JSON files.<br>**No comment support**
|`AbstractTreeSerializer`| `E`, `O` | Abstract class used by `OwenTreeSerializer` and `GsonSerializer` to facilitate the writing of nested object formats.

## Methods to Implement
Methods below will refer to the type parameter `R`. This is the intermediate representation type of the serializer.

## `getExtension`
Returns the file extension of this serialize, e.g. "json", "yaml", "owen", etc.

## `serialize`
| Type | Name and Description |
|-|-|
|`ConfigDefinition<R>` | **configDefinition**<br>Description of the config file being written
|`OutputStream`| **outputStream**<br>The stream to write the config values to
|`ValueContainer`| **valueContainer**<br>The container to read config values from<br>See [Important Classes](https://github.com/Haven-King/Conrad/wiki/Important-Classes)
|`Predicate<ValueKey<?>>`| **valuePredicate**<br>Determines which config values should be written to the config file<br>Should be checked for each `ValueKey` in the `ConfigDefinition`
| `boolean` | 
Saves config values from a value container directly into an output stream.

### `deserialize`
| Type | Name and Description |
|-|-|
|`ConfigDefinition<R>` | **configDefinition**<br>Description of the config file being written
|`InputStream` | **inputStream**<br>The stream to read the config values from
|`ValueContainer`| **valueContainer**<br>The container to store config values in<br>See [Important Classes](https://github.com/Haven-King/Conrad/wiki/Important-Classes)

Loads config values into a value container directly from an input stream.

### `getVersion`
| Type | Name and Description |
|-|-|
|`InputStream` | **inputStream**<br>The stream to read a config definition from

Attempts to parse a config file from an input stream and returns the version, if present.

### `getRepresentation`
| Type | Name and Description |
|-|-|
|`InputStream` | **inputStream**<br>The stream to read a config definition from

Parses a config file from an input stream and returns the intermediate representation of that config file.
Used primarily for upgrading config files.