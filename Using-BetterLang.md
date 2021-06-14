### Using BetterLang

You can get the configuration section in exactly the same way as for `OptionalBetterYaml`, but `BetterLang` has an additional method: `getMessages()` which will return a `(Hash)Map<String, String>` of all key-value pairs.
```
// Auto-updates the config on the server and loads a YamlConfiguration and File. Optionally, a boolean can be passed, which enables or disables logging.
// lang.yml must be replaced by the name of your language template file, which contains the default lay-out / comments and is located in the templates folder
// localisedCode.yml is the file name in the 'lang' folder that contains our default values (english.yml or dutch.yml in our example setup)
BetterLang localisation = new BetterLang("lang.yml", "localisedCode.yml", javaPlugin);

// Get all message names and their mapped messages. Useful when sending named messages to players (eg: see below)
Map<String, String> messages = localisation.getMessages();

// Our imaginary config contains an option: no_permission: "You have no permission!"
// We want to send this to a player without hard coding the message:
player.sendMessage( messages.getOrDefault("no_permission", "no_permission") );
```