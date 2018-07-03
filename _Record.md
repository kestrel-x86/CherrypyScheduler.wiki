## _Record

In `cherrypyscheduler`, `_Record` is a private class that simply acts as a namespace to hold two functions: `read()` and `write()`

A custom record handler may be used by passing a similar class or instance as `record_handler` when starting `SchedulerPlugin`. This can be useful when storing the task record in a database.

`_Record` uses a simple `threading.Lock` to ensure the output file is not corrupted.

#### Methods

##### `read()`
&emsp;Reads the task record from the `tasks_file`. If the task_file does not exist one will be created.

Output:
> dict: names and timestamps identical to `SchedulerPlugin.record`

---

##### `write(name, le)`
&emsp;Writes a task's last execution time to the `tasks_file`.

Input:
> `name` str: human-readable name of the task.
> `le` str: timestamp of the last execution