https://github.com/xellu/nautica-api/tree/main/nautica/services/eventer

Nautica provides a lightweight event system via the `EventManager` class.
It allows you to register synchronous and asynchronous listeners, emit events, and attach global callbacks.

# Features
- Register event listeners via decorators (`on`, `listen`, `observe`)
- Global listeners with `listen_all`
- Emit events synchronously (`signal`/`emit`) or asynchronously (`signal_async`/`emit_async`)
- Optional `bounce` mode to warn if events are emitted with no listeners
- Built-in events for shutdown, crashes, and ready state

# Usage
## Creating an Event Manager
```py
from nautica.services.eventer import EventManager

Eventer = EventManager(bounce=True)
```
- `bounce`(bool, optional): If `True`, events emitted with no listeners will give feedback.

## Registering Listeners
### Normal Listener
```py
@Eventer.on("user.join")
def greet_user(username):
    print(f"Welcome {username})
```
Following aliases: `listen`, `observe` - can also be used, instead of `on`.

### Global Listener
```py
@Eventer.listen_all
def catch_all(event_name, *args, **kwargs):
    print(f"Event {event_name} triggered with args {args} and kwargs {kwargs}")
```
> Avoid global listeners with duplicate names, as they may overwrite each other.

## Emitting Events
```py
Eventer.emit("user.join", "Martin")
#alias: Eventer.signal
```
When using `bounce` mode, it'll return `True` if an event was emitted, and `False` if no listener was found. With bounce mode disabled, it'll always return `True`.

## Removing Listeners
```py
Eventer.detach("user.join", greet_user)
```
Removes the function `greet_user` from the `user.join` event.

# Built-in Events
You can access the built-in eventer from `nautica.api`:
```py
from nautica.api import Eventer
```
With this, you can listen for internal events, such as: `ready`, `shutdown`, `shutdown.force`, `shutdown.crash`

```py
@Eventer.on("shutdown")
def shutdown_my_service(reason: str = None):
    do_something()
```

## Event List
Event ID | Description
---------|------------
`error` | Triggered when an exception occurs in the framework. Parameters: `error (Exception)`, `source (str)`, `message (str)`, `fatal (bool)`
`shutdown` | Clean shutdown event. Parameter: `reason`
`shutdown.force` | Forced shutdown event. Parameter: `reason` 
`shutdown.crash` | Triggered on fatal crashes. Parameter: `reason`
`ready` | Triggered when the core is initialized and ready
