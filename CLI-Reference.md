https://github.com/xellu/nautica-api/tree/main/nautica/cli

Nautica 3 comes with a built-in CLI for managing your projects

> **Note:** `napi` is an alias for `nautica`, and can be used interchangeably 

# Quick Start
```bash
nautica create my-project
cd my-project
nautica run
```

To set up an existing project:
```bash
cd my-project
nautica install
nautica run
```

# Commands
## create
- Usage: `nautica create <name> [--demo]`

Creates a new Nautica3 project in a new directory with the given name.
**Generated project tree:**
```js
new-project/
├── src/
│   └── http/ //feel free to delete if not needed
├── plugins/
├── config/
├── .logs/
├── config.n3
├── package.n3
└── .gitignore
```

After creating a project, `cd` into it and run `nautica run .` to start it.
> If ran with `--demo` flag, the HTTP server will be enabled automatically, and example routes will be created.

## install
- Usage: `nautica install [package]` (or `nautica i [package]`)

Installs a specified package from the package registry

**OR**

Checks that all packages are installed, needed config files are present, `onInstall()` on all registered services and creates any missing configs.

> Should be ran after cloning an existing N3 project, or after adding new services.

## uninstall
- Usage: `nautica uninstall <package>`

Removes a specified package from the project

## run
- Usage: `nautica run [path]`

Starts a Nautica3 project.