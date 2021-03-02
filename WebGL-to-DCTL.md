This article is mainly based on @J-i-P-i 's excellent WSL post "[Convert a Shadertoy WebGL Code to DCTL](https://www.steakunderwater.com/wesuckless/viewtopic.php?f=17&t=4460)" which is the main basis and origin for this whole repository.

### Show Stoppers

Bevor converting a Shadertoy you should have a look if the code contains something yet not possible to convert:
- dFdx / dFdy
- texelfetch

For others there might be workaround, but you should check the impact on the resulting image beforehand the
- for `textureLod` omittimg the LOD by using `_tex2DVecN` might be sufficient
- ...

### Porting vector types

Replace WebGL's `vec2`, `vec3`, `vec4` types by DCTL's `float2`, `float3, float4`. Note that for r-values you must use the corresponding `to_float`-functions.

Example:
```C
vec3 v = vec3(.2,.4,1.3);
```
translates to
```C
float3 v = to_float3(0.2f,0.4f,1.3f);
```
