# Getting Started

## Install

### Get sources
```
git clone https://github.com/martinschwinzerl/sixtracklib
cd sixtracklib
```
### Edit `Settings.cmake` and in case install googletest for unit tests

### Build
```
mkdir/cd build
cmake ../
make
make test
```

## Main concepts

SixTracklib data is organized in _objects_ hosted in _buffers_. A buffer can be built from scratch, loaded or stored from a binary file. A pure Python library called [cobjects](https://github.com/rdemaria/cobjects) can be also used to create buffers and populated objects.
SixTrackLib uses `Particles` objects that contains a set of particle coordinates and `beam elements objects` that contains data for the tracking functions.

## Basic API

### Buffer

| Function|  Definition |
|---------| ----------  |
|Create empty buffer| `st_Buffer* buf = st_Buffer_new( INITIAL_CAPACITY )`   |
|Create buffer from file| `st_Buffer* buf = st_Buffer_new_from_file( "path/to/file" )`   |
|Store buffer to file| ???`st_Buffer* buf = st_Buffer_to_file( "path/to/file" )`   |
|Delete buffer| `st_Buffer_delete(buf)`   |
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
|---------| ----------|








 










