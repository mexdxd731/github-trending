# Project GTAC — Grand Theft Auto VI on PC
### An ambitious GTA VI PC port project. Open-source release planned.

Project GTAC is being developed with one primary objective: delivering a stable, optimised PC experience that takes advantage of native desktop hardware rather than relying entirely on conventional console emulation.

Our development efforts are focused on native rendering, hardware-accelerated ray tracing, CPU recompilation, memory management, parallel workload execution and compatibility across a range of PC hardware.

## Native 60 FPS Performance

Our team has reported stable 60 FPS performance on older PC hardware, with native 60 FPS remaining our primary performance target.

Achieving this requires more than simply increasing the game's frame-rate limit. The CPU and GPU need to sustain a frame-processing budget of approximately 16.67 milliseconds, without introducing excessive synchronisation overhead, rendering bottlenecks or memory-transfer delays.

DLSS upscaling and Frame Generation are intended to remain optional enhancements rather than fundamental requirements of the rendering pipeline.

## Custom-Built Ray-Tracing Decoder

One of the most technically challenging aspects of bringing GTA VI to PC is adapting its console-specific ray-tracing implementation to desktop graphics hardware.

Our approach involves developing a custom decoder capable of interpreting the Xbox's original ray-tracing geometry and converting it into acceleration structures compatible with DirectX Raytracing (DXR).

DirectX Raytracing uses two fundamental acceleration structures:

- **BLAS (Bottom-Level Acceleration Structures):** Represent individual pieces of geometry, including buildings, vehicles, vegetation and environmental objects.
- **TLAS (Top-Level Acceleration Structures):** Organise instances of these geometry structures throughout the game world, including their positions and transformations.

By translating the original geometry into PC-compatible acceleration structures, the objective is to allow supported NVIDIA RTX graphics cards to utilise their dedicated RT cores for acceleration-structure traversal and ray-intersection calculations.

Rather than attempting to reproduce the entire console-specific ray-tracing implementation through software, our approach is designed around the capabilities of native PC graphics hardware.

This reduces the amount of work that would otherwise need to be performed through software translation or general-purpose shader execution.

## Unified Memory Architecture and PCIe Limitations

One of the most significant architectural differences between Xbox and PC is how memory is allocated, accessed and shared between the CPU and GPU.

Xbox utilises a unified memory architecture, allowing both processors to access the same physical memory pool. Most desktop gaming PCs, however, operate with two separate memory pools:

- **System RAM:** Primarily responsible for CPU-side data, game logic and general processing.
- **Dedicated VRAM:** Responsible for textures, geometry, shaders, render targets, ray-tracing acceleration structures and other GPU resources.

Communication between these separate memory pools generally takes place through PCIe (Peripheral Component Interconnect Express).

Unlike unified memory, PCIe introduces physical bandwidth and latency limitations. Continually transferring large amounts of geometry, textures and other graphical resources between RAM and VRAM can introduce significant performance bottlenecks, particularly on older hardware.

These physical limitations cannot simply be removed through software. Instead, our approach focuses on restructuring resource management to minimise unnecessary transfers.

## Advanced Memory Allocation and Resource Streaming

To address these architectural differences, we're working with several memory-management techniques:

- **D3D12 Memory Allocator:** More efficient allocation and suballocation of DirectX 12 GPU memory, reducing allocation overhead and fragmentation.
- **Asynchronous Resource Streaming:** Allowing graphical resources to be prepared and transferred without unnecessarily interrupting rendering.
- **Persistent Upload Buffers:** Reusing allocated CPU-visible memory for GPU resource uploads rather than repeatedly creating and destroying temporary allocations.
- **Dedicated Copy Queues:** Separating resource-transfer workloads from graphics execution wherever the hardware and resource dependencies permit.
- **Resource Residency Management:** Keeping frequently accessed graphical resources available in VRAM while managing less frequently required assets.
- **Resource Reuse:** Reducing redundant allocations and repeated transfers of existing graphical data.

By keeping frequently accessed textures, geometry and ray-tracing structures resident in dedicated VRAM, we can reduce the amount of traffic travelling across the PCIe interface.

The objective is to allow CPU-side preparation, GPU rendering and resource transfers to overlap wherever possible, rather than forcing each operation to complete sequentially.

We're not bypassing the PCIe interface itself. We're working around its architectural limitations through more efficient resource allocation, workload scheduling and memory management.

## CPU Recompilation and Optimisation

GTA VI is an exceptionally CPU-intensive project due to the complexity of its open-world environment, asset streaming, physics, animation, artificial intelligence and rendering workloads.

Simply recompiling console code for desktop processors does not automatically produce an efficient PC implementation. Differences in hardware architecture, thread scheduling and operating-system behaviour can introduce additional overhead.

Our CPU optimisation efforts involve three primary technologies:

- **Intel VTune Profiler:** Used to identify CPU hotspots, thread contention, inefficient execution paths, cache-related bottlenecks and excessive synchronisation.
- **LLVM:** Used to optimise recompiled code through compiler-level transformations, instruction optimisation, redundant-operation elimination and improved register allocation.
- **Intel oneTBB (Threading Building Blocks):** Used to improve workload distribution across multiple CPU cores through task-based parallelism.

The objective is to reduce unnecessary serial execution and distribute suitable workloads across available CPU cores, rather than allowing individual threads to become major performance bottlenecks.

Improving CPU utilisation is particularly important when targeting stable native frame rates on older processors.

## Graphics Pipeline Optimisation

On the graphics side, we're using Microsoft PIX and NVIDIA Nsight Graphics to analyse rendering performance at a much deeper level.

These tools allow us to investigate graphics-command submission, shader execution, GPU utilisation, resource barriers, memory allocation, pipeline stalls and synchronisation between graphics workloads.

Our optimisation efforts also focus on descriptor-table reuse and Pipeline State Object (PSO) caching.

Descriptor tables provide shaders with access to graphical resources such as textures, buffers and unordered-access views. Repeatedly rebuilding or unnecessarily updating these descriptors can introduce considerable CPU-side overhead.

By reusing compatible descriptor tables and existing resource bindings, the objective is to reduce redundant graphics-submission work.

Pipeline caching addresses a similar issue. Creating graphics and compute pipeline states can be computationally expensive, particularly in a game with a large number of shader permutations and rendering configurations.

Reusing compatible pipeline states can help reduce repeated compilation and pipeline-creation overhead, contributing towards more consistent frame times and reduced rendering stutter.

## CPU and GPU Synchronisation

Another major focus is reducing unnecessary synchronisation between the CPU, GPU and individual execution threads.

When one processor is forced to wait for another to finish its workload, valuable processing time can be lost even when the hardware has additional performance available.

Our approach focuses on identifying unnecessary dependencies, reducing blocking operations, reusing previously processed data and allowing independent workloads to execute concurrently wherever possible.

This includes improving the relationship between graphics-command preparation, resource uploads, shader execution and frame submission.

The ultimate objective is to maintain a consistent frame-processing budget of 16.67 milliseconds or below, allowing us to target native 60 FPS without relying on AI-generated frames.

## Our Objective

Project GTAC is not simply about getting GTA VI to boot on a PC.

It's about developing an optimised PC implementation that makes effective use of desktop processors, dedicated graphics memory, modern DirectX 12 rendering capabilities and hardware-accelerated ray tracing.

Our priorities remain performance, stability, hardware compatibility and rendering accuracy.

An open-source release is planned once the project reaches a suitable level of stability and functionality.

**Project GTAC — Built around native PC performance.**
