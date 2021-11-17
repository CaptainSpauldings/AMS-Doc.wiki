## DESCRIPTION

Implements constants variables. Each key of the constants object can be written only once during the initialization and can not be modified any more.

## USAGE

`local Const = require('ams.xlua.Const')`

Defines a local `Const` constructor.

### PROVIDES

* `Const([array])` - Creates a new constants object and returns it;

### CONSTANTS CLASS

| | type | description |
|-:|:-:|:-|
| | | |
| `<ConstClass>:pairs()` | _iterator_ | Returns a key-value pair at each iteration |
| | | |
| `<ConstClass>.<key>` | _write_once_ | The constant variable |


### RETURNS

Nothing.

### DEPENDANCIES

None.
