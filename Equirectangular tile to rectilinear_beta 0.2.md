## Overview

The equirectangular tile to rectilinear gnomonic projection algorithm is able to compute rectilinear mapping from a single tile of an entirer equirectangular mapping. It performs a gnomonic reprojection taking into account that centers of projection and images center are aligned.

## Demonstration

To illustrate the process, we consider the following equirectangular mapping of a panoram taken using an Eyesis4Pi camera [_(copyright (c) Didier Mouron under CC BY-SA license)_](http://totm.ch/) : 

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

The gnomonic projection is performed assuming hypothesis that come from the specificities of the Eyesis4Pi camera data processing and should not be considered as a general projection algorithm.