## Overview

The equirectangular tile to rectilinear gnomonic projection algorithm is able to compute rectilinear mapping from a single tile of an entirer equirectangular mapping. It performs a gnomonic reprojection taking into account that center of projection and images centers are aligned.

## Demonstration

To illustrate the process, we consider the following equirectangular mapping of a panoram taken using an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera [_(copyright (c) Didier Mouron under CC BY-SA license)_](http://totm.ch/) : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/img/demo_equirectangular.jpeg?raw=true"height="256" width="512"> 
</p>

The considered equirectangular tile is extracted from the entire panorama and is given by : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/img/demo_eqrtile.jpg?raw=true"height="256" width="256">
</p>

Using the equirectangular tile to rectilinear gnomonic projection algorithm, the following rectiliear image is obtained : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/img/demo_gnomonic-9.jpg?raw=true"height="256" width="256">
</p>

Because only a equirectangular tile is provided to the gnomonic projection, the rectlinear domain that have no correspondances in the equirectangular tile are filled with black pixels.