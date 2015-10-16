## Overview

<p align="justify">
The <i>srm-panorama-hdrpanorama</i> cluster modules considers panoramas as source data and compute an high dynamic range (<i>HDR</i>) panorama. The source panoramas has then to be different exposure of the same panorama in order to produce the desired result.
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
The following command gives an example of the module script call for the computation of an <i>HDR</i> panorama based on three exposure of the same panorama : 
</p>

    srm-panorama-hdrpanorama --mount-point /path/to/storage\
                             --address 00-0e-64-08-1b-6e/1400683811/1400683814/\
                             1400683880_023612-1400683880_023612,\
                             00-0e-64-08-1b-6e/1400683811/1400683814/\
                             1400683890_023612-1400683890_023612,\
                             00-0e-64-08-1b-6e/1400683811/1400683814/\
                             1400683910_023612-1400683910_023612,\
                             -n 80440a7ac320f14e -m enfuse --thread 4

<p align="justify">
This module being a cluster module, the consideration of the thread number allocated for the processing depends on the underlying software. In this case, <i>enfuse</i> considers the four thread provided as parameter.
</p>