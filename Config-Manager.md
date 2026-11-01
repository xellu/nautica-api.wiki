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
                .add("feature.enable", True, comment="Enable this feature")
                .build()
        )
```

> Use `Config.New()` for your own config files, and `Config.Update()` when 
> adding keys to an existing one like `nautica`.

# Built-in Config Reference
## nautica (config.n3)
| Key | Default | Description |
| --- | --- | --- |
| `nautica.debug` | `false` | Enables debug mode and debug log output |
| `services.http` | `false` | Enables the HTTP server |
| `services.shell` | `true` | Enables the shell |

## http (config/http.toml)
| Key | Default | Description |
| --- | --- | --- |
| `host` | `127.0.0.1` | Use `0.0.0.0` to expose your app, `127.0.0.1` to keep local |
| `port` | `8100` | Port to host the app on |
| `request.realIPHeader` | `""` | Header containing the real client IP (e.g. `X-Real-IP`) when behind a proxy; empty uses the requesting machine's IP |
| `request.logSuccessful` | `true` | Log all successful requests; disable to only log errors (faster) |
| `request.includeSchema` | `true` | Include the request schema in error replies |
| `plugins.openapi` | `false` | Auto-generate OpenAPI docs on start |
| `plugins.websockets` | `false` | Enable [WebSocket](https://github.com/xellu/nautica-api/wiki/Builtin-Services---WebSockets) support |
| `plugins.rpc` | `false` | Enable [RPC](https://github.com/xellu/nautica-api/wiki/Builtin-Services---RPC) over WebSockets |
| `static.enabled` | `false` | Serve static files from a directory |
| `static.endpoint` | `/static` | Endpoint the static directory is served on |
| `static.directory` | `/path/to/directory` | Directory to serve |
| `openapi.path` | `/path/to/file.yaml` | Relative path to save the OpenAPI YAML to |
| `openapi.title` | `Nautica API` | Name shown in the docs |
| `openapi.version` | `1.0.0` | API version |
| `openapi.servers` | `[{url = "http://127.0.0.1", description = "Development"}]` | API hosts |
| `rpc.endpoint` | `/rpc` | WebSocket endpoint the RPC is hosted on |
| `rpc.generateTo` | `[]` | Paths to generate RPC clients to on start (`.ts` / `.py`) |
| `cors.*` | | See [CORS](https://github.com/xellu/nautica-api/wiki/Builtin-Services---HTTP#cors) |

## shell (config/shell.toml)
| Key | Default | Description |
| --- | --- | --- |
| `systemdMode` | `false` | Disables console input, to work as a systemd service |
| `gui.enabled` | `false` | Use the textual TUI renderer |
| `gui.theme` | `frost` | `frost`, `catppuccin`, `nord`, `gruvbox`, `tokyo-night`, `textual-dark`, `solarized-light`, `atom-one-dark`, `atom-one-light` |
| `gui.home.logScroll` | `true` | Show the log scroll on the TUI home screen |
| `gui.home.threadList` | `true` | Show the thread list on the TUI home screen |

## projectdev (project.n3)
| Key | Default | Description |
| --- | --- | --- |
| `name` | `pwd` | Project name, `a-z0-9._-` |
| `version` | `1.0.0` | Semantic Version |
| `dependsOn` | `[]` | Dependency packages (names from registry) |
| `pyPackages` | `[]` | PyPI dependencies (names from PyPI) |
