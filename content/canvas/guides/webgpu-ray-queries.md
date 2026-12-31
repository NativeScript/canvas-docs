---
title: WebGPU Ray Queries
description: Cast rays against your scene from WebGPU shaders with the native wgpu-ray-query feature.
---

# WebGPU Ray Queries

WebGPU doesn't have ray tracing yet. `@nativescript/canvas` adds it as a native extension, using wgpu's `wgpu-ray-query` feature. You build acceleration structures from your meshes, and any shader stage can cast rays against them with `ray_query`. That covers shadows, reflections, ambient occlusion and picking without rasterizing the scene again.

![Cubes with ray traced shadows and floor reflections](/demo-previews/webgpu-ray-queries-preview.png)

## Support

The feature is listed only where the adapter supports ray queries:

| Platform | Requirement |
| --- | --- |
| iOS, macOS | Apple A13 / M1 or later, iOS 18 / macOS 15 |
| Android, Linux | Vulkan with `VK_KHR_ray_query` |
| Windows | D3D12 with DXR 1.1 |

D3D12 ray queries need shader model 6.5, which only the DXC shader compiler produces. The plugin ships DXC (`dxcompiler.dll`, built from its open-source code) next to your app's executable, so there is nothing to install. WARP, the D3D12 software adapter, supports ray queries too, so `requestAdapter({ forceFallbackAdapter: true })` gives you one on any Windows machine.

To leave DXC out (about 18 MB on x64, 19 MB on arm64), set `NSCanvasSkipDxc` in `App_Resources/Windows/before-plugins.props`:

```xml
<Project>
  <PropertyGroup>
    <NSCanvasSkipDxc>true</NSCanvasSkipDxc>
  </PropertyGroup>
</Project>
```

Shaders then compile with FXC, and the adapter no longer lists `wgpu-ray-query` or `shader-f16`.

The iOS simulator doesn't have ray queries. Always check for the feature and fall back:

```ts
const adapter = await navigator.gpu.requestAdapter();

if (!adapter.features.has('wgpu-ray-query')) {
  // Rasterize, or use shadow maps.
}

const device = await adapter.requestDevice({
  requiredFeatures: ['wgpu-ray-query'],
});
```

Calling `createBlas` or `createTlas` on a device without the feature is a validation error.

## Acceleration structures

There are two levels:

- A **BLAS** (bottom-level acceleration structure) holds one mesh's triangles.
- A **TLAS** (top-level acceleration structure) holds instances: a BLAS, a transform, a mask and a 24-bit `customData` value your shader reads back on a hit.

Shaders trace against a TLAS. One BLAS can appear in many TLAS instances, each with its own transform.

### Geometry buffers

Vertex and index buffers used to build a BLAS need `GPUBufferUsage.BLAS_INPUT`:

```ts
const usage = GPUBufferUsage.BLAS_INPUT | GPUBufferUsage.COPY_DST;

const vertexBuffer = device.createBuffer({ size: positions.byteLength, usage });
device.queue.writeBuffer(vertexBuffer, 0, positions);

const indexBuffer = device.createBuffer({ size: (indices.byteLength + 3) & ~3, usage });
device.queue.writeBuffer(indexBuffer, 0, indices);
```

Add `STORAGE` too if a shader needs to read the vertices, for example to interpolate normals from the hit's barycentrics.

### Create

`createBlas` takes the size of each geometry, not the buffers. The buffers are passed when you build it.

```ts
const blas = device.createBlas({
  label: 'cube',
  flags: GPUAccelerationStructureFlags.PREFER_FAST_TRACE,
  geometries: [
    {
      vertexFormat: 'float32x3',
      vertexCount: positions.length / 3,
      indexFormat: 'uint16',
      indexCount: indices.length,
      flags: GPUAccelerationStructureGeometryFlags.OPAQUE,
    },
  ],
});

const tlas = device.createTlas({
  label: 'scene',
  maxInstances: 64,
  flags: GPUAccelerationStructureFlags.PREFER_FAST_BUILD,
});
```

`vertexFormat` is one of `float32x3` (the default), `float32x2`, `float16x2`, `float16x4`, `snorm16x2` or `snorm16x4`. Leave out `indexFormat` and `indexCount` for non-indexed triangles.

### Instances

Instances live on the CPU until the next build, so writing them is cheap.

```ts
tlas.setInstance(0, {
  blas,
  transform: modelMatrix, // 16 numbers, column-major, as in WGSL
  customData: 7,
  mask: 0xff,
});
```

`transform` takes either 16 numbers (a column-major 4x4, the same layout as a WGSL `mat4x4f`) or 12 numbers (a row-major 3x4). Leave it out for identity.

To update many instances at once, use `setInstances` with row-major 3x4 transforms, 12 floats per instance:

```ts
const transforms = new Float32Array(count * 12);
const customData = new Uint32Array(count);

// Fill transforms and customData, then:
tlas.setInstances(1, { blas, transforms, customData });
```

`blas` can be an array to give each instance its own BLAS. `mask` and `flags` are optional `Uint8Array`s. `setInstance(i, null)` or `clearInstances(start, count)` empties slots, so they are skipped by the next build.

Instance flags (`GPUAccelerationStructureInstanceFlags`) are `FRONT_FACE_CCW`, `FORCE_OPAQUE` and `FORCE_NO_OPAQUE`.

### Build

Builds are recorded on a command encoder. Pass each BLAS with its buffers, then the TLASes:

```ts
const encoder = device.createCommandEncoder();

encoder.buildAccelerationStructures(
  [{ blas, geometries: [{ vertexBuffer, indexBuffer }] }],
  [tlas],
);

device.queue.submit([encoder.finish()]);
```

Each BLAS entry needs one geometry per entry in its `createBlas` descriptor. `vertexStride` defaults to the size of the vertex format; `firstVertex`, `firstIndex`, `transformBuffer` and `transformBufferOffset` are optional.

A BLAS only needs building once, unless its vertices change. Rebuild the TLAS whenever instances move: pass an empty BLAS list and the TLAS.

```ts
function frame() {
  tlas.setInstances(1, { blas, transforms, customData });

  const encoder = device.createCommandEncoder();
  encoder.buildAccelerationStructures([], [tlas]);
  // ...passes that trace against tlas
  device.queue.submit([encoder.finish()]);
  requestAnimationFrame(frame);
}
```

Build flags (`GPUAccelerationStructureFlags`) are `ALLOW_UPDATE`, `ALLOW_COMPACTION`, `PREFER_FAST_TRACE`, `PREFER_FAST_BUILD`, `LOW_MEMORY`, `USE_TRANSFORM` and `ALLOW_RAY_HIT_VERTEX_RETURN`.

## Binding a TLAS

The layout entry is `accelerationStructure`, and the bind group entry's resource is the TLAS itself:

```ts
const layout = device.createBindGroupLayout({
  entries: [
    { binding: 0, visibility: GPUShaderStage.COMPUTE, accelerationStructure: {} },
    { binding: 1, visibility: GPUShaderStage.COMPUTE, storageTexture: { access: 'write-only', format: 'rgba8unorm' } },
  ],
});

const bindGroup = device.createBindGroup({
  layout,
  entries: [
    { binding: 0, resource: tlas },
    { binding: 1, resource: output.createView() },
  ],
});
```

## Shaders

Shaders enable the extension with `enable wgpu_ray_query;`. A query walks the TLAS and returns the closest hit:

```wgsl
enable wgpu_ray_query;

@group(0) @binding(0) var scene: acceleration_structure;

fn trace(origin: vec3f, dir: vec3f) -> RayIntersection {
  var rq: ray_query;
  rayQueryInitialize(&rq, scene, RayDesc(RAY_FLAG_NONE, 0xFFu, 0.001, 1000.0, origin, dir));
  while (rayQueryProceed(&rq)) {}
  return rayQueryGetCommittedIntersection(&rq);
}
```

`RayDesc` is `(flags, cull_mask, t_min, t_max, origin, dir)`. A ray only hits instances where `instance.mask & cull_mask` is non-zero.

The result's useful fields:

| Field | Meaning |
| --- | --- |
| `kind` | `RAY_QUERY_INTERSECTION_NONE` on a miss, `RAY_QUERY_INTERSECTION_TRIANGLE` on a hit |
| `t` | Distance along `dir` to the hit |
| `instance_custom_data` | The instance's `customData` |
| `instance_index` | The instance's slot in the TLAS |
| `primitive_index` | The triangle within the geometry |
| `geometry_index` | The geometry within the BLAS |
| `barycentrics` | `vec2f` weights of the second and third vertex |
| `front_face` | Whether the ray hit the triangle's front |
| `object_to_world`, `world_to_object` | The instance transform and its inverse, `mat4x3f` |

### Shadows

A shadow ray only needs to know whether anything is in the way, so it can stop at the first hit:

```wgsl
fn inShadow(point: vec3f, normal: vec3f, toLight: vec3f) -> bool {
  var rq: ray_query;
  let flags = RAY_FLAG_TERMINATE_ON_FIRST_HIT | RAY_FLAG_FORCE_OPAQUE;
  rayQueryInitialize(&rq, scene, RayDesc(flags, 0xFFu, 0.001, 100.0, point + normal * 0.001, toLight));
  rayQueryProceed(&rq);
  return rayQueryGetCommittedIntersection(&rq).kind != RAY_QUERY_INTERSECTION_NONE;
}
```

Offset the origin along the normal so the ray doesn't hit the surface it starts on.

### Face normals

For flat shading, take the normal from the triangle in object space and move it to world space. This is exact for rotations and uniform scale:

```wgsl
let hit = trace(origin, dir);
let n = normalize(hit.object_to_world * vec4f(objectNormal, 0.0));
```

To interpolate vertex normals instead, bind the vertex and index buffers as storage buffers, read the triangle at `primitive_index`, and weight its normals by `1 - b.x - b.y`, `b.x` and `b.y`, where `b` is `barycentrics`.

## Cleanup

`blas.destroy()` and `tlas.destroy()` free them. Building a destroyed BLAS or TLAS, or binding a destroyed TLAS, is a validation error.

## Sample

[`tools/demo/canvas/webgpu/rayQuery.ts`](https://github.com/NativeScript/canvas/blob/master/tools/demo/canvas/webgpu/rayQuery.ts) renders the scene above: a compute pass traces primary rays, shadow rays and a floor reflection into a storage texture, and a render pass draws it to the canvas. It rebuilds the TLAS every frame as the cubes move.

The playground has two more, which you can export into an app:

- [Path tracer](/canvas-playground/?example=webgpu-ray-query-path-tracer): 13 instances of one mesh, 1.2 million triangles in all, with metal, glass and soft shadows.
- [Ray-traced boxes](/canvas-playground/?example=webgpu-ray-query-boxes): shadows and reflections of 1,500 moving boxes, with the TLAS rebuilt every frame.

Browsers have no ray queries, so there they show a picture. For a version that runs everywhere, see the [path tracer that walks its own BVH](/canvas-playground/?example=webgpu-path-tracer).

## More guides

- [WebGPU Recipes](/canvas/guides/webgpu-recipes)
- [Web API Samples](/canvas/guides/web-api-samples)
