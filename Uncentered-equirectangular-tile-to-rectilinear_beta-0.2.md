## Overview

The uncentered equirectangular tile to rectilinear gnomonic projection algorithm inherit of the specificities of the [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera. This projection is designed to be used when only a tile of the entire equirectangular mapping is available to perform gnomonic projection. 

Considering the Eyesis4Pi data processing, the raw images coming from the sensors are heavily treated in terms of chromatic aberrations and lense distortions. As a result, equirectangular tiles are provided by the process. This algorithm is set to retrieve the original sensor image from the tile, keeping all the performed corrections, and taking into account the differences between projection center and images centers. It also provides rectilinear images that fit the camera calibration in terms of orientation.

## Demonstration

The following image is provided by the data processing of an Eyesis4Pi mounted on a car in the streets of Geneva. The image is then a equirectangular mapping of one of the processed sensor images : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_1/demo_uncentered-eqrtile-to-rect-eqr.jpg?raw=true"height="256">
</p>

Considering the specific camera calibration quantities provided to the projection algorithm, the following rectilinear image is obtained : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_1/demo_uncentered-eqrtile-to-rect-rect.jpg?raw=true"height="256">
</p>

The obtained images orientation can be different according to the sensor orientation. Here, a rotation has been applied to retrieve a natural view of the secne.