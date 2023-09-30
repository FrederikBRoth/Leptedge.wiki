# Week 1 - 25/09 to 01/10

## 25/09 to 30/09
Just been following the Wgpu tutorial page about syntax and how Vulcan differs from OpenGL. There are a lot of similarities, but there is mountains more boilerplate code and OpenGl had much to begin with.

Did some successful experiments with seperating the Buffer creation into a different module with references to the main `State` and creating a struct `PolygonBuffer` which contains the vertice/index information + the buffer bindings. The reference references (duh) the `Device` object which handles the creation of most rendering and compute resources. The buffers are then created using that reference and is then bound to the GPU, and information about the buffer is contained in the `PolygonBuffer`.

I also experimented with placing said `PolygonBuffers` in a vector and then iterating upon that to render multiple vertices at once. Works like a charm. Can definitely feel a faster progression due to my experiences with my Minecraft knockoff project I made using OpenGL in C++

