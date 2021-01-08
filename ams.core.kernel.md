### DESCRIPTION

The kernel contains the core functions needed to execute and handle the background tasks.

It provides the following public funtions:
* `ams:exec()` - creates a task object to execute a function in background.
* `ams:kill()` - kills an existing task.
* `ams:pause()` - pauses a running task, putting it in 'sleep' status.
* `ams:resume()` - resumes sleeping task.


# ams:exec()

### SYNTAX
`<task_object>, <task_number> = ams:exec(<function_to_call>, <task_description>, [<loop_queue>], [<opt_param>])`


`ams:kill(<task_number>)`

`ams:pause(<task_number>)`

`ams:resume(<task_number>)`