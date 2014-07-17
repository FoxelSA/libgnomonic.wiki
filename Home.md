## Overview

This library is made to perform gnomonic projections from a entire equirectangular panorama mapping to extract rectlinear mappings and the inverted operation. It also ensure gnomonic reprojection of specific tiles of the equirectangular mapping to retrieve rectilinear mapping of the desired tile. It also comes with interpolation methods of order two, four and six, insuring fast or high quality results.

## Presentation

The following pages give access to the presentation of the main algorithms implemented in the library. The following links are related to projection algorithms : 

Presentation : projections

[Equirectangular to rectilinear mapping projection](Equirectangular to rectilinear) <br>
[Rectilinear to equirectangular mapping projection](rectilinear to equirectangular)

The links below are related to the provided interpolation methods : 

[Provided interpolation methods](Interpolation methods)

## Dependencies and compilation

The libgnomonic require the GNU gcc compiler and make to build the binaries. The documentation is generate using doxygen through make.

To build the binaries using make, use the command : 

	make clean && make all

To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.