## Presentation

For each function that performs a projection, the interpolation method it use has to be given as parameter. Three interpolation methods are provided by the library. The first one is a fast order two interpolation method that provide bilinear interpolation. The second one is a order four bicubic interpolation method for quality preservation without inducing a too heavy computation load. The last one is a order six interpolation method that ensure an high fidelity of the result but induce more computation load.

## Demonstration

To illustrate the results of the different interpolation methods, we consider the following panorama given by this equirectangular mapping _(copyright (c) Didier Mouron under CC BY-SA license)_ : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/img/demo_equirectangular.jpeg?raw=true"height="256" width="512"> 
</p>

Choosing very small apperture angle on a specific area of the panorama, we obtain a very low resolution rectilinear projection. The following image shows the results using the bilinear interpolation method : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/img/demo_gnomonic-3.jpg?raw=true"height="256" width="256"> 
</p>

Using the order four bicubic interpolation method, the following rectilinear projection is obtained : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/img/demo_gnomonic-4.jpg?raw=true"height="256" width="256"> 
</p>

Finally, considering the order six interpolation method, the obtained rectilinear projection is shown by the following image : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/img/demo_gnomonic-5.jpg?raw=true"height="256" width="256"> 
</p>

One can see that quality increases with the order of the selected interpolation method. The order two method should be used for dynamic rendering. For static results, bicubic interpolation should be considered in order to preserve image quality. The order six method should be considered only in case where quality conservation is mendatory. This can be the case when extracted rectilinear projections have to be reprojected back into the original equirectangular.