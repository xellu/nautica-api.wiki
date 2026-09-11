The config manager uses TOML configuration files for your project and services.

```py
from nautica import Config, ConfigBuilder
```

# Built-in Configs
Nautica creates two config files at the root of your project automatically:

| File | ID | Description |
| --- | --- | --- |
| `config.n3` | `nautica` | Core Nautica settings |
| `package-lock.n3` | `lock` | List of installed packages |
| `project.n3` | `projectdev` | Config for package development |

These are the only configs that live at the project root. All other configs 
are created under `config/`.

# Reading Values
Use dotted key paths to read values from a config:

```py
Config("http")["port"] # 8100
Config("http")["request.includeSchema"] # True
Config("nautica")["nautica.debug"]
```

This returns `None` if the key doesn't exist

# Writing Values
```py
Config("http")["port"] = 9000
```

Changes are saved automatically.

# ConfigBuilder
`ConfigBuilder` is used to define config keys with default values and 
optional comments:

```py
ConfigBuilder()
    .add("key", default_value, comment="Optional comment")
    .build()
```

Keys use dot notation to define nested TOML tables:

```py
ConfigBuilder()
    .add("database.host", "127.0.0.1", comment="Database host")
    .add("database.port", 5432)
    .add("database.name", "mydb")
    .build()
```

Turns into:
```toml
[database]
host = "127.0.0.1" # Database host
port = 5432
name = "mydb"
```

# Creating a Config
Services can register their own config files using `Config.New()`. This 
should be done in `onInstall()`:

```py
from nautica import Service, Config, ConfigBuilder

class MyService(Service):
    def onInstall(self):
        Config.New("myservice",
            ConfigBuilder()
                .add("host", "127.0.0.1")
                .add("port", 8200)
                .build()
        )
```

This creates `config/myservice.toml` with the defined keys and values. 
If the file already exists, missing keys are added without overwriting 
existing values.

# Updating a Config
Use `Config.Update()` to add keys to an existing config without replacing it.
This is useful for built-in configs like `nautica` that multiple services 
contribute to:

```py
class MyService(Service):
    def onInstall(self):
        Config.Update("myservice",
            ConfigBuilder()
                .add("ratelimits.enable", True, comment="Enable Ratelimiting")
                .build()
        )
```

> Use `Config.New()` for your own config files, and `Config.Update()` when 
> adding keys to an existing one like `nautica`.

# Built-in Config Reference
## nautica (config.n3)
| Key | Default | Description |
| --- | --- | --- |
| `nautica.debug` | `true` | Enables debug mode and debug log output |
| `services.http` | `false` | Enables the HTTP server |
| `services.shell` | `true` | Enables the shell |

## projectdev (project.n3)
| Key | Default | Description |
| --- | --- | --- |
| `name` | `pwd` | Project name, `a-z0-9._-` |
| `version` | `1.0.0` | Semantic Version |
| `dependsOn` | `[]` | Dependency packages (names from registry) |
| `pyPackages` | `[]` | PyPI dependencies (names from PyPI) |
