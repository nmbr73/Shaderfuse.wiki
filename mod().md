A stumbling block in the conversion arises with the modulo function. The `_fmod()` provided by DCTL unfortunately behaves a little differently than the one in WebGL. So it is sometimes absolutely necessary to use the replacement:

```
#define mod_f(a,b) (a-b*_floor(a/b))
```

