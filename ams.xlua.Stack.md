## DESCRIPTION

Implements a LIFO stack class, providing the handling methods.

## USAGE

`local Stack = require('ams.xlua.Stack')`

Defines a local `Stack` constructor.

### PROVIDES

* `Stack(size)` - Creates a new stack object of given size and returns it

### STACK CLASS

| | type | description |
|-:|:-:|:-|
| | | |
| `<Stack>()` | _method_ | Sames as `<Stack>:pop()` |
| `<Stack>(el)` | _method_ | Sames as `<Stack>:push(el)` |
| `<Stack>:pop()` | _method_ | Pop an element from the stack |
| `<Stack>:push(el)` | _method_ | Push an element to the stack |
| `<Stack>:ipairs([idx])` | _method_ | Returns a index-value pair at each iteration, starting from the given index |
| `<Stack>:rev_ipairs([idx])` | _method_ | Returns a index-value pair in reverse order at each iteration, starting from the given index |
| `<Stack>:pairs([idx])` | _method_ | Sames as `<Stack>:ipairs([idx])` |
| `<Stack>:rev_pairs([idx])` | _method_ | Sames as `<Stack>:rev_ipairs([idx])` |
| `<Stack>:max([num])` | _method_ | Returns the biggest value in the stack or in the first `num` elements |
| `<Stack>:min([num])` | _method_ | Returns the smallest value in the stack or in the first `num` elements |
| `<Stack>:sum([num])` | _method_ | Returns the sum of all the values in the stack or of the first `num` elements |
| `<Stack>:average([num])` | _method_ | Returns the average of all the values in the stack or of the first `num` elements |
| | | |
| `<Stack>.last` | _read_only_ | Index of the last element of the stack |
| `<Stack>.size` | _variable_ | Dimension of the stack |

### RETURNS

Nothing.

### DEPENDANCIES

None.
