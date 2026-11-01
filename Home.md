Nautica V3 is a backend platform for Python. It gives you a managed runtime environment with a service registry, lifecycle system, CLI, and built-in 
tools, saving you time from putting your app together and giving you more time building it.

***

# Quick Reference

- [Service Registry](https://github.com/xellu/nautica-api/wiki/Service-Registry)
- Built-in Services
  - [HTTP API](https://github.com/xellu/nautica-api/wiki/Builtin-Services:-HTTP)
  - [WebSocket API](https://github.com/xellu/nautica-api/wiki/Builtin-Services:-WebSockets)
  - [RPC](https://github.com/xellu/nautica-api/wiki/Builtin-Services:-RPC)
  - [Shell](https://github.com/xellu/nautica-api/wiki/Builtin-Services:-Shell)
- Managers
  - [Log Manager](https://github.com/xellu/nautica-api/wiki/Log-Manager)
  - [Config Manager](https://github.com/xellu/nautica-api/wiki/Config-Manager)
  - [Schedule Manager](https://github.com/xellu/nautica-api/wiki/Schedule-Manager)
  - [Memory Manager](https://github.com/xellu/nautica-api/wiki/Memory-Manager)
- [Requirement Validators](https://github.com/xellu/nautica-api/wiki/Requirement-Validators)
- [CLI Reference](https://github.com/xellu/nautica-api/wiki/CLI-Reference)

***

# Installation

You can install using pip from PyPI:
```bash
pip install nautica
```

To create a new project, simply run
```bash
nautica create my-project --demo
cd my-project
nautica install
nautica run
```
*Remove the `--demo` flag if you want just the project layout*