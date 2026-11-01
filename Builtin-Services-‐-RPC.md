https://github.com/xellu/nautica-api/tree/main/nautica/services/builtins/rpc

The RPC service lets clients call Python functions on the server over a WebSocket connection. It is provided by `napi.rpc` and built on top of the [WebSocket API](https://github.com/xellu/nautica-api/wiki/Builtin-Services---WebSockets), and can generate typed TypeScript and Python clients for you.

```py
from napi.rpc import RPC
```

# Enabling
RPC is disabled by default. Enable it in `config/http.toml`:

| Key | Default | Description |
| --- | --- | --- |
| `plugins.rpc` | `false` | Enable remote function calls using websockets |
| `rpc.endpoint` | `/rpc` | WebSocket endpoint the RPC is hosted on |
| `rpc.generateTo` | `[]` | List of paths to auto-generate client files to on start (relative to the app path); language is picked by file extension (`.ts` or `.py`) |

```toml
[plugins]
rpc = true

[rpc]
endpoint = "/rpc"
generateTo = ["../frontend/src/lib/client.ts", "client.py"]
```

> The RPC service depends on `WebSocket`, so the WebSocket service must be available.

# Namespaces
Functions are defined in `.py` files under `src/rpc/`. Each file is a *namespace*, named after its path, with each path segment capitalized and joined together:

| File | Namespace |
| --- | --- |
| `src/rpc/users.py` | `Users` |
| `src/rpc/api/auth.py` | `ApiAuth` |
| `src/rpc/api/+root.py` | `Api` |

`+root.py` acts as the index file for a directory.

# Exposing Functions
Decorate a function with `@RPC.Expose()` to make it callable. Both sync and `async` functions are supported.

```py
from napi.rpc import RPC

@RPC.Expose()
def add(a: int, b: int) -> int:
    return a + b

@RPC.Expose()
async def greet(name: str, greeting: str = "Hello") -> str:
    return f"{greeting}, {name}!"
```

- Parameters with a default value (or keyword-only parameters) are treated as `kwargs`, the rest as `args`.
- `*args` and `**kwargs` are **not** allowed and raise a `TypeError` at startup.
- Function names must be unique within a namespace.
- Type hints are used for client generation only; arguments are **not** validated against them at runtime. Return values must be JSON-serializable.

# Protocol
Calls are made by sending a `call` packet to the RPC endpoint (see [Packet Structure](https://github.com/xellu/nautica-api/wiki/Builtin-Services---WebSockets#packet-structure)).

```jsonc
// Request
{
    "id": "call",
    "data": {
        "ref": "abc123",        // Unique id for this call (3-32 characters), echoed back in the reply
        "namespace": "Users",
        "func": "greet",
        "args": ["Martin"],     // Must be a list
        "kwargs": {"greeting": "Hi"} // Must be an object
    }
}
```
All four of `namespace`, `func`, `args` and `kwargs` are required.

```jsonc
// Success
{ "id": "call", "data": { "output": "Hi, Martin!", "ref": "abc123" } }

// Failure
{ "id": "error", "data": { "details": "Function not found", "ref": "abc123" } }
```

| Error details | Cause |
| --- | --- |
| `Malformed function call, '<key>' is missing` | A required key is missing |
| `Malformed function call, args is not a list` | `args` has the wrong type |
| `Malformed function call, kwargs is not a dict` | `kwargs` has the wrong type |
| `No such namespace found` | Unknown namespace |
| `Function not found` | Unknown function in the namespace |
| `Function failed to execute` | The function raised an exception (logged on the server) |

If `ref` is missing or not a string of 3-32 characters, the connection is closed.

# Client Generation
Nautica can generate a typed client for all namespaces. Type hints are converted to the target language, and anything not representable in JSON becomes `any`.

- Automatically on start, using `rpc.generateTo`
- Manually, using the `rpcgen` shell command

```
rpcgen ../frontend/src/lib/client.ts
rpcgen client.py
```
Only `.ts` and `.py` extensions are supported. The generators are AI generated, so review the output before relying on it.

# Shell Commands
Available when the [Shell](https://github.com/xellu/nautica-api/wiki/Builtin-Services---Shell) service is enabled:

| Command | Description |
| --- | --- |
| `lsrpc` | Lists all namespaces with their functions, type hints, args and kwargs |
| `rpcgen <path>` | Generates a typed client at `path`; language is picked by extension (`.ts` or `.py`) |
