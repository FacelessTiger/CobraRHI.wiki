# Index
* [General Documentation](#general-documentation)
* [Features](#simplified-initialization)
   * [Simplified initialization](#simplified-initialization)
   * [Simplified synchronization and command list recycling](#simplified-synchronization-and-command-list-recycling)
   * [Implicit image transitions](#implicit-image-transitions)
   * [On-demand pipeline compilation](#on-demand-pipeline-compilation)
   * [Enforced bindless](#enforced-bindless)
   * [RAII](#raii)

---
## General Documentation
* [Getting Started](https://github.com/FacelessTiger/CobraRHI/wiki/Getting-Started)
* Classes
* Imgui Backend

## Features
### Simplified initialization
* See the [initialization section](https://github.com/FacelessTiger/CobraRHI/wiki/Getting-Started#initialization) in Getting Started
### Simplified synchronization and command list recycling
* Synchronization
* See the acquire section in CommandList
### Implicit image transitions
* See the layout section in Image
### On-demand pipeline compilation
* See the pipeline state section in CommandList
### Enforced Bindless
* See the Shader Resource Use page
### RAII
* All CobraRHI types are move-only and are automatically destroyed when they go out of scope. No manual deletion required.