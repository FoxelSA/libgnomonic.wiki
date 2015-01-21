## Overview

This page gives the frame in which equirectangular mappings are interpreted in the three dimension according to the manifold it maps, usually a sphere. It also explains the relationship that links equirectangular mappings and the rectilinear mappings obtained through implemented gnomonic projection algorithms.

## Equirectangular mapping

Considering the mapped sphere by an equirectangular mapping, the following image illustrates how the frame is set according to this sphere : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_3/frame.png?raw=true"width="512">
<br>
<i>Mapped sphere frame with x (red), y (green) and z (blue) axis</i>
</p>

The equirectangular mapping of the sphere is provided through a bitmap structure that should have twice the amount of pixels in the horizontal direction (width) rather than in the elevation direction (height). Considering the mapping frame, the extremity of the three dimensional frame __x__ vector is located at mid height and contained in the first pixels column (from left edge) of the mapping bitmap. The __y__ vector extremity is also located at mid height but contained in the pixels column at the third quarter (left) of the mapping horizon. The __z__ vector extremity, formally, is the top pixels line of the mapping.

## Rectilinear mapping

The rectilinear plane on which rectilinear mappings are built is always located as illustrated on the previous image, in yellow. The focal length defines the distance to the origin of the mapped sphere and the intersection between __x__ direction and the rectilinear plane always defines the center of the gnomonic projection.

The size of the recilinear image is set using its size in pixels and the pixels size, assumed to be the same on both directions. Pixel size and focal length are waited in millimeters by the implemented algorithms.

In order to select the desired part of the equirectangular mapping that is projected on the rectilinear plane, three rotation matrices are considered defined by the _azimuth_, the _elevation_ and the _roll_ angles. Considering a pixel in the rectilinear plane _(x,y,z)_, part of the desired rectilinear image, the corresponding point of the equirectangular mapping is obtained using the transformation : 

    (X,Y) = T(Ry(elevation, Rz(azimuth, Rx(roll, P(x,y,z)))))

where _(X,Y)_ are the pixel coordinates on the equirectangular mapping. The _P_ projection brings the point on the sphere along its radius. The _Rx_ rotates the obtained point of the sphere around the __x__ vector with angle _roll_. The _Rz_ and _Ry_ do the same according to __z__ and __y__ and _azimuth_ and _elevation_ angles, respectively. The _T_ operator simply convert the angular position of the resulting point in equirectangular mapping pixel coordinates.