Missing in OpenCL so it has to be added 
```
#if defined(DEVICE_IS_OPENCL) || defined(DEVICE_IS_METAL)
__DEVICE__ float3 reflect_f3(float3 I, float3 N) {return I - 2.0f * dot(N, I) * N;}
#endif
```