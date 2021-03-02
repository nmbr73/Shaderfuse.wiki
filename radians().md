Exists in OpenGL ES, but not in Cuda, OpenCL, or Metal.

```C
__DEVICE__ inline float radians(float degrees) { return M_PI * degrees / 180.0f; }
```