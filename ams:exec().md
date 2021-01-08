## SYNTAX

`local <task_object>, <task_number> = ams:exec(<function_to_call>, <task_description>, [<loop_queue>], [<opt_param>])`

Where:
* `<funtion_to_call>` - the pointer to the function that will be called at each iteration;
* `<task_description>` - a string containing the name that will appear in the status informations;
* `<loop_queue>` - the background loop where the task should be inserted, it defaults to `ams.C.FRAME_LOOP`; (see [ams.core.kernel](https://github.com/CaptainSpauldings/AMS-Doc/wiki/ams.core.kernel))
* `<opt_param>` - optional parameter that can be used by the function called.

Returns:
* `<taks_object>` - a pointer to the task object;
* `<task_number>` - the task's unique identification number.

