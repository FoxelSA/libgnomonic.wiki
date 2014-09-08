## Overview

The uncentered equirectangular tile to rectilinear gnomonic projection algorithm inherit of the specificities of the [Elphel Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera. This projection is designed to be used when only a tile of the entire equirectangular mapping is avialable to perform gnomonic projection. Moreover, the algorithm takes into account the difference between gnomonic and tile center. It also rotates the image in order to retrieve the sensor orientation that fit camera calibration.

Considering the Eyesis4Pi data processing, the raw images coming from the sensors are heavily treated in term of chromatic aberrations and lense distortions. As a result, equirectangular tiles are provided by the process. This algorithm is set to retrieve the original sensor image from the tile, keeping all the performed correction. 

## Demonstration

Considering the following equirectangular tile coming from the data processing of one of the sensor of an Eyesis4Pi camera mounted on a car in the streets of Geneva : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/img/demo_uncentered-eqrtile-to-rect-eqr.jpg?raw=true"height="256">
</p>

and considering the specific camera calibration quantities the following rectilinear image is obtained : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/img/demo_uncentered-eqrtile-to-rect-rect.jpg?raw=true"height="256">
</p>

The obtained images orientation can be different according to the sensor orientation according to the camera frame. Here, a rotation has been applied to retrieve a natural view of the secne.