## DESCRIPTION

This method creates a task which will run a given _function_ and inserts it in the kernel scheduler, handled by the kernel main process.
It returns the pointer to the _task object_ created and the task's ID number in the scheduler.


## SYNTAX

`local <task_object>, <task_number> = ams:exec(<function_to_call>, <task_description>, [<loop_queue>], [<opt_param>])`

### PARAMETERS
* `<funtion_to_call>` - the pointer to the _function_ that will be called at each iteration;
* `<task_description>` - a string containing the name that will appear in the status informations;
* `[<loop_queue>]` - optional, the background loop where the task should be inserted, it defaults to `ams.C.FRAME_LOOP`; (see [ams.core.kernel](https://github.com/CaptainSpauldings/AMS-Doc/wiki/ams.core.kernel#provides))
* `[<opt_param>]` - optional, custom data to by used in the _function_ body.

### RETURNS
* `<task_object>` - a pointer to the _task object_; (see [core.class.task](https://github.com/CaptainSpauldings/AMS-Doc/wiki/core.class.task))
* `<task_number>` - the task's unique identification number.

### REQUIRE

* `require('ams')`

## TASK OBJECT METHODS

| <task_object> | | |
|-:|:-:|:-|
| exec() | _method_ | executes the function (typically used by the kernel scheduler) |
| kill() | _method_ | kill it self |
| pause() | _method_ | pauses the task indefinitively |
| resume() | _method_ | resumes the execution once paused |
| hi_priority() | _method_ | sets the process as 'hi-priority' |
| low_priority() | _method_ | sets the process as 'low-priority' |
| set_queue(<queue>) | _method_ | move the process to the give <queue> (see [kernel constants](https://github.com/CaptainSpauldings/AMS-Doc/wiki/ams.core.kernel#provides)) |
| set_parms(<value>) | _method_ | sets the `parm` variable to <value>. |
| parm | _variable_ | can hold any kind of user value or array |


## EXAMPLES

```lua
require('ams')

local function my_funct(self)
	print("Hello world.")
	self:kill()
end

local my_task = ams:exec(my_funct, "My Test Function")
```

```lua
require('ams')

local function my_funct(self)
	print("Hello world.")
	self:kill()
end

local function repetitive_task(self)
 	-- the following task will be executed every second, unless killed
	ams:exec(my_funct, "My Test Function", ams.C.OFTEN_LOOP)
end

-- the task will be executed every 10 seconds
ams:exec(repetitive_task, "My Neverending Loop", ams.C.SOMETIMES_LOOP)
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