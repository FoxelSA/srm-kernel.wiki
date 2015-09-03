## Overview

<p align="justify">
This refinement module is responsible of the creation of rectilinear tile image on the basis of raw data coming out of digitising devices. In other word, this module simply convert the raw data of the devices in their colorimetric (<i>RGB</i>) representation through debayering (demosaicing) process.
</p>

## Presentation

<p align="justify">
In addition to the <a href="https://github.com/FoxelSA/srm-kernel/wiki/Standard%20interface_v0.3">standard interface</a> argument and parameters, this module expects the following execution mode arguments and parameters : 
</p>

    -m [parameter]
    ----------------------------------------------------------------
    The parameter of this argument simply specifies the method used to
    compute the equirectangular tiles. If 'elphel-plugin' is specified
    the module considers the ImageJ-Elphel plugin for the computation
    of the tiles.

<p align="justify">
As described in the standard interface documentation, this module expects a parameter to the '-n' argument to determine the parentage of the data. Note also that providing local thread parameter has no effect for this specific module, the software it uses being not parallelized.
</p>

## Demonstration

<p align="justify">
The following command illustrates the module script call on a set of camera poses all contained in a single <a href="https://github.com/FoxelSA/srm-kernel/wiki/MMSR%20address_v0.3"><i>MMSR</i></a> range : 
</p>

    srm-raw-rectile --mount-point /path/to/storage\
                    --address 00-0e-64-08-1b-6e/1400683811/1400683814/\
                    1400683880_023612-1400684950_023612\
                    -n b7e875c4e210e73f -m dcraw\
                    --thread 2

<p align="justify">
On this example, the refinement process handled by this module is executed on two instance of the module kernel script.
</p>