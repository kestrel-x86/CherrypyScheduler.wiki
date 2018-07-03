`ScheduledTask` represents every task created for the `SchedulerPlugin`. This includes methods for interacting with the timer, target method, and execution times.

In order to have tasks listen to signals you must create tasks using the `SchedulerPlugin.ScheduledTask` method rather than directly instantiating a `SchedulerPlugin.__ScheduledTask` class.

# Creating a ScheduledTask

To create a task call `SchedulerPlugin.ScheduledTask(hour, minute, interval, task, auto_start=True, name=None)`

Input:
> `hour`: int representing the hour from which to start counting intervals
> 
> `minute`: int representing the minute from which to start counting intervals
> 
> `interval`: int representing the number of seconds to wait between calling `task`
> 
> `task`: function to call after each `interval` has elapsed
> 
> `auto_start`: bool whether to activate this task with Cherrypy's start signal. Generally this will be True unless you 
want to leave tasks disabled in order to enable them later without restarting the server
> 
> `name`: str representing a human-readable name for the task. This is what will be used in `ScheduledTask.record` and `ScheduledTask.task_list`. If not passed the default name will be the name of the function passed as `task`.

   

## Methods

The suggested way to call methods for a task is using `SchedulerPlugin.task_list['task_name'].<function>()`

#### `start()`
&emsp;Starts the timer for the task based on the `hour`, `minute`, and `interval` passed when creating the task

---

#### `stop()`
&emsp;Cancels the timer for the task and stops all future executions. Will not stop a task that is currently being executed and will allow it to finish.

---

#### `reload(hr, min, interval, autostart=True)`
&emsp;Reconfigures the Timer using new start times and interval.

Input:
> `hr` int: hour to begin counting intervals
> 
> `min` int: minute to begin counting intervals
> 
> `interval` int: seconds to wait between calling task function
> 
> `autostart` bool: starts timer immediately

Output:
> bool: if task was able to be reloaded with new parameters

---

#### `restart()`
&emsp;Resets the timer to the original arguments passed when creating the task. This ignores any changes made with `reload()`.

#### `now()`
&emsp;Bypass timer and execute task function immediately. Calling `now()` will start the next `interval` immediately. A task that has been stopped will not be started, but the task will be called. If a task is already being executed a `TimerConflictError` exception will be raised.

Output:
> str: timestamp of last execution time

## Properties
All properties should be considered read-only, and modified only though `reload()` or a new instance of `ScheduledTask`. Modifying these properties may cause unpredictable behavior.

> `name` str: representing a human-readable name for the task.
> 
> `interval` int: representing the number of seconds to wait between calling `task`.
> 
> `running` bool: if assigned task is currently being executed.
> 
> `last_execution` str: of the timestamp for the last execution of `task`.
> 
> `next_execution` obj: datetime.datetime of next execution time.next_execution (obj): datetime.datetime obj of next execution
