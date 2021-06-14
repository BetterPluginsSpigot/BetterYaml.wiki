### OptionalBetterYaml

`OptionalBetterYaml` was added later, as an improvement to the existing `BetterYaml` class which is now meant for internal use only.

First, make sure your project meets the [setup requirements described in the setup wiki page](https://github.com/BetterPluginsSpigot/BetterYaml/wiki/BetterYaml-setup).

When using the `OptionalBetterYaml` class to handle our files, we can simply do the following:
```
// Auto-updates the config on the server and loads a YamlConfiguration and File
OptionalBetterYaml ourConfig = new OptionalBetterYaml("ourConfig.yml", javaPlugin);

// Get the Optional container 
Optional<YamlConfiguration> loadResult = ourConfig.getYamlConfiguration();
// Check if the configuration was loaded correctly
boolean isReadingSuccess = loadResult.isPresent();  // True if it was loaded correctly, false if an Exception occurred. This is the other way around for Optional#isEmpty() 
// Get a YamlConfiguration to do your regular config reading. ONLY do this if `loadResult.isPresent()` returns true!
YamlConfiguration yaml = loadResult.get();

// Not enough? You can also get a File instance and handle it the same way we handled the YamlConfiguration
Optional<File> file = ourConfig.getFile();
```