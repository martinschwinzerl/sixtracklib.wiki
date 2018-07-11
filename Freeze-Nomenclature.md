# Proposal

## Data

|Name | Description |
| ------------- |-------------|
| Buffer | Structure holding a set of objects, particles and/or beam element data |
| Object | Container of related data stored in 64bit contiguous slots|
| Slots | Smaller unit of allocation 64bit |
| Element | Object holding parameters for beam element tracking functions|
| Line  | A special element that contains a list of element references |
| Particles | Object holding coordinates of an ensemble of particles structured (in array of) structures of arrays|
|  | Object holding coordinates of an ensemble of particles structured in structure of arrays|

## Hardware
| CPU | Cuda |  OpenCL |
| ------------- |------|-------|
|SIMD  | Thread | Work-item |
| Thread | Block |  Work-group |
| Process | Stream | Queue|
| Core  | Device  | Context |
| Machine | | |


Notes:
* Data in objects can be accessed through fields of a 64 bit aligned C structure. Fields can be scalar, inlined array or structures or pointer to arrays or structures. Size are frozen after creation at run time.  Slots data can be changed after an object is created.
* Element in a buffer can be accessed by an index.
  
## Hardware
|Name | Description |
| ------------- |-------------|
| Node | Machine that has a coherent memory and multiple devides  |
| Device | Can be a CPU or GPU. Each device can parallelize at a "thread" level and "simd" level|
| "Thread" | Asynchronous parallelization (C: thread, OpenMP: thread, OpenCL: work group, Cuda: Block) |
| "Simd" | Synchronous parallelization (C: vector operation; OpenMP: simd, OpenCL: local thread, Cuda: thread) |


