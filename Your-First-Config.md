First, add Conrad to your mods build.gradle:
```groovy
repositories {
  maven {
    url "https://hephaestus.dev/release"
  }
}

dependencies {
  modImplementation "dev.inkwell:conrad:${project.conrad_version}"
}
```

When you first launch your development environment with Conrad installed, you will get a popup warning you not to bundle Conrad with `include`. Instead, point users to either the [Modrinth](https://modrinth.com/mod/conrad) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/conrad) page to download the mod themselves. I can't actually *stop* you from JIJ'ing Conrad, but I highly suggest you don't. It's rather large.

Your configs will be saved in the folder `.minecraft/config/${modid}`. To get started, make a new class that extends `dev.inkwell.conrad.api.Config`.
```java
public class MyFirstConfig extends Config<OwenElement> {
  // TODO
}
```

You will also need to add this to the `config` entrypoint in your fabric.mod.json:
```json
{
  // ...
  "entrypoints": {
    "config": [
      "dev.example.mod.MyFirstConfig"
    ]
  }
}
```

Registered configs will automatically have config screens built for them and served via Mod Menu.

# Required Methods
## Config Name
This method is optional. If omitted, the config file will be saved as `.minecraft/config/${modid}/config.owen`. If your mod has more than one config file, each one will need its own name.
```java
  @Override
  public @NotNull String getName() {
    // Will be saved as `.minecraft/config/${modid}/example_config.owen`
    return "example_config"
  }
```

## The Serializer
Conrad ships three serializers by default. The first two, [`FlatOwenSerializer`](https://github.com/Haven-King/Conrad/blob/unify/src/main/java/dev/inkwell/conrad/api/value/serialization/FlatOwenSerializer.java) and [`OwenTreeSerializer`](https://github.com/Haven-King/Conrad/blob/unify/src/main/java/dev/inkwell/conrad/api/value/serialization/OwenTreeSerializer.java), use the [OWEN format](https://github.com/Haven-King/OWEN). [`GsonSerializer`](https://github.com/Haven-King/Conrad/blob/unify/src/main/java/dev/inkwell/conrad/api/value/serialization/GsonSerializer.java) uses JSON (and therefore does not support comments).

```java
  @Override
  public @NotNull ConfigSerializer<OwenElement> getSerializer() {
    return FlatOwenSerializer.INSTANCE;
  }
```

## Save Types
Next, your config file will need a save type
| Save Type | Usage |
|-|-|
| `ROOT` | Saved to the root `.minecraft/config` folder. Cannot be synced. |
| `USER` | Saved to the root `.minecraft/config` folder. Can be synced to the server or to other players. |
| `LEVEL` | Defaults to be used in new worlds are saved to the root `.minecraft/config` folder, while each world will additionally have its own `config` folder that these values are saved to.

```java
  @Override
  public @NotNull SaveType getSaveType() {
    return SaveType.USER;
  }
```

# Adding Config Values
Each config value will be represented by its own `public static final` field. For simple config values, you can use the `value` method, which takes in the default value:
```java
  public static final ValueKey<Integer> MY_INT_VALUE = value(0);
```

## Builders
To add constraints, changed listeners, flags, or data, use the `builder` method, which takes in the default value:
```java
  private static final Pattern ALPHABETIC = Pattern.compile("[a-zA-Z]+");
  private static final Constraint<String> ALPHABETIC_CONSTRAINT = new Constraint<String>("alphabetic") {
      @Override
      public boolean passes(String value) {
          return ALPHABETIC.matcher(value).matches();
      }
  };

  public static final ValueKey<String> MY_FAVORITE_WORD = builder("Hippopotamus")
    .with(ALPHABETIC_CONSTRAINT) // Words should only be made up of alphabetic characters
    .with(DataType.SYNC_TYPE, SyncType.P2P) // We want other players to know our favorite word!
    .with((oldValue, newValue, playerId) -> System.out.println(newValue) // Print out the new value whenever it's changed
    .build();
```

## Compound Types
Conrad doesn't use Java's normal collections. Instead, use the `array` and `table` methods:
```java
  public static final ValueKey<Array<String>> ALL_THE_THINGS = array(() -> "Thing X", "Thing 1", "Thing 2", "Thing 3")
    .collectionConstraint(ALPHABETIC_CONSTRAINT) // Applies to each individual element
    .build();

  public static final ValueKey<Table<String>> BLOCK_VALUES = table(() -> "")
    .entry("minecraft:iron_ore", 10)
    .entry("minecraft:diamond_ore", 80)
    .keyConstraint(IDENTIFIER) // Just imagine that IDENTIFIER exists. This method would make sure keys are valid Minecraft identifiers
    .build();
```

# Using Your Config Values
There are several methods you can use to get the values of your config file:
```java
// Gets the config value of either
//   a. The local player, if it is a USER config
//   b. The local default value if not connected to a server, or the server value, if it belongs to a LEVEL config
//
// Can only be used on the client to get the server config value if the value is synced with the INFO sync type
MyFirstConfig.MY_FAVORITE_WORD.getValue();
```

```java
// Gets the config value of a specific player, for SaveType.USER configs.
// If a player does not have the mod installed or the value isn't synced, the default value will be returned.
// Can be used clientside for P2P sync types, or serverside for INFO sync types.
MyFirstConfig.MY_FAVORITE_WORD.getValue(player.getUuid());
```

# Translations
If you start the game now, you can use your config value however you'd like. If you hop into Mod Menu, however, you'll notice all of your config values will have names like `myawesomemod:example_config/my_favorite_word`. These are the translation keys you can use to give your config values human-readable names. Conrad also generates a template lang file for you in your config folder at runtime to make this easier!

## Comments
Adding comments with Conrad is very easy. Comments will be automatically generated if the appropriate keys are present in your lang files. Comments will be added to serialized files (if applicable) as well as shown as tooltips in-game.
```json
{
  "myawesomemod:example_config/my_favorite_word": "My Favorite Word",
  "myawesomemod:example_config/my_favorite_word.comment": "This should be your favorite word.",

  "myawesomemod:example_config/my_int_value": "My Lucky Number.",
  "myawesomemod:example_config/my_int_value.comment0": "This controls whatever number gives you the most value",
  "myawesomemod:example_config/my_int_value.commentasv": "It can really be anything you want.\n(Maybe keep it reasonable though)",
  "myawesomemod:example_config/my_int_value.comment304": "The statistical average is 72, so keep that in mind.",
}
```

For a key to be recognized as a comment, it must be equal to the key of the value it's attached to with the text `.comment` at the end. Comment keys should be unique, but can contain anything else after `.comment`. They will be shown in the order they appear in your lang file. Newline characters are supported.

Section names and config headers also support comments.