Proposal:

|Name | Description |
| ------------- |-------------|
| Element | Object holding parameters for beam element tracking functions|
| Particles | Object holding coordinates of an ensemble of particles structured in structure of arrays|
| Block (or Line or ElementList) | List of Element references |
| Buffer (or Block) | Object holding a set of objects, particles and/or beam element data |
| Object | Container of related data stored in 64bit contiguous slots|

Notes:
* Data in objects can be accessed through fields of a 64 bit aligned C structure. Fields can be scalar, inlined array or structures or pointer to arrays or structures. Size are frozen after creation at run time.  Slots data can be changed after an object is created.
* Element in a buffer can be accessed by an objid.
  

