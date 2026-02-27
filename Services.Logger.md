https://github.com/xellu/nautica-api/tree/main/nautica/services/logger

Nautica provides a built-in logging system via the `LogManager` class.
It supports log levels, colored console output, file persistence, and optional callbacks for custom log handling.

All logs are written to a file inside the `.logs/` directory.

# Features
- Multiple log levels (`INFO`, `OK`, `WARN`, `ERROR`, `CRITICAL`, `DEBUG`, `TRACE`)
- Colored outputs to console
- Automatic log file creation and writes
- Per-logger tagging (e.g. `Services.Config`)
- Debug logging accessible when `framework.devMode` is enabled in `nautica.config.json`
- Built-in table formatting util

# Usage
## Creating a Logger
```py
from nautica.services.logger import LogManager, LogLevel

logger = LogManager("MyService")
```
The `name` argument defines the tag shown in logs:
```
(27-02-2026 21:55:16) [MYSERVICE/OK] MyService initialized
```
You can define a minimum log level:
```py
logger = LogManager("MyService", level = LogLevel.WARN)
```
Only messages with a level >= `WARN` will be printed to console

## Basic Logging
Logging is pretty easy, as you can use the `log` method, but you'll need to provide `message` and `level`
```
logger.log("MyService is starting", LogLevel.INFO)
```
But even that can be simplified, by using the many built-in methods, such as: `info`, `warn`/`warning`, `ok`/`success`, `error`, `critical`/`fatal`, `debug`
```py
logger.info("MyService is starting")

myService.connect()
if myService.is_connected:
    logger.ok("MyService started")
    logger.debug("MyService App ID: %s", myService.appId) #you can use the C/Python printf formatting
    logger.debug("MyService Public Key: %pub_key%", pub_key=myService.publicKey) #or use %token% replacement formatting
else: 
    logger.error("Unable to start MyService")
```
When logging you can use 2 types of formatting (see debug prints above), first is the C's printf formatting (built-in into python), the second one is inspired by [PlaceholderAPI](https://placeholderapi.com). It is not recommended to use both at once. Additionally you can just use f-strings.

## Advanced Logging
### Tracing Exceptions
To log an error with stacktrace use the `trace` method:
```py
try:
    raise Exception("Example Error")
except Exception as e:
    logger.trace(e)
```
Output:
- Error description
- File, line, function and code which has triggered this exception
- Full traceback

### Tables
The logger has a simple table utility for a clean output of certain data
```py
table = logger.table() #create the table

table.labels(["Username", "Age"]) #this sets the column names

#add rows
table.row(["Martin", 26])
table.row(["Alex", 15])

table.display() #prints the table
# ^ you can set the log level by setting the 'level' property in the display call
```
Output:
```
(27-02-2026 22:34:14) [MYSERVICE/INFO] ┌---------┬-----┐
(27-02-2026 22:34:14) [MYSERVICE/INFO] | Username| Age |
(27-02-2026 22:34:14) [MYSERVICE/INFO] ├---------+-----┤
(27-02-2026 22:34:14) [MYSERVICE/INFO] | Martin  | 26  |
(27-02-2026 22:34:14) [MYSERVICE/INFO] | Alex    | 15  |
(27-02-2026 22:34:14) [MYSERVICE/INFO] └---------┴-----┘
```

### Object Inspection
The `dir` method is a debug utility that logs all attributes of a given object. It is primarily intended for development and inspection.
```py
class User:
    name = "Martin"
    age = 26

logger.dir(User)
```
Output:
```
(27-02-2026 22:34:14) [MYSERVICE/DEBUG] User.name = Martin
(27-02-2026 22:34:14) [MYSERVICE/DEBUG] User.age = 26
```
The output is only available with `framework.devMode` enabled, as it uses the `DEBUG` level. Skips `__globals__` and `__builtins__`

# Log Levels
Level      | Value | Description
---------- | ------| -----------
DEBUG      | 10    | Debug messages (available only if `framework.devMode` is enabled)
TRACE      | 11    | Detailed trace output
INFO       | 20    | General informational messages
OK         | 21    | Successful operation
WARN       | 30    | Warning messages
ERROR      | 40    | Error messages
CRITICAL   | 41    | Fatal errors
SILENT     | -999  | A message only shown in the log file, without any console output
ALL        | -1    | Only used for setting a level in LogManager initialization
NONE       | 999   | Only used for setting a level in LogManager initialization