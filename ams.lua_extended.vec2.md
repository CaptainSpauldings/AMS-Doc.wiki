## DESCRIPTION

Implements the 2D vector class, providing the relative vector math.

## USAGE

`require('ams.lua_extended.vec2')`

Defines a global `vec2` constructor.

### PROVIDES

* `vec2(x, y)` - Creates a new `vec2` object and returns it;
* `vec2.from_angle(ang, len)` - Creates a new `vec2` object based on the given angle in radians and length, and returns it.
* `vec2.copy(vec)` - Makes a copy of the given vector, and returns it.

### VEC2 CLASS

| | type | description |
|-:|:-:|:-|
| | | |
| `<v1> + <v2>` | _operand_ | Sum of two vectors |
| `<v2> - <v2>` | _operand_ | Subtraction of two vectors |
| `<v1> * <v2>` | _operand_ | Multiplication of two vectors |
| `<v1> / <v2>` | _operand_ | Division of two vectors |
| `-<v1>` | _operand_ | Negation of a vector |
| `<v1> % <v2>` | _operand_ | Modulo of vector division |
| `<v1> ^ <v2>` | _operand_ | Elevation to power |
| | | |
| `<v1> < <v2>` | _test_ | Returns true if one vector is less than the other |
| `<v1> <= <v2>` | _test_ | Returns true if one vector is less or equal than the other |
| `<v1> == <v2>` | _test_ | Returns true if both vectors are equals |
| `<v1> >= <v2>` | _test_ | Returns true if one vector is greather or equal than the other |
| `<v1> > <v2>` | _test_ | Returns true if one vector is greather than the other |
| | | |
| `<v1>()` | _method_ | Returns the two components of the vector |
| `<v1>(<x>, <y>)` | _method_ | Sets the two components of the vector and returns them |
| `<v1>:sq_len()` | _method_ | Returns the squared length (magnitude) of the vector |
| `<v1>:len()` | _method_ | Returns the length (magnitude) of the vector |
| `<v1>:toangle()` | _method_ | Returns the vector in angle radians |
| `<v1>:angle(<v2>)` | _method_ | Returns the angle between two vectors |
| `<v1>:distance(<v2>)` | _method_ | Returns the distance between the coordinates of two vectors |
| `<v1>:dot(<v2>)` | _method_ | Returns the dot product of two vectors |
| `<v1>:cross(<v2>)` | _method_ | Returns the cross product of two vectors |
| | | |
| `<v1>:dup()` | _method_ | Returns a copy of itself |
| `<v1>:negate()` | _method_ | Negates the vector and returns itself |
| `<v1>:add(<v2>)` | _method_ | Sum with another vector and returns itself |
| `<v1>:sub(<v2>)` | _method_ | Subtracts with another vector and returns itself |
| `<v1>:mult(<v2>)` | _method_ | Multiply with another vector and returns itself |
| `<v1>:div(<v2>)` | _method_ | Divide with another vector and returns itself |
| `<v1>:mod(<v2>)` | _method_ | Reminder of the division with another vector and returns itself |
| `<v1>:pow(<v2>)` | _method_ | Elevate to the power of another vector and returns itself | 
| `<v1>:norm()` | _method_ | Normalize and returns itself |
| `<v1>:normal()` | _method_ | Rotates to perpendicular and returns itself |
| `<v1>:rotate(ang, [<v2>])` | _method_ | Rotates by `ang` radians around the optional center `<v2>` and returns itself |
| | | |
| `<v1>.x` | _variable_ | The X coordinate of the vector |
| `<v1>.y` | _variable_ | The Y coordinate of the vector |

### RETURNS

Nothing.

### DEPENDANCIES

None.
