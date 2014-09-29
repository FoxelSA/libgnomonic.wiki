## Overview

The equirectangular tile to rectilinear gnomonic projection algorithm inherit of the specificities of the [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) panoramic camera. This projection is designed to be used when only a tile of the entire equirectangular mapping is available to perform gnomonic projection.

Considering the Eyesis4Pi data processing, the raw images coming from the sensors are heavily treated in term of chromatic aberrations and lense distortions. As a result, equirectangular tiles are provided by the process. This algorithm is set to retrieve the original sensor image from the tile, keeping all the performed correction. 

## Demonstration

To illustrate the process, we consider the following equirectangular mapping of a panorama taken using an Eyesis4Pi camera [_(copyright (c) Didier Mouron under CC BY-SA license)_](http://dreamsofmouron.com/) : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_1/demo_equirectangular.jpeg?raw=true"height="256" width="512"> 
</p>

The considered equirectangular tile is extracted from the entire panorama and is given by : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_1/demo_eqrtile.jpg?raw=true"height="256" width="256">
</p>

Using the equirectangular tile to rectilinear gnomonic projection algorithm, the following rectilinear image is obtained : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_1/demo_gnomonic-9.jpg?raw=true"height="256" width="256">
</p>

The gnomonic projection is performed assuming hypothesis that come from the specificities of the Eyesis4Pi camera data processing and should not be considered as a general projection algorithm.