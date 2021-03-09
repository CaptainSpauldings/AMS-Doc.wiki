## DESCRIPTION

Implements a LIFO stack class, providing the handling methods.

## USAGE

`require('ams.lua_extended.stack')`

Defines a global `stack` constructor.

### PROVIDES

* `stack(size)` - Creates a new `stack` object of given size and returns it

### STACK CLASS

| | type | description |
|-:|:-:|:-|
| | | |
| `<stack>()` | _method_ | Sames as `<stack>:pop()` |
| `<stack>(el)` | _method_ | Sames as `<stack>:push(el)` |
| `<stack>:pop()` | _method_ | Pop an element from the stack |
| `<stack>:push(el)` | _method_ | Push an element to the stack |
| `<stack>:ipairs([idx])` | _method_ | Returns a index-value pair at each iteration, starting from the given index |
| `<stack>:rev_ipairs([idx])` | _method_ | Returns a index-value pair in reverse order at each iteration, starting from the given index |
| `<stack>:pairs([idx])` | _method_ | Sames as `<stack>:ipairs([idx])` |
| `<stack>:rev_pairs([idx])` | _method_ | Sames as `<stack>:rev_ipairs([idx])` |
| `<stack>:max([num])` | _method_ | Returns the biggest value in the stack or in the first `num` elements |
| `<stack>:min([num])` | _method_ | Returns the smallest value in the stack or in the first `num` elements |
| `<stack>:sum([num])` | _method_ | Returns the sum of all the values in the stack or of the first `num` elements |
| `<stack>:average([num])` | _method_ | Returns the average of all the values in the stack or of the first `num` elements |
| | | |
| `<stack>.last` | _read_only_ | Index of the last element of the stack |
| `<stack>.size` | _variable_ | Dimension of the stack |

### RETURNS

Nothing.

### DEPENDANCIES

None.
