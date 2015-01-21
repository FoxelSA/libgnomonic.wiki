## Overview - libgnomonic 0.2

This library is developed to perform gnomonic projections from a entire equirectangular mapping of spherical panoramas to extract rectilinear mappings. It also ensure gnomonic projections of specific tiles of equirectangular mappings to obtain rectilinear mappings from single tiles. Each provided projection algorithm comes with an implementation of its inverse operation.

## Presentation

The following pages give access to the presentation of the main features implemented in the library. Starting with the gnomonic and inverted gnomonic projection features, the following pages give a demonstration of their results : 

* [Equirectangular to rectilinear projection](Equirectangular to rectilinear projection_v0.2)
* [Rectilinear to equirectangular projection](Rectilinear to equirectangular projection_v0.2)

The library also allows to perform transformation on equirectangular mappings such as rotation. The following page gives a presentation of the rotation transform results : 

* [Equirectangular mapping rotation](Equirectangular mapping rotation_v0.2)

The features implemented in the library follow the same definition of equirectangular mappings according to the frame in which is defined the manifold they map, typically a sphere. The following page gives the details of the definition : 

* [Equirectangular mapping](Equirectangular mapping_v0.2)

The library is currently entirely parallelized. The implemented algorithms simply expect a single extra integer to indicates the desired number of thread. The following page gives a case study : 

* [Parallel processing](Parallel processing_v0.2)

In order to fit the library and its sub-modules requirements, bitmap memory format has to be respected as explained in the following page : 

* [Image memory format](Image memory format_v0.2)

## Development

The _libgnomonic_ current release is 0.2.1 (v0.2.1). The master branch contains the current beta version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _libgnomonic_ comes with the following package (Ubuntu 14.04 LTS) dependencies : 

* __build-essential__

and the following provided sub-modules : 

* __libinter 0.2__ <[libinter repository](https://github.com/FoxelSA/libinter/tree/v0.2)>

Documentation is built using doxygen.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/libgnomonic.git --recursive
    $ cd libgnomonic
    $ git checkout v0.2.1

To build the binaries using make, use the command : 

    $ make clean && make [OPENMP=false]

To install or uninstall the binaries on the local computer, use the command : 

    # make install
    # make uninstall

To generate the documentation, use the command : 

    $ make documentation

When documentation is generated, the previous one is preliminary removed.