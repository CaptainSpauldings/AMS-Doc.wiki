## DESCRIPTION

Implements constants variables. Each key of the constants object can be written only once during the initialization and can not be modified any more.

## USAGE

`require('ams.lua_extended.constants')`

Defines a global `constats` constructor.

### PROVIDES

* `constants(array)` - Creates a new `constants` object and returns it;

### CONSTANTS CLASS

| | type | description |
|-:|:-:|:-|
| | | |
| `<constants>:pairs()` | _iterator_ | Returns a key-value pair at each iteration |
| | | |
| `<constants>.<key>` | _write_once_ | The constant variable |


### RETURNS

Nothing.

### DEPENDANCIES

None.
