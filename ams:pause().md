## DESCRIPTION

This method pauses the task referenced by the given _<task_ID>_ idefinitively. It can be resumed with [ams:resume()](https://github.com/CaptainSpauldings/AMS-Doc/wiki/ams:resume()).


## SYNTAX

`ams:pause(<task_ID>)`

### PARAMETERS

* `<task_ID>` - the scheduler's ID of the task.

### RETURNS

None.

### REQUIRES

* `require('ams')`

## EXAMPLES

```lua
require('ams')

function my_funct(self)
	print("Hello World!")
end

function my_other_funct(self)
	if self.parm.count == 20 then
		ams:pause(self.parm.slaveID)	--> pauses the slave process, referenced by ID
	elseif self.parm.count == 10 then
		ams:resume(self.parm.slaveID)	--> resumes the slave process, referenced by ID
	elseif self.parm.count < 1 then
		ams:kill(self.parm.slaveID)	--> kills the slave process, referenced by ID
		self:kill()			--> kills itself
	end

	self.parm.count = self.parm.count - 1
end

local _, slaveID = ams:exec(my_funct, "My test function")
ams:exec(my_other_funct,"My other test function", ams.C.OFTEN, {count = 30, slaveID = slaveID})
```