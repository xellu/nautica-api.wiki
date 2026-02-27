https://github.com/xellu/nautica-api/tree/main/nautica/services/shell

Nautica provides a built-in shell service via the `ShellService` class.
It acts as a **command bus**, allowing commands to be registered and executed either via the interactive shell, programmatically, or through internal event triggers.

# Features
- Register commands with decorators (`ShellCommand`) or `register_command`
- Run commands synchronously via `Core.Shell.send_command()`
- Supports arguments and flags (`command arg --flag`)
- Built-in logging of command execution
- Optional interactive loop (CLI) if `framework.systemd` is disabled
- Thread-safe execution

# Usage
## Accessing the Shell
You can use the shell using `Services.RemoteAccess`, via the CLI, or using code:
```py
from nautica import Core

Core.Shell.send_command("help")
Core.Shell.send_command("stop --force")
```
By using `CTRL+C` in the CLI, you can trigger a server shutdown.

## Registering Commands
**Using `ShellCommand` Decorator**
```py
from nautica.services.shell.descriptor import ShellCommand

@ShellCommand("greet", "Greets a user", "greet <username>")
def greet_user(username: str):
    print(f"Hello {username}!")
```

**Using `register_command` method**
```py
from nautica.services.shell import Core
def greet(username):
    print(f"Hi {username}")

Core.Shell.register_command(greet, "greet", "Greets a user", "greet <username>")
```

- Both approaches automatically register the command in the internal eventer `ShellBus`.
- Commands support **positional arguments** and **flags** (e.g. `--force`)

# Notes
- The shell service runs in a **separate thread**, so it won’t block other services.
- Interactive input is disabled if `framework.systemd` is enabled.
- The internal event system (`ShellBus`) allows other services to hook commands programmatically.
- Command registration through `ShellCommand` automatically hooks into the shell’s event bus.
