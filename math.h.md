Most shader languages are based on some kind of C and thereby seem to inherit the good old [math.h](https://en.wikipedia.org/wiki/C_mathematical_functions) functions. On the other hand does GLSL define additional functions which don't come with the C standard libraries, or it uses features like overloading, which leads to problems when a function like `sin()` is defined as `sin(float)` as well as for `sin(double)` - in these cases DCTL avoids the ambiguity by providing explicit functions to determine the required variant - in the example a `_sinf()` works for a float parameter and only a float parameter.


Function    | Remark
------------|------------------------------------------
[[cos()]]   | Replace with DCTL's `_cosf()`
[[fract()]] | Implementation needed for Cuda
[[pow()]]   | Corrected version needed for some shaders
[[sign()]]  | Implementation needed for Cuda
[[sin()]]   | Replace with DCTL's `_sinf()`
[[mod()]]   | Replacement `mod_f()`

See also [WebGL to DCTL](https://github.com/nmbr73/Shadertoys/wiki/WebGL-to-DCTL#build-in-math-functions) for a differently formatted overview on how to convert which of these functions.

Functions that do not come with `math.h` and must be implemented separately:

Function      | Description
--------------|-------------------------------------------
[[radians()]] | Implement as `radians(float)`

