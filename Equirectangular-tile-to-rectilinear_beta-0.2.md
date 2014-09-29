## Overview

The equirectangular tile to rectilinear gnomonic projection algorithm is able to compute rectilinear mapping from a single tile of an entire equirectangular mapping. It performs a gnomonic reprojection taking into account that center of projection and images centers are aligned.

## Demonstration

To illustrate the process, we consider the following equirectangular mapping of a panorama taken using an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera [_(copyright (c) Didier Mouron under CC BY-SA license)_](http://dreamsofmouron.com/) : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_2/demo_equirectangular.jpg?raw=true"height="256" width="512"> 
</p>

The considered equirectangular tile is extracted from the entire panorama as the following example : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_2/demo_eqrtile.jpg?raw=true"height="256" width="256">
</p>

Using the equirectangular tile to rectilinear gnomonic projection algorithm on the example tile, the following rectilinear image is obtained : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_2/demo_eqrtile2gnomo.jpg?raw=true"height="256" width="256">
</p>

Because a single tile of the equirectangular mapping is provided, the rectilinear domains that are outside of the tile are filled using black pixels.