## DESCRIPTION

This method kills the task referenced by the given _<task_ID>_ and frees it from the scheduler.


## SYNTAX

`ams:kill(<task_ID>)`

### PARAMETERS

* `<task_ID>` - the scheduler's ID of the task.

### RETURNS

None.

### REQUIRES

* `require('ams')`

## EXAMPLES

```lua
require('ams')

local function my_funct(self)
	print("Hello World!")
end

local function my_other_funct(self)
	if self.parm.count > 0 then
		self.parm.count = self.parm.count - 1
		return
	end

	ams:kill(self.parm.slaveID)	--> kills the slave process, referenced by ID
	self:kill()			--> kills itself
end

local _, slaveID = ams:exec(my_funct, "My test function")
ams:exec(my_other_funct,"My other test function", ams.C.OFTEN, {count = 20, slaveID = slaveID})
```