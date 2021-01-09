## DESCRIPTION

The _task class_ is used by the kernel scheduler to manage the background processes handled.

## STRUCTURE
| core.class.task. | | |
|-:|:-:|:-|
| exec | _method_ | public |
| kill | _method_ | public |
| pause | _method_ | public |
| resume | _method_ | public |
| hi_priority | _method_ | public |
| low_priority | _method_ | public |
| set_queue | _method_ | public |
| set_parms | _method_ | public |
| parm | _variable_ | public |
| | | |
| funct | _function_ptr_ | private |
| terminate | _function_ptr_ | private |
| queue | _number_ | private |
| queue_order | _number_ | private |
| queue_stats | _array_ptr_ | private |
| kill_flag | _bool_ | private |
| sleeping_flag | _bool_ | private |
| priority_flag | _bool_ | private |
| calls | _number_ | private |
| cpu_time | _number_ | private |
| max_cpu_time | _number_ | private |
| total_cpu_time | _number_ | private |
| _super_max_cpu_time | _number_ | private |
