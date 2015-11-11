## Overview

<p align="justify">
This module is responsible of the computation of whole panorama images provided in equirectangular projection based on tile images expected in the same projection. The considered tile images have to come with information on how assemble them to create the whole panoramic image.
</p>

## Presentation

<p align="justify">
In addition to the <a href="https://github.com/FoxelSA/srm-kernel/wiki/Standard%20interface_v0.4">standard interface</a> arguments and parameters, this module expects the following execution mode arguments and parameters : 
</p>

    -m [parameter]

    The parameter of this argument describe the method used by the
    module to compute the panorama images. If 'enblend' is provided,
    panoramas are created using the software of the same name. 

    -f [parameter]

    The parameter of this argument describe the output file format used 
    during panorama generation, possible formats are tiff and png. 

<p align="justify">
As described in the standard interface documentation, this module expects a parameter to the '-n' argument to determine the parentage of the data.
</p>

## Demonstration

<p align="justify">
The following command gives an example of the module script call for the processing of camera poses all contained within the same <a href="https://github.com/FoxelSA/srm-kernel/wiki/MMSR%20address_v0.4"><i>MMSR</i></a> range : 
</p>

    srm-eqrtile-panorama --mount-point /path/to/storage\
                         --address 00-0e-64-08-1b-6e/1400683811/1400683814/\
                         1400683880_023612-1400684950_023612\
                         -n 2825a3e461d54047 -m enblend -f tiff --thread 4

<p align="justify">
On this example, the refinement process handled by this module is executed on four instances of the module kernel script allowing only one thread to the sub-process they have to handle.
</p>