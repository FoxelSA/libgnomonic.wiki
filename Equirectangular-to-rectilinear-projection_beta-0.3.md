## Overview

The library offers a generic algorithm for gnomonic projection allowing to compute rectilinear images from equirectangular mappings or single tiles extracted from an entire mapping. Formally, all other implemented gnomonic projection features are simple front-ends to this last generic algorithm.

The library offers three different ways of obtaining rectilinear images from equirectangular mappings, each offering a specific simplification of the parameters needed by the generic algorithm. The first simplification is offered by the centered-specific projection that assume a gnomonic projection center that corresponds to the center of the computed rectilinear image.

The second simplification is related to equirectangular mapping tiles coming from post-processed [Elphel](http://www3.elphel.com/index.php) camera sensor images. This front-end to the generic algorithm waits parameters that correspond to Elphel calibration standards and performs the conversion between Elphel-specific frame and the library frame.

The third simplification expects an entire equirectangular mapping to compute a rectilinear image that is defined by three direction angles and an horizontal apperture angle. The vertical apperture angle is deduced considering the desired rectilinear image width and height ratio. The focal length and pixel size of the rectilinear image are also deduced from rectilinear image size and projection apperture angles.

The generic algorithm, and so all of its front-ends, can handle _rgb_ and _rgba_ images. If the input image has no alphal channel, a _rgb_ to _rgb_ drawing is performed. If the input image has an alpha channel, it is used as input transparency (zero being perfect transparency of source pixels). Moreover, the alpha channel of the input image is drawn in the alpha channel of the rectilinear output image when available.

## Demonstration

To illustrate the results of the gnomonic projection algorithms provided by the library, the following entire equirectangular mapping [_(copyright (c) Didier Mouron under CC BY-SA license)_](http://dreamsofmouron.com/) captured using an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera is considered :

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_2/equirectangular.jpg?raw=true" height="256" width="512"> 
</p>

An equirectangular tile is extracted from the entire mapping and is given by the following image : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_2/equirectangular-tile.jpg?raw=true" height="256" width="256"> 
</p>

Using the generic gnomonic projection algorithm with an _azimuth_ angle of _45_ degrees and _elevation_ and _roll_ angles set to zero, a focal length of _7_ _mm_, a pixel size of _0.05_ _mm_ and a shift of the gnomonic projection center of _10_ pixels in both direction according to rectilinear image center, the following rectilinear image is obtained : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_2/generic-rectilinear.jpg?raw=true" height="256" width="256"> 
</p>

With the considered equirectangular tile and the provided projection parameters, each pixel of the rectilinear image has an antecedent on the equirectangular tile. When this condition is not satisfied, the rectilinear pixels without equirectangular antecedents are left untouched.

Considering now the entire equirectangular mapping and the apperture-specific gnomonic projection algorithm and taking _270_ degrees as _azimuth_ angle, zero for both _elevation_ and _roll_ angles and an apperture of _90_ degrees, the following rectilinear image is obtained : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_2/apperture-rectilinear.jpg?raw=true" height="256" width="256"> 
</p>

Adding a specific _alpha_ mask to the equirectangular mapping and performing the same gnomonic projection taking the previous rectilinear image as initialization, the following rectilinear image correction can be made using algorithm alpha channel management : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_2/apperture-rectilinear-mask.jpg?raw=true" height="256" width="256"> 
</p>

The couch as now a much more epic color.