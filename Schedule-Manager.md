The scheduler lets you run functions at a later time, on a repeating 
interval, or at a specific timestamp.

```py
from nautica import Scheduler
```


# Running a Function Later
Use `Scheduler.RunIn()` to run a function after a delay (in seconds):

```py
Scheduler.RunIn(my_function, 5)        # run in 5 seconds
Scheduler.RunIn(my_function, 0.5)      # run in 500ms
```
