### DESCRIPTION

The kernel contains the core functions needed to execute and handle the background tasks.

Provides the following public functions:
* [ams:exec()](https://github.com/CaptainSpauldings/AMS-Doc/wiki/ams:exec()) - creates a task object to execute a function in background.
* [ams:kill()](https://github.com/CaptainSpauldings/AMS-Doc/wiki/ams:kill()) - kills an existing task.
* [ams:pause()](https://github.com/CaptainSpauldings/AMS-Doc/wiki/ams:pause()) - pauses a running task, putting it in 'sleep' status.
* [ams:resume()](https://github.com/CaptainSpauldings/AMS-Doc/wiki/ams:resume()) - resumes sleeping task.

Provides the following variables which are intended as constants:
* `ams.C.FRAME_LOOP`
* `ams.C.DRAW_LOOP`
* `ams.C.OFTEN_LOOP`
* `ams.C.SOMETIMES_LOOP`
* `ams.C.GUI_LOOP`
* `ams.C.EXIT_LOOP`

It also provides variable with general informations about the package:
* `ams.version` - contains the actual version of AMS
* `ams.stage` - a string that indicates the current development stage


### USAGE

`local <core> = require('ams.core.kernel')`

Initializes the a global array called '`ams`' which contains all the data and the methods for the kernel handling.
It returns a pointer to the internal data structure, `<core>`, which is used by other modules to expands the kernel's functionalities.





# ams:exec()

### SYNTAX
`<task_object>, <task_number> = ams:exec(<function_to_call>, <task_description>, [<loop_queue>], [<opt_param>])`


`ams:kill(<task_number>)`

`ams:pause(<task_number>)`

`ams:resume(<task_number>)`