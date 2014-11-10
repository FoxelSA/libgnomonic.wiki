## Overview

According to the fixed frame, the library allows to performs rotation of equirectangular mappings. This feature is typically used in case mapping are not aligned, in term of orentation, to a reference body such as earth local frame. An example is to align the mapping horizon to the mapping pixels defined horizontal axis.

This rotation is preformed considering the library standard three angles defined matrix. Considering the _azimuth_, the _elevation_ and the _roll_ angle associtated with the library standard frame, the rotation matrix is obtained as follow : 

    M(azimuth,elevation,roll) = Ry(elevation) Rz(azimuth) Rx(roll, P(x,y,z)

The initial mapping is rotated using the computed matrix as the frame sphere experience no transform. The rotated mapping is the projected on the invariant sphere to extract the rotated equirectangular mapping.

## Demonstration