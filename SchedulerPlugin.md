SchedulerPlugin is the primary class included in CherrypyScheduler. This class listens to signals from Cherrypy and contains an interface to access all ScheduledTask objects.


# Creating an instance

To create an instance of SchedulerPlugin:

    SchedulerPlugin(bus, record_handler=_Record, record_file=None)

Input:
> `bus` obj: instance of `cherrypy.engine`.
>
> `record_handler` object: class to handle read/write of record data.
>
> `record_file` str: path to task record file. Only effective with default record_handler.
    
SchedulerPlugin requires an instance of the cherrypy engine to be passed as the first arg. Typically passing `cherrypy.engine` is sufficient.

SchedulerPlugin keeps a record of each task and the last time it was executed. This is done so that tasks can be assigned a start time relative to the start of the cherrypy server without being skipped over if the server is rebooted before the the interval has elapsed. You may also wish to have access to this information elsewhere in your application.

For this reason you may pass the `record_handler` argument. This must be a class instance or a class with staticmethods of both `read()` and `write()`. See the [_Record](https://github.com/sawyersteven/CherrypyScheduler/wiki/Record) link in the sidebar for more information.

If you choose to use the built-in record handler you may specify a file path in which to keep the record. The built-in `_Record` class writes a JSON object to a text file in the same location as `cherrypyscheduler.py` but you may change this to any location you have read and write access to. This argument only affects the default record handler.

### Methods

Generally there is no need to interact directly with the SchedulerPlugin instance except to create new tasks. Cherrypy emits signals to all plugins to start, stop, or restart as needed. Should you need to start, stop, or restart all tasks at once you may do so using methods of the same name.

#### `start()`
&emsp;Starts all timers for tasks with `autostart=True`. Tasks with autostart disabled must be started individually.

---

#### `stop()`
&emsp;Stops all timers for all tasks. Tasks currently being executed are allowed to finish.

---

#### `restart()`
&emsp;Restarts all timers for all tasks using their initial parameters and ignoring all changes made with `ScheduledTask.reload()`

---

#### `SchedulerPlugin.ScheduledTask(hour, minute, interval, task, auto_start=True, name=None)`

A method to create a new instance of `SchedulerPlugin.__ScheduledTask` In order to have tasks listen to signals you must create tasks using the `SchedulerPlugin.ScheduledTask` method rather than directly instantiating a `SchedulerPlugin.__ScheduledTask` class.

See the [ScheduledTask](https://github.com/sawyersteven/CherrypyScheduler/wiki/ScheduledTask) link in the sidebar for a full description of the arguments, properties, and methods.


### Properties

#### `SchedulerPlugin.record`

Dict containing the names and last execution times of every task. This is representative of the data written to and read from `record_handler`

It will be formatted as such:

    {'Log Task':
        {'last_execution': '2018-01-01 12:34:56'},
     'Backup Database':
        {'last_execution': '2018-01-01 21:01:21'}
    }


---

#### `SchedulerPlugin.task_list`

Dict containing the names and instances of every task. This allows you to directly access the instance of `ScheduledTask` in order to stop, reload, or otherwise manipulate their state.

It will be formatted as such:

    {'Log Task': <SchedulerPlugin.__ScheduledTask object at 0x00000000>,
     'Backup Database': <SchedulerPlugin.__ScheduledTask object at 0x00000000>
    }
   
---
 
#### `SchedulerPlugin.record_handler`

Simply a reference to `record_handler` as passed when creating a `SchedulerPlugin` instance.

    