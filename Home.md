## Overview

This library is made to perform gnomonic projections from a entire equirectangular panorama mapping to extract rectlinear mappings and the inverted operation. It also ensure gnomonic reprojection of specific tiles of the equirectangular mapping to retrieve rectilinear mapping of the desired tile.

## Presentation

The following pages give access to the presentation of the main algorithms implemented in the library.

Presentation : projections

* [Equirectangular to rectilinear](Equirectangular to rectilinear)
* [Rectilinear to equirectangular](rectilinear to equirectangular)
* [Equirectangular tile to rectilinear](Equirectangular tile to rectilinear)

Presentation : transformations

* [Equirectangular rotation](Equirectangular rotation)

## Dependencies

The libgnomonic comes with the following dependencies : 

## Dependencies

This program depends on the following software and libraries.

*   __libinter__ provided as sub-module<br />
    <[https://github.com/FoxelSA/libinter](https://github.com/FoxelSA/libinter)>

The documentation is generated using [doxygen](http://www.stack.nl/~dimitri/doxygen/). To generate the documentation, use the command : 

To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.

## Compilation

To build libgnomonic binary files, follow the procedure : 

To initialize library sub-modules, use the command : 

	git submodule update --init --recursive

To build the binaries using make, use the command : 

	make clean && make all