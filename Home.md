# Nautica V3

Nautica V3 _(or N3)_ is a backend platform for Python. It gives you a managed runtime environment with a service registry, lifecycle system, CLI, and built-in 
tools, saving you time from putting your app together and more time building it.

# What's Included
- **Service Registry** with dependency resolver
- **Lifecycle hooks** for install, start and shutdown
- TOML **Config system** with key management
- **Logger** with file output and memory
- **Shell** for interacting with services
- **TUI** for live logs, thread and worker inspection _(optional)_
- **Plugin system** for extending projects without modifying core code
- Many Built-in **Services**, including **HTTP API**

***

# Installation

You can install using pip from PyPI:
```bash
pip install nautica
```

To create a new project, simply run
```bash
nautica create my-project
cd my-project
nautica run
```
> Learn how to use the CLI here: https://github.com/xellu/nautica-api/wiki/CLI-Reference