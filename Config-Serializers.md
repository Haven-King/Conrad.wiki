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

### `serialize`
| Type | Name and Description |
|-|-|
|`ConfigDefinition<R>` | **configDefinition**<br>Description of the config file being written
|`OutputStream`| **outputStream**<br>The stream to write the config file to
|`ValueContainer`| **valueContainer**<br>See [Important Classes](https://github.com/Haven-King/Conrad/wiki/Important-Classes)
|`Predicate<ValueKey<?>>`| **valuePredicate**<br>Determines which config values should be written to the config file. Should be checked for each `ValueKey` in the `ConfigDefinition`.