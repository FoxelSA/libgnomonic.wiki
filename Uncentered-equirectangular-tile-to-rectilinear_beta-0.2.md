## Overview

The uncentered equirectangular tile to rectilinear gnomonic projection algorithm, as the centered one, inherit of the specificities of the [Elphel Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera. This projection is designed to be used when only a tile of the entire equirectangular mapping is avialable to perform gnomonic projection.

Considering the Eyesis4Pi data processing, the raw images coming from the sensors are heavily treated in term of chromatic aberrations and lense distortions. As a result, equirectangular tiles are provided by the process. This algorithm is set to retrieve the original sensor image from the tile, keeping all the performed correction. 

## Demonstration