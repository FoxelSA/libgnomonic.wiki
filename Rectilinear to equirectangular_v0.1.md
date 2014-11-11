## Overview

The rectilinear to equirectangular mapping projection functions allow to reproject a rectilinear mapping back into the equirectangular mapping. This functionality is especially useful for edition of equirectangular projected panorama. It provides the possibility to edit such mapping working on rectilinear mapping that remove distortions appearing on panorama due to their specific representation.

## Demonstration

To illustrate the functionality offered by the library, we consider the following entire equirectangular mapping of a panorama [_(copyright (c) Didier Mouron under CC BY-SA license)_](http://dreamsofmouron.com/) : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_1/demo_equirectangular.jpeg?raw=true"height="256" width="512"> 
</p>

Starting by the extraction of a rectilinear mapping of a specific part of the panorama shown by the following image : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_1/demo_gnomonic-6.jpg?raw=true"height="256" width="256"> 
</p>

we want to edit the color of the couch. Because distortions have been removed, the couch is much more easy to edit in a standard image editor. After editing, the rectilinear to equirectangular functions can be called to reproject back the rectilinear image into the panorama.

Moreover, the library allow to use a blending mask to perform specific correction. Changing the color of the couch in the following way : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_1/demo_gnomonic-7.jpg?raw=true"height="256" width="256"> 
</p>

the specific area that has to be edited in the panorama can be defined using a blending mask. Because objects distortion have been removed by the gnomonic projection, the mask can be build easely : 


<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_1/demo_gnomonic-8.jpg?raw=true"height="256" width="256"> 
</p>

Using the blended rectilinear to equirectangular projection function, we can reproject the modification back into the original panorama : 


<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_1/demo_equirectangular-corr.jpeg?raw=true"height="256" width="512"> 
</p>

The couch has now a much more ugly color. Those functions allow to work on panorama edition by removing the distortion due to equirectangular mapping. As a typical example, parallax phenomena can be specifically reduced using this technic.