## Overview

This page gives the frame in which equirectangular mapping is interpreted in the three dimension according to the manifold it maps, usually a sphere. It also explains the relationship that links equirectangular mapping and the rectilinear mapping obtained through gnomonic projections.

## Equirectangular mapping

Considering the sphere mapped by the considered equirectangular mappings, the following images illustrates how the frame is set according to the sphere : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_2/frame.png?raw=true"width="512">
</p>

The equirectangular mapping of the sphere is provided through a bitmap structure that should have twice larger amount of pixel in the horizontal direction than in the elevation direction, fitting the mapping of the sphere. The extremity of the three dimensional frame __x__ vector is located at mid height of the mapping and contained in the first pixels column. The __y__ vector extremity is also located at mid height but contained in the pixels column at third quarter of the mapping horizon. The __z__ vector is obtained through cross product to retrive a direct frame.