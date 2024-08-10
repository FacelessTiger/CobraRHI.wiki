# Index
* [Preamble](#preamble)
* [Compiling/linking](#compilinglinking)
* [Initialization](#initialization)
* [Drawing a triangle](#drawing-a-triangle)
* [Moving to a storage buffer](#moving-to-a-storage-buffer)

## Preamble
This is a tutorial for getting started with making an application with CobraRHI. This simplifies quite a large amount of low-level APIs, but is still low-level itself which means power but also lots of work to do simple things like loading models. This tutorial will assume you have simple knowledge of APIs like Vulkan or Directx12, but will clarify where necessary.

## Compiling/linking
1. Pull the repository into a submodule, or simply download/copy the repository (and all the dependencies) into yours.
2. In a CMakeLists.txt file put `add_subdirectory(path/to/CobraRHI)` followed by `target_link_libraries(MyProject PRIVATE CobraRHI)`

And that's it! Simply run cmake as normal and it will generate appropriately. If you'd like to change the graphics API backend that CobraRHI relies on add `-DBACKEND=VK` to the cmake command, replacing VK with one of the backends (VK/DX/ML). Currently only VK is implemented and is the default if no backend is specified.

## Initialization
To get started you want to include CobraRHI simply by doing `#include <CobraRHI.h>`, then we can begin.

You want to start by making the `GraphicsContext` object, which will initialize everything and be used to make all the other classes. This takes a `ContextConfig` object which contains some options namely
* `Debug` enables validation, not recommended in release
* `Trace` when enabled sends messages about miscellaneous info such as pipeline complication time
* `PipelineCacheLocation` relative location to where to store the pipeline cache if used (defaults to just `pipeline.cache`)
* `Callback` callback that debug and trace messages go to. Takes in the message as a `const char*` and the `MessageSeverity` (one of `Trace`, `Warning`, or `Error`).

We're going to make a simple callback just so we can see any errors we potentially have if we mess up
```cpp
void CobraCallback(const char* message, Cobra::MessageSeverity severity)
{
   std::cout << message << std::endl;
}
```

Then we can create the context object
```cpp
Cobra::GraphicsContext context(Cobra::ContextConfig {
   .Debug = true,
   .Trace = true,
   .Callback = CobraCallback
});
```

You may want to surround the `.Debug = true` in a `#ifndef NDEBUG` to disable it in release mode. Next, we're going to want to create a swapchain so we can render to a window
```cpp
Cobra::Swapchain swapchain(context, window, Cobra::uVec2 { windowWidth, windowHeight });
```
The swapchain takes in a void* to the platform specific window (e.g. HWND for Windows). You can create the window manually or get it through native access in your chosen window API (e.g. GLFW or SDL). Going into details of getting this windows handle is beyond the scope of this tutorial.

Finally, we're going to want a queue to submit our graphics commands to, for now we're just going to grab the graphics queue
```cpp
Cobra::Queue& queue = context.GetQueue(Cobra::QueueType::Graphics);
```

## Drawing a triangle
Now that we're initialized we can start drawing, to get started with we want to create a shader to draw with. Make a file in the project directory called `Triangle.slang` and set its contents to
```
struct VertexOutput
{
   float4 position: SV_Position;
   float3 color;
};

[shader("vertex")]
VertexOutput vertexMain(uint vertexID: SV_VertexID)
{
   float2 positions[3] = {
      { 0.0, 0.5 },
      { 0.5, -0.5 },
      { -0.5, -0.5 }
   };

   float3 colors[3] = {
      { 1, 0, 0 },
      { 0, 1, 0 },
      { 0, 0, 1 }
   };

   VertexOutput output;
   output.position = float4(positions[vertexID], 0, 1);
   output.color = colors[vertexID];
   return output;
}

[shader("pixel")]
float4 pixelMain(VertexOutput vertexOutput): SV_Target
{
   return float4(vertexOutput.color, 1);
}
```
This is just a simple shader to draw a rainbow triangle. Now, c++ side go ahead and write
```cpp
Cobra::Shader shader(context, "Triangle.slang");
```
Now we can finally start filling out our draw loop. Unless otherwise specified all future commands should be in a loop such as `while (windowOpen) { ... }`

To get started we're going to grab the swapchain image that we're going to render to, which is as easy as
```cpp
queue.Acquire(swapchain);
```
Now we need to grab a `CommandList` to submit all of our commands to
```cpp
Cobra::CommandList cmd = queue.Begin();
```
Then, we're going to want to set default state so we don't have to spam a bunch of state setting commands
```cpp
cmd.SetDefaultState();
```
Two of the states that we're required to set however, are the viewport and scissor. If you don't know what those are see [this section of the vulkan-tutorial](https://vulkan-tutorial.com/Drawing_a_triangle/Graphics_pipeline_basics/Fixed_functions#page_Viewports-and-scissors). We just want them both to be the size of the full screen, so we'll set them to the swapchains size
```cpp
cmd.SetViewport((Cobra::iVec2)swapchain.GetSize());
cmd.SetScissor((Cobra::iVec2)swapchain.GetSize());
```
Now we can tell it to start rendering to our swapchain image
```cpp
cmd.BeginRendering(swapchain.GetSize(), { swapchain.GetCurrent() });
```
We're going to want to clear the swapchain every frame for when you decide to start moving things. You could clear it directly, but it's faster to clear it as a color attachment (especially if it's RIGHT after you start rendering like that).
```cpp
cmd.ClearColorAttachment(0, Cobra::Vec4 { 0.0f, 0.0f, 0.0f, 1.0f }, swapchain.GetSize());
```
We can bind our shader we made earlier finally.
```
cmd.BindShaders({ shader });
```
And we can issue the draw command! Which is just 1 instance of 3 vertices.
```cpp
cmd.Draw(3, 1, 0, 0);
```
That's all we're going to render for now, so you tell it to stop rendering.
```cpp
cmd.EndRendering();
```
Now we're going to want to prepare our swapchain image to be presented to the screen.
```cpp
cmd.Present(swapchain);
```
And we're done filling our command buffer. Now you can submit it to the queue
```cpp
queue.Submit(cmd, {});
```
And *actually* present it to the screen (we just prepared the image before)
```cpp
queue.Present(swapchain, {});
```
Now, an issue with this is we're just spamming the commands to the GPU every frame. We need to block the CPU until the GPU is finished to avoid doing that, luckily the queue submit returns a `SyncPoint`, which we can use to wait until our submitted commands are done!

Outside of the draw loop store a `SyncPoint`
```cpp
Cobra::SyncPoint wait;
```
And set it when you submit
```cpp
wait = queue.Submit(cmd, {});
```
Now, wait on it at the beginning of the draw loop (before you acquire the swapchain image)
```cpp
wait.Wait();
```

Ideally you'd cycle through two `SyncPoint`'s instead to have two frame in flights, but we're keeping it simple.

If you did everything correctly the draw loop should look like
```cpp
wait.Wait();
queue.Acquire(swapchain);

Cobra::CommandList cmd = queue.Begin();
cmd.SetDefaultState();
cmd.SetViewport((Cobra::iVec2)swapchain.GetSize());
cmd.SetScissor((Cobra::iVec2)swapchain.GetSize());

cmd.BeginRendering(swapchain.GetSize(), { swapchain.GetCurrent() });
cmd.ClearColorAttachment(0, Cobra::Vec4 { 0.0f, 0.0f, 0.0f, 1.0f }, swapchain.GetSize());
cmd.BindShaders({ shader });
cmd.Draw(3, 1, 0, 0);
cmd.EndRendering();

cmd.Present(swapchain);
wait = queue.Submit(cmd, {});
queue.Present(swapchain, {});
```

If you run this now you should see your beautiful rainbow triangle!

Two things to note about the swapchain
1. Whenever you resize the window you have to call `swapchain.Resize(Cobra::uVec2 { newWidth, newHeight });` or you'll get errors.
2. If the width or height (or both if minimized!) of the window is 0 then it's invalid to draw to it. Consider wrapping the draw loop in an if statement to avoid this.

## Moving to a storage buffer
We're ready to move to a storage buffer now!

For ease of use we're going to share struct definitions on host and device. Next to the `Triangle.slang` we're going to make a `SharedShaderDefs.inl`, include this in both our shader and c++ code. It will contain
```cpp
#pragma once

#include <Slang/Cobra.slang>

struct Vertex
{
   float2 position;
   float3 color;
}

struct DrawPush
{
   const Ptr<Vertex> vertices;
}
```
`Cobra.slang` just contains some typedefs and utility. We're going to reference the buffer via a GPU pointer (it doesn't have to be const, but it'll make it faster). To pass in this buffer we're going to do it via a small bit of data we can change at will (only 128 bytes) called push constants! Which we define the layout for in the `DrawPush` struct.

Now we can edit `Triangle.Slang` to use these new structs
```
#include "SharedShaderDefs.inl"

struct VertexOutput
{
   float4 position: SV_Position;
   float3 color;
};

[vk::push_constant] DrawPush push;

[shader("vertex")]
VertexOutput vertexMain(uint vertexID: SV_VertexID)
{
   Vertex vertex = push.vertices[vertexID];

   VertexOutput output;
   output.position = float4(vertex.position, 0, 1);
   output.color = vertex.color;
   return output;
}

[shader("pixel")]
float4 pixelMain(VertexOutput vertexOutput): SV_Target
{
   return float4(vertexOutput.color, 1);
}
```
Noticeably this now works for any number of vertices, not just 3!

Now c++ side, outside of our draw loop we're going to create the vertex data in an array.
```cpp
auto vertices = std::to_array<Vertex>({
   { .position = { 0.0, 0.5 }, .color = { 1, 0, 0 } },
   { .position = { 0.5,-0.5 }, .color = { 0, 1, 0 } },
   { .position = { 0.5,-0.5 }, .color = { 0, 1, 0 } }
});
size_t verticesSize = vertices.size() * sizeof(Vertex);
```

Now we can create the buffer to hold the data. We're going to make it mapped which means we can access a cpu pointer to directly copy the data in, but its slower than a device local buffer (which we'll fix in a second).
```cpp
Cobra::Buffer vertexBuffer(context, verticesSize, Cobra::BufferUsage::Storage, Cobra::BufferFlags::Mapped);
memcpy(vertexBuffer.GetHostAddress(), vertices.data(), verticesSize);
```

Now in the draw loop after binding our shaders we can pass in the aforementioned push constant.
```cpp
cmd.PushConstant(DrawPush {
   .vertices = vertexBuffer.GetDeviceAddress()
});
```
You probably want to change the draw to use the vertex count instead of hardcoding 3 too.
```cpp
cmd.Draw(vertices.size(), 1, 0, 0);
```
If you run it now you should see our beautiful triangle again!

Now about the mapped situation for our buffer, you could fix the speed issue by just making it device local as well as mapped (`Cobra::BufferFlags::Mapped | Cobra::BufferFlags::DeviceLocal`). But this eats into what's called BAR memory, which most devices only have 256mb of. If you have a newer GPU then you have something called ReBAR, which lets you map all of vram if you want! So, if you're only targeting newer GPUs then it's fine to do both of these flags, but otherwise you'd probably prefer to send in the data via a staging buffer. That is, have the vertex buffer be device local only then copy the data to it via a temporary mapped buffer.
```cpp
Cobra::Buffer vertexBuffer(context, verticesSize, Cobra::BufferUsage::Storage | Cobra::BufferUsage::TransferDst, Cobra::BufferFlags::DeviceLocal);
// Wrapping in a scope to destroy the staging buffer when done
{
   Cobra::Buffer staging(context, verticesSize, Cobra::BufferUsage::TransferSrc, Cobra::BufferFlags::Mapped);
   memcpy(staging.GetHostAddress(), vertices.data(), verticesSize);

   auto cmd = queue.Begin();
   cmd.CopyBufferRegion(staging, vertexBuffer, verticesSize);
   queue.Submit(cmd, {}).Wait();
}
```