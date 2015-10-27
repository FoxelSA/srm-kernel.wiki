## Overview

<p align="justify">
</p>

## Presentation

<p align="justify">
In addition to the <a href="https://github.com/FoxelSA/srm-kernel/wiki/Standard%20interface_v0.4">standard interface</a> arguments and parameters, this module expects the following execution mode arguments and parameters : 
</p>

    -m [parameter]

    The parameter of this argument describe the method used by the
    module to compute the HDR panorama images. If 'enfuse' is
    provided, HDR panoramas are created using the software of the
    same name. 

<p align="justify">
As described in the standard interface documentation, this module expects a parameter to the '-n' argument to determine the parentage of the data.
</p>

## Demonstration

<p align="justify">
</p>

    srm-rectile-cloud --mount-point /foxel/mnt/zfs/labs/Laboratory-of-Certification/storage-certification\
                      -n ed14ba8afc9164ad -m openmvg -o crown -d omvs \
                      --address 00-0e-64-08-1b-6e/1434060322/1434060325/1434061060_772040-1434061076_772040,\
                      00-0e-64-08-1b-6e/1434060322/1434060325/1434061132_772040-1434061154_772040\
                      --thread 4

<p align="justify">
This module being a cluster module, the consideration of the thread number allocated for the processing depends on the underlying software. In this case, <i>openMVG</i> and <i>openMVS</i> considers the four thread provided as parameter.
</p>