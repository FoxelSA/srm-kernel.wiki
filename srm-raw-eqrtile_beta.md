## Overview

<p align="justify">
This refinement module is responsible of create tiles of image in equirectangular projection typically toward the creation of whole panoramas in the same projection. The equirectangular tiles are also used to produce rectilinear tiles for 3D-reconstruction taking advantage of the optical and chromatic correction performed by the module.
</p>

## Presentation

<p align="justify">
In addition to the <a href="https://github.com/FoxelSA/srm-kernel/wiki/Standard%20interface_beta">standard interface</a> argument and parameters, this module expects the following execution mode arguments and parameters : 
</p>

    -m [execution_mode]

    The parameter of this argument simply specifies the method used to
    compute the equirectangular tiles. If 'elphel-plugin' is specified
    the module considers the ImageJ-Elphel plugin for the computation
    of the tiles.

<p align="justify">
As described in the standard interface documentation, this module expects a parameter to the '-n' argument to determine the parentage of the data.
</p>

## Demonstration

<p align="justify">
The following command illustrates the module usage on a set of data contained in a single <a href="https://github.com/FoxelSA/srm-kernel/wiki/MMSR%20address_beta"><i>MMSR</i></a> range : 
</p>

