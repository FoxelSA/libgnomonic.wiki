## Overview

Assuming equirectangular mappings are related to sphere, their points are elements of the sphere it maps. Linear transformations can then be applied on those three-dimensionnal points. The library allows to apply such transformation giving a three by three matrix. It also offers a front-end algorithms that builds rotation matrix with three angles. Rotations are typically used in case mapping are not aligned, in term of orentation, to a reference body such as earth local frame.

The points that correspond to the input equirectangular mapping are placed in the three-dimensional frame before to apply the linear transform. Initially, the points are element of a sphere that is invarient during the linear transformation. If the image points set of the transformation is a sub-set of the sphere, the output mapping is computed by spherical deprojection. Otherwise, each point is interpreted as element of a sphere defined by its distance to origin to perform the spherical deprojection.

Considering the rotation transformation specific front-end algorithm, the following matrix : 

    M(azimuth,elevation,roll) = Ry(elevation) Rz(azimuth) Rx(roll)

is built using the three provided angles according to library standard frame.

## Demonstration

To illustrate the results of linear transformations, we consider rotation transformations and the following mapping [_(copyright (c) Didier Mouron under CC BY-SA license)_](http://dreamsofmouron.com/) obtained using an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_3/equirectangular.jpg?raw=true" height="256" width="512"> 
</p>

Considering and _azimuth_ angle of _90_ degrees and an _elevation_ angle of minus _90_ degrees, the following rotated equirectangular mapping is obtained : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_3/rot-yz-equirectangular.jpg?raw=true" height="256" width="512"> 
</p>

The following equirectangular mapping is obtained considering an _elevation_ angle of minus _90_ degrees and a _roll_ angle of _180_ degrees : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_3/rot-xy-equirectangular.jpg?raw=true" height="256" width="512"> 
</p>

One has to keep in mind that such transformation on equirectangular mapping, even when considering high order interpolation schemes, affect the quality of the mapping. Large number of successive transformations can decrease the quality of the image.