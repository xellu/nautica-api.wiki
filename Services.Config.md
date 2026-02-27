https://github.com/xellu/nautica-api/tree/main/nautica/services/config

The Config service is responsible for managing all framework and project configurations in Nautica. It handles loading, verifying, and updating JSON-based configuration files, providing both global ("nautica.config.json" file) and per-service (SubConfig) access, which you can define in the global config.

# Features
- Automatically creates a default file for `nautica.config.json` if it is missing
- Verifies that all required keys are present in the configuration
- Supports nested key access using dot-notation (e.g. "framework.devMode")
- Preloads per-service configurations (optional)
- Provides a per-service SubConfig interface for loading, reading, and writing individual configuration files.
- Automatic updates to config files to ensure missing keys are added from templates.

# Global Config
`nautica.config.json`
```jsonc
{
    "framework": {
        "devMode": false, //shows debug logs and enables certain features, which are not available in production mode
        "preloadConfigs": true, //Loads all registered configs at startup, instead of whenever they're needed (good if you need to generate files first)
        "disableCacheFiles": true, //Deletes __pycache__ files from the `src` directory, and other cache files
        "systemd": false //Enable if you want to run the app as a systemd service (enable remote access to access shell)
    },
    "servers": {
        "http": {
            "enabled": true, //whether to start the HTTP Server
            "host": "0.0.0.0",
            "port": 8100,

            "realIPHeader": null, //If you're behind a proxy, from which header should it get the actual client ip?
            "allowSchemeRequests": true //Allows requests to `/nautica:scheme?uri=<route>`
        },
        "ws": {
            "enabled": true, //whether to start the WebSocket Server
            "host": "0.0.0.0",
            "port": 8300
        }
    },
    "services": {
        "config": { //define your per-service configs here
            //"config_id": "path/to/preset" path relative to `/src/assets`
            "example": "example.template.json" //make sure there's a file with the same name inside /src/assets
        },
        "remoteAccess": { 
            "enabled": false, //whether to enable Remote Access
            "accessKeys": ["testkey123"], //register your remote access keys here
            "host": "127.0.0.1",
            "port": 3711
        },
        "sessions": {
            "enabled": false //if session manager should be running
        },
        "database": {
            "mongoUri": null //MongoDB connection URL, set to null to disable the service
        }
    }
}
```
## Usage
To get access to global config values, first import the ConfigManager instance:
```py
from nautica.api import Config

#or alternatively

from nautica import Core
#and refer to Config as 'Core.Config'
```

To read a value use `.getMaster(...)` method, with the dot-notation, as shown below
```py
Config.getMaster("framework.devMode")
#or
Core.Config.getMaster("framework.devMode")
```
this reads the value from a key defined under "framework", called "devMode". It can be nested as many times as needed - for example `services.sessions.enabled` would also work

# Per-Service Configuration
To use per-service configs, first define it inside the global config `nautica.config.json` as follows:

```js
{
    ...
    "services": {
        "config": {
            "example": "example.template.json"
        },
        ... //more settings here
    }
}
```
Where the key name "example" is used to define the per-service config ID, and it's value is the path to the template file (relative to `/src/assets`).

Now create a file called `example.template.json` in `/src/assets`, and define a "default" config using the JSON syntax. Do NOT put any sensitive details into the template file. For sake of an example, our file will look like this:

```jsonc
// src/assets/example.template.json
{
    "simpleText": "hello world",
    "nested": {
        "nestedText": "nested world"
    }
}
```
After restarting Nautica (with `preloadConfigs` enabled) it will generate a `example.config.json` file in the root of your project. If preloadConfigs is not enabled, it'll create only once it's needed in the code.

## Usage
### Reading a value
To read a value from a SubConfig, you can use `get`, `__call__` or `__getitem__` methods:
```py
from nautica.api import Config

cfg = Config("example") # --> returns a SubConfig instance (only 1 exists per defined config)
#                ^
#                |
#                |---- Config ID, defined in nautica.config.json

#Using .get()
cfg.get("simpleText") # --> "hello world"
Config("example").get("simpleText") # --> "hello world"

#Using __call__
Config("example")("nested.nestedText") # --> "nested world"
Config("example")("nested") # --> {'nestedText': 'nested world'}

#Using __getitem__
Config("example")["simpleText"] # --> "hello world"
Config("example")["nested.nestedText"] # --> "nested world"
```
Even when using `__getitem__` on a key that doesn't exist (for example `Config("example")["unknownText"]`), no exceptions will be thrown - instead, if a key doesn't exist, in every case it just returns `None`

### Writing a value
For updating configs, there are 2 methods - `set` and `__setitem__`. There is also a `save` method, which gets called, each time a value is updated
```py
from nautica.api import Config

Config("example").set("simpleText", "simple world")
Config("example")["nested.nestedText"] = "nested world 2"
```

### Additional Features
`SubConfig.load()` -> None
- Loads the configuration from a file (creates it from a template if it doesn't exist). Called on startup if `framework.preloadConfigs` is enabled, or on the first call of `Config(config_id)`

`SubConfig.__str__()` -> Str
- Returns the config data as a string (for example: `"{'simpleText': 'simple world', 'nested': {'nestedText': 'nested world'}"`)

`SubConfig.save()` -> None
- Saves the configuration file, used in every call of `__setitem__` and `set`

`SubConfig.verify_keys()` -> Bool
- Verifies that the configuration file is valid (Not missing any keys)

`SubConfig.update_keys()` -> None
- Adds missing keys to the config file, that are present in the template. Called in `load`
