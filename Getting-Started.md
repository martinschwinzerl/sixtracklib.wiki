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
|Create buffer| `st_Buffer* buf = st_Buffer_new( INITIAL_CAPACITY )`   |
|Delete buffer| ``   |
|---------| ----------|




 










