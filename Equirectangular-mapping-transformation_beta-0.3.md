## Overview

Assuming equirectangular mappings are related to sphere, their points are elements of the sphere it maps. Linear transformations can then be applied on those three-dimensionnal points. The library allows to apply such transformation giving a three by three matrix. It also offers a front-end function that builds rotation matrix that is then applied to the provided mapping. Rotations are typically used in case mapping are not aligned, in term of orentation, to a reference body such as earth local frame.

Considering rotation transformation and its specific front-end algorithm, the library standard three angles defined matrix is used. Considering the _azimuth_, the _elevation_ and the _roll_ angle associtated with the library standard frame, the rotation matrix is then obtained as follow : 

    M(azimuth,elevation,roll) = Ry(elevation) Rz(azimuth) Rx(roll)

The initial mapping is rotated using the computed matrix as the mapped sphere experience no transform. The rotated mapping is then projected on the invariant sphere to extract the rotated equirectangular mapping.

## Demonstration

To illustrate the rotation of equirectangular mapping, we consider the following mapping [_(copyright (c) Didier Mouron under CC BY-SA license)_](http://dreamsofmouron.com/) obtained using an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera : 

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

One has to keep in mind that such transformation on equirectangular mapping, even when considering high order interpolation schemes, affect the queality of the mapping. Large number of successive rotations will decrease the quality of the image.