The fract function is absent in Cuda


previous solution:
```
#if defined(DEVICE_IS_CUDA) 
__DEVICE__ float fract_f(float A){return A - _floor(A);}
__DEVICE__ float2 fract_f2(float2 A){return make_float2(A.x - _floor(A.x), A.y - _floor(A.y));}
__DEVICE__ float3 fract_f3(float3 A){return make_float3(A.x - _floor(A.x), A.y - _floor(A.y), A.z - _floor(A.z));}
__DEVICE__ float4 fract_f4(float4 A){return make_float4(A.x - _floor(A.x), A.y - _floor(A.y), A.z - _floor(A.w), A.w - _floor(A.w));}
#endif
```

but fortunately the _floor function works
```
#if defined(DEVICE_IS_CUDA) 
   #define fract(a) (a-_floor(a))
#endif
```