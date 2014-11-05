## Overview - libgnomonic beta 0.2 (master)

This library is made to perform gnomonic projections from a entire equirectangular panorama mapping to extract rectlinear mappings and the inverted operation. It also ensure gnomonic reprojection of specific tiles of the equirectangular mapping to retrieve rectilinear mapping of the desired tile.

## Presentation

The following pages give access to the presentation of the main algorithms implemented in the library.

Presentation : projections

* [Equirectangular to rectilinear](Equirectangular to rectilinear)
* [Rectilinear to equirectangular](rectilinear to equirectangular)
* [Equirectangular tile to rectilinear](Equirectangular tile to rectilinear_beta 0.2)
* [Uncentered equirectangular tile to rectilinear](Uncentered equirectangular tile to rectilinear_beta 0.2)

Presentation : transformations

* [Equirectangular rotation](Equirectangular rotation)

The implemented algorithms follow the same representation of equirectangular mappings according to the frame in which is defined the manifold they map. The following page explains how is defined this representation : 

* [Equirectangular mapping](Equirectangular mapping_beta 0.2)

In order to fit the library and its sub-modules requirements, bitmap memory format has to be respected as explained in the following page : 

* [Image memory format](Image memory format_beta 0.2)

## Development

The libgnomonic current release is 0.1 (v0.1). The master branch contains the beta 0.2 version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The libgnomonic comes with the following dependencies : 

* __libinter 0.2 (v0.2)__ <[libinter repository](https://github.com/FoxelSA/libinter/tree/v0.1)> (provided as sub-module)

Documentation is build using doxygen : 

* __doxygen__ <[doxygen website](http://www.stack.nl/~dimitri/doxygen/)>

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/libgnomonic.git --recursive
    $ cd libgnomonic

To build the binaries using make, use the command : 

    $ make clean && make all [OPENMP=false]

To install or uninstall the binaries on the local computer, use the command : 

    # make install
    # make uninstall

To generate the documentation, use the command : 

    $ make documentation

When documentation is generated, the previous one is preliminary removed.