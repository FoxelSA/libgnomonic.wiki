## Overview

The equirectangular rotation transformation allows to apply three angle rotation, according to the three frame unit vectors, of the equirectangular mapping. This function is typically used when the camera that takes a panorama is not aligned with scene natural horizon in order to straighten it up.

The applied rotation transform brings the original panorama on the rotated one using the following expression : considering the three rotation matrices associated to the basic vectors, the rotation transform is given by :

	R(x,y,z) = R_z(z) R_y(y) R_x(x)

The **x** and **y** basis vectors are coplanar with the equirectangular horizon plane of the original mapping and **x** is pointing toward the equirectangle mapping left edge, when the **y** one point the last quarter of the mapping.

## Demonstration

To illustrate the rotation transformation, the following equirectangular mapping of a panorama obtained using an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera [_(copyright (c) Didier Mouron under CC BY-SA license)_](http://dreamsofmouron.com/) : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_1/demo_equirectangular.jpeg?raw=true"height="256" width="512"> 
</p>

The following equirectangular mapping is obtained using a rotation of 45 degrees along the **x** axis of the previous mapping : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_1/demo_equirectangular-rotx.jpg?raw=true"height="256" width="512"> 
</p>

The following mapping is obtained through a 45 degrees rotation along the **y** axis : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_1/demo_equirectangular-roty.jpg?raw=true"height="256" width="512"> 
</p>

This last single angle rotation example is obtained considering a 45 degrees rotation along the **y** axis : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_1/demo_equirectangular-rotz.jpg?raw=true"height="256" width="512"> 
</p>

The rotation transformation can apply multiple rotation angles at the same time. The following equirectangular mapping is obtained with a 45 degrees rotation along each unit vector : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_1/demo_equirectangular-rotxyz.jpg?raw=true"height="256" width="512"> 
</p>

One as to keep in mind that such transformation, even considering a high order interpolation method, has effect on the image. Significant number of successive transformations decrease the quality of the image.