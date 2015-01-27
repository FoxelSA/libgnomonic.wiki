## Overview - libgnomonic 0.4

This library is developed to perform gnomonic projections from a entire equirectangular mapping of spherical panoramas to extract rectilinear mappings. It also ensure gnomonic projections of specific tiles of equirectangular mappings to obtain rectilinear mappings from single tiles. Each provided projection algorithm comes with an implementation of its inverse operation. The library also provides equirectangular transformation algorithms.

## Presentation

The following pages give access to the presentation of the main features implemented in the library. Starting with the gnomonic and inverted gnomonic projection features, the following pages give a demonstration of their results : 

* [Equirectangular to rectilinear projection](Equirectangular to rectilinear projection_beta 0.4)
* [Rectilinear to equirectangular projection](Rectilinear to equirectangular projection_beta 0.4)

Each of the implemented projection feature comes with an algorithm that performs the coordinates conversion from original mapping to the computed one for a given two dimension point.

The library also allows to perform transformation on equirectangular mappings such as rotation. The following page gives a presentation of the transformation results : 

* [Equirectangular mapping transformation](Equirectangular mapping transformation_beta 0.4)

The features implemented in the library follow the same definition of equirectangular mappings according to the frame in which is defined the manifold they map, typically a sphere. The following page gives the details of this definition : 

* [Equirectangular mapping frame](Equirectangular mapping frame_beta 0.4)

The library is currently entirely parallelized. The implemented algorithms simply expect a single extra integer to indicates the desired number of thread. The following page gives a case study of parallelization results : 

* [Parallel processing](Parallel processing_beta 0.4)

In order to fit the library and its sub-modules requirements, bitmap memory format has to be considered as explained in the following page : 

* [Image memory format](Image memory format_beta 0.4)

## Development

The _libgnomonic_ current release is 0.4 (v0.4). The master branch contains the current beta version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _libgnomonic_ comes with the following provided sub-modules : 

* __libinter 0.3__ <[libinter repository](https://github.com/FoxelSA/libinter/tree/v0.3)>

Documentation is built using doxygen.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/libgnomonic.git --recursive
    $ cd libgnomonic
    $ git checkout v0.4

To build sub-modules and binaries with make, use the command : 

    $ make clean-all && make [OPENMP=false]

To rebuild the binaries without rebuilding sub-modules : 

    $ make clean && make build [OPENMP=false]

To rebuild sub-modules only, use the command : 

    $ make clean-modules && make modules [OPENMP=false]

To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands : 

    # make install
    # make uninstall