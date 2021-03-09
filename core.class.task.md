## DESCRIPTION

The _task class_ is used by the kernel scheduler to manage the background processes handled.

## STRUCTURE
| `core.class.task.` | type | description |
|-:|:-:|:-|
| **PUBLIC** | | |
| `exec()` | _method_ | Executes the task's function |
| `kill()` | _method_ | Kills itself |
| `pause()` | _method_ | Pauses itself until resumed or killed |
| `resume()` | _method_ | Resumes after pause |
| `hi_priority()` | _method_ | Set as hi-priority tasks |
| `low_priority()` | _method_ | Set as low-priority task |
| `set_queue(queue)` | _method_ | Move itself to another queue |
| `set_arg(<el>)` | _method_ | Sets the `arg` variable to <el> |
| `arg` | _variable_ | Holds any kind of user value or array |
| **PRIVATE** | | |
| `funct(self)` | _function_ptr_ | The function that this task calls |
| `queue` | _number_ | The current queue for this task |
| `queue_order` | _number_ | Position in queue during last execution |
| `queue_stats` | _array_ptr_ | |
| `kill_flag` | _bool_ | Task set to be removed |
| `sleeping_flag` | _bool_ | Task set to be sleeping |
| `priority_flag` | _bool_ | Task set to hi priority |
| `error_flag` | _bool_ | Last execution encountered an error |
| `error_cnt` | _number_ | Total number of consecutive execution's errors |
| `error_limit` | _number_ | Maximum number errors before process is killed |
| `calls` | _number_ | Number of times this task has been called |
| `cpu_time` | _number_ | The CPU time of last execution |
| `max_cpu_time` | _number_ | The maximum time spent for an execution |
| `total_cpu_time` | _number_ | Sum of total CPU time spent |
| `_super_max_cpu_time` | _number_ | |
