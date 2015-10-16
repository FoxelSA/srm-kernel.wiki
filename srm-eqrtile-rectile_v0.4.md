## Overview

<p align="justify">
This module is considered to compute the rectilinear representation of the images coming from the digitising devices based on their equirectangular projection.
</p>

<p align="justify">
Traditionally, equirectangular mapping of the tile images are obtained using rectilinear images as source data. Some software producing only equirectangular tile images as output results, this module can by used to retrieve the rectilinear images.
</p>

## Presentation

<p align="justify">
In addition to the <a href="https://github.com/FoxelSA/srm-kernel/wiki/Standard%20interface_v0.4">standard interface</a> arguments and parameters, this module expects the following execution mode arguments and parameters : 
</p>

    -m [parameter]

    The parameter of this argument simply specifies the method used
    to compute the rectilinear tiles. If 'norama-suite' is provided
    as parameter the software of the same name is considered.

<p align="justify">
As described in the standard interface documentation, this module expects a parameter to the '-n' argument to determine the parentage of the data.
</p>

## Demonstration

<p align="justify">
The following command illustrates the module script call on a set of camera poses all contained in a single <a href="https://github.com/FoxelSA/srm-kernel/wiki/MMSR%20address_v0.4"><i>MMSR</i></a> range : 
</p>

    srm-eqrtile-rectile --mount-point /path/to/storage\
                        --address 00-0e-64-08-1b-6e/1400683811/1400683814/\
                        1400683880_023612-1400684950_023612\
                        -n 2825a3e461d54047 -m norama-suite\
                        --thread 2 --local-thread 2

<p align="justify">
On this example, the refinement process handled by this module is executed on two instances of the module kernel script each allowing two threads for the sub-process they have to handle.
</p>