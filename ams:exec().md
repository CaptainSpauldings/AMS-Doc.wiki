## DESCRIPTION

This method creates a task, which will run a given _function_, and inserts it in the kernel queue, handled by the kernel main process.
It returns the pointer to the _task object_ created and the task's ID number in the queue.


## SYNTAX

`<task>, <ID> = ams:exec(<function_to_call>, <description>, [<loop_queue>], [<opt_param>])`

### PARAMETERS
* `<funtion_to_call>` - the pointer to the _function_ that will be called at each iteration;
* `<description>` - a string containing the name that will appear in the status informations;
* `[<loop_queue>]` - optional, the background loop where the task should be inserted, it defaults to `ams.C.FRAME_LOOP`; (see [ams.C](https://github.com/CaptainSpauldings/AMS-Doc/wiki/ams.C))
* `[<opt_param>]` - optional, custom data to be used in the _function_'s body.

### RETURNS
* `<task>` - a pointer to the _task object_; (see [core.class.task](https://github.com/CaptainSpauldings/AMS-Doc/wiki/core.class.task))
* `<ID>` - the task's unique identification number.

### REQUIRES

* `require('ams')`

## TASK OBJECT METHODS

| | type | description |
|-:|:-:|:-|
| `<task>:exec()` | _method_ | Executes the function (typically used by the kernel scheduler) |
| `<task>:kill()` | _method_ | Kill it self |
| `<task>:pause()` | _method_ | Pauses the task indefinitively |
| `<task>:resume()` | _method_ | Resumes the execution once paused |
| `<task>:hi_priority()` | _method_ | Sets the process as 'hi-priority' |
| `<task>:low_priority()` | _method_ | Sets the process as 'low-priority' |
| `<task>:set_queue(queue)` | _method_ | Move the process to the give <queue> (see [kernel constants](https://github.com/CaptainSpauldings/AMS-Doc/wiki/ams.core.kernel#provides)) |
| `<task>:set_parms(value)` | _method_ | Sets the `parm` variable to <value>. |
| `<task>.parm` | _variable_ | Holds any kind of user value or array |


## EXAMPLES

```lua
require('ams')

local function my_funct(self)
	print("Hello world.")
	self:kill()		--> kills itself
end

local my_task = ams:exec(my_funct, "My Test Function")
```
  
```lua
require('ams')

local function my_funct(self)
	print("Hello world.")
	self:kill()		--> kills itself
end

local function repetitive_task(self)
	ams:exec(my_funct, "My Test Function", ams.C.OFTEN_LOOP)	--> every second
end

ams:exec(repetitive_task, "My Neverending Loop", ams.C.SOMETIMES_LOOP)	--> every 10 second
```
  
```lua
require('ams')

local function my_counter(self)
	if self.parm == 0 then
		print("Let's Start.")
	elseif self.parm == 10 then
		print("Ten.")
	elseif self.parm == 20 then
		print("Twenty.")
	elseif self.parm > 30 then
		self.kill()
	end
	self.parm = self.parm + 1
end

ams:exec(my_counter, "My Counter is counting...", ams.C.OFTEN_LOOP, 0)
```
  
```lua
require('ams')

local function slave_process(self)
	print("Hello World!")
end

local function master_process(self)
	if self.parm.count == 10 then
		self.parm.slave:pause()
	elseif self.parm.count == 20 then
		self.parm.slave:resume()
	elseif self.parm.count > 30 then
		self.parm.slave:kill()
		self:kill()
	end
	self.parm.count = self.parm.count + 1
end

local slave = ams:exec(slave_process, "Slave process", ams.C.FRAME_LOOP)
local master = ams:exec(master_process, "Master process", ams.C.OFTEN_LOOP, {count = 0, slave = slave})
```