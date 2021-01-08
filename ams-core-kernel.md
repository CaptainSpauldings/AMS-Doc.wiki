## DESCRIPTION

The kernel contains the core functions needed to execute and handle the background tasks.

It provides the following public funtions:
* ams:exec()
* ams:kill()
* ams:pause()
* ams:resume()


## SYNTAX

`<task_object>, <task_number> = ams:exec(<function_to_call>, <task_description>, [<loop_queue>], [<opt_param>])`

`ams:kill(<task_number>)`

`ams:pause(<task_number>)`

`ams:resume(<task_number>)`