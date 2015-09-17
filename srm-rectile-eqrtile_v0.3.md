## Overview

<p align="justify">
This refinement module is used to compute the equirectangular representation of the rectilinear images coming from digitising devices. Its role is then simply to compute the conversion in equirectangular representation of the rectilinear source images. The provided equirectangular images are then tile images used to compose whole equirectangular panoramic images.
</p>

## Presentation

<p align="justify">
In addition to the <a href="https://github.com/FoxelSA/srm-kernel/wiki/Standard%20interface_v0.3">standard interface</a> arguments and parameters, this module expects the following execution mode arguments and parameters : 
</p>

    -m [parameter]

    The parameter of this argument simply specifies the method used
    to compute the equirectangular tiles. If 'norama-suite' is
    provided as parameter the software of the same name is
    considered.

<p align="justify">
As described in the standard interface documentation, this module expects a parameter to the '-n' argument to determine the parentage of the data.
</p>

## Demonstration

<p align="justify">
The following command illustrates the module script call on a set of camera poses all contained in a single <a href="https://github.com/FoxelSA/srm-kernel/wiki/MMSR%20address_v0.3"><i>MMSR</i></a> range : 
</p>

    srm-rectile-eqrtile --mount-point /path/to/storage\
                        --address 00-0e-64-08-1b-6e/1400683811/1400683814/\
                        1400683880_023612-1400684950_023612\
                        -n d759cf2a4830ef9f -m norama-suite\
                        --thread 2 --local-thread 2

<p align="justify">
On this example, the refinement process handled by this module is executed on two instances of the module kernel script each allowing two threads for the sub-process they have to handle.
</p>