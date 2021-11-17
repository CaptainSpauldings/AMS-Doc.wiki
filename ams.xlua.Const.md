## DESCRIPTION

Implements constants variables. Each key of the constants key can be written only once during the initialization, then it can not be modified anymore.

## USAGE

`local Const = require('ams.xlua.Const')`

Defines a local `Const` constructor.

### PROVIDES

* `Const([table])` - Creates a new constants table and returns it;

### CONSTANTS CLASS

| | type | description |
|-:|:-:|:-|
| | | |
| `<Const>:pairs()` | _iterator_ | Returns a key-value pair at each iteration |
| | | |
| `<Const>.<key>` | _write_once_ | The constant variable |


### RETURNS

Nothing.

### DEPENDANCIES

None.
