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

## Dependencies and compilation

The libgnomonic require the GNU gcc compiler and make to build the binaries. Library dependencies can be found in the [copyright](https://github.com/FoxelSA/libgnomonic/blob/master/COPYRIGHT.md) file. The documentation is generate using doxygen through make.

To initialize library sub-modules, use the command : 

	git submodule update --init --recursive

To build the binaries using make, use the command : 

	make clean && make all

To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.