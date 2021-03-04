A stumbling block in the conversion arises with the modulo function. The `_fmod()` provided by DCTL unfortunately behaves a little differently than the one in WebGL. So it is sometimes absolutely necessary to use the replacement:

```
#define mod_f(a,b) (a-b*_floor(a/b))
```

<hr />

### Note
In `math.h`
```
float       fmodf( float x, float y );
double      fmod( double x, double y );
```
and
```
float       modff( float arg, float* iptr );
double      modf( double arg, double* iptr );
```
are different things (see for example https://www.codevscolor.com/c-program-fmod-modf-function)


### Remark
... which helps us nothing here, but I'm just adding it as I found it:

For Metal `_modf` seems to be realized as type-generic macro
```C
#define _modf(X, INTVAL) modf((X), (INTVAL))
```
and there are corresponding functions ...
```C
METAL_FUNCT half modf(half x, thread half &intval)
METAL_FUNCT half2 modf(half2 x, thread half2 &intval)
METAL_FUNCT half3 modf(half3 x, thread half3 &intval)
METAL_FUNCT float2 modf(float2 x, thread float2 &intval)
...
```
... even for the vector types