# Getting Started

## Install

### Get sources
```
git clone https://github.com/martinschwinzerl/sixtracklib
cd sixtracklib
```

Edit `Settings.cmake` and in case install (temporarily) googletest for unit tests 


### Build
```
mkdir/cd build
cmake ../
make
make testdata
make test
```

## Main concepts

SixTracklib data is organized in _objects_ hosted in _buffers_. A buffer can be built from scratch, loaded or stored from a binary file. A pure Python library called [cobjects](https://github.com/rdemaria/cobjects) can be also used to create buffers and populated objects.
SixTrackLib uses `Particles` objects that contains a set of particle coordinates and _beam elements objects_ that contains data for the tracking functions.

## Basic API

### Buffer

| Function|  Definition |
|---------| ----------  |
|Create empty buffer| `st_Buffer* buf = st_Buffer_new( INITIAL_CAPACITY )`   |
|Create buffer from file| `st_Buffer* buf = st_Buffer_new_from_file( "path/to/file" )`   |
|Store buffer to file| ???`st_Buffer* buf = st_Buffer_to_file( "path/to/file" )`   |
|Delete buffer| `st_Buffer_delete(buf)`   |
|---------| ----------|

### Generic Object API

| Function|  Definition |
|---------| ----------  |
|Create new uninitialized object| `st_<name>* be = st_<name>_new(buf)`   |
|Create and initialize object| `st_<name>* be = st_<name>_add(buf, ...  )`   |
|Duplicate and object| ???`st_<name>* be = st_<name>( buf, ... )`   |
|---------| ----------|




### Particles

Definition `sixtracklib/sixtracklib/common/particles.h`

|Slot | Type | Definition| 
|----------| ------------|---------|
|num_particles | Int | |
|q0        |  Real(num_particles) | |
|mass0     |  Real(num_particles) | eV |
|beta0     |  Real(num_particles) | nounit |
| gamma0       | Real(num_particles) |  nounit |
| p0c          | Real(num_particles) |  eV |
| s            | Real(num_particles) |  [m] |
| x            | Real(num_particles) |  [m] |
| y            | Real(num_particles) |  [m] |
| px           | Real(num_particles) |  Px/P0 |
| py           | Real(num_particles) |  Py/P0 |
| zeta         | Real(num_particles) |  [m]
| psigma       | Real(num_particles) |  (E-E0) / (beta0 P0c) conjugate of sigma |
| delta        | Real(num_particles) |  P/P0-1 = 1/rpp-1 |
| rpp          | Real(num_particles) |  ratio P0 /P |
| rvv          | Real(num_particles) |  ratio beta / beta0 |
| chi          | Real(num_particles) |  q/q0 * m/m0  |
| particle_id  | Int(num_particles)  | |
| at_element_id| Int(num_particles)  | |
| at_turn      | Int(num_particles)  | |
| state        | Int(num_particles)  | |


| Function|  Definition |
|---------| ----------  |
|Add Particles to buffer| `st_Particles* particles = st_Particles_new( buf, NUM_PARTICLES );`   |
|Copy array in coordinate| `st_Particles_set_<field>( particles, ( double[] ) array );`   |
|Set one coordinate value| `st_Particles_set_<field>_value( particles, index, value );`   |
|Get one coordinate array| `double* array = st_Particles_get_<field>( particles );`   |
|Get one coordinate value| `double value =st_Particles_get_<field>_value( particles, index );`   |

## Simple examples

Simple example can be found in `examples`.

To build the examples:

.....



## Buffer structure

A buffer contains as set of objects that can be addressed using a pointer to a **8-byte aligned C structure**. Fields of the structure can be scalar, array or pointer to array to structures. Each objects and their fields are stored contiguously in memory. A buffer has the following structure.

| Section |  Description |
| ------- |  -------- |
| Header  | Buffer sizes |
| Slots   | Fields of all objects 8-byte aligned |
| Objects | Object references |
| Pointers | List of pointer addresses |
| Garbage | List of unused space in slots|

### Header
| Field |  Description |
| ------- |  -------- |
| Base  | Pointer to self |
| Size   | Buffer size in bytes |
| p_slots | Pointer to the slots section  |
| p_objects | Pointer to the objects section|
| p_pointers | Pointer to pointers section|
| p_garbage | Pointer to garbage section|

### Slots
| Field |  Description |
| ------- |  -------- |
| size_slots | Size of the slots section  |
| n_slots | Number of used slots |
| slot 1 | First slot |
| ... | .... |
| slot n_slots | Last slot |

### Objects
| Field |  Description |
| ------- |  -------- |
| size_objects | Size of the objects section  |
| n_objects | Number of objects |
| ptr 1 | Point to the first slot of the first object |
| type 1 | Type of the first object |
| size 1 | Size of the first object |
|  ... | ... |
| ptr n_objects | Point to the last slot of the first object |
| type n_objects | Type of the last object  (integer) |
| size n_objects | Size of the last object in bytes |

### Pointer
| Field |  Description |
| ------- |  -------- |
| size_pointers | Size of the pointers section  |
| n_pointers | Number of pointers |
| ptr 1 | Pointer to the first pointer in slots |
|  ... | ... |
| ptr n_pointer | Pointer to the last pointers in slots |

### Garbage
| Field |  Description |
| ------- |  -------- |
| size_garbage | Size of the garbage section  |
| n_garbage | Number of garbage section in slots |
| ptr 1 | Pointer to the first unused slot |
| size 1 | Size in byte of the first section of unused slots |
...
| ptr n_garbage | Pointer to the last unused slot |
| size n_garbage | Size in byte of the last section of unused slots |












 










