## Overview

<p align="justify">
The <i>srm-elphel</i> module is dedicated to the validation and the injection of the <a href="http://www3.elphel.com/index.php">Elphel</a> camera device data in the standard storage structure. In other word, in addition to the injection of the data in the structure, this module is also used to select data useful to be refined leaving other data in the specific raw data structure.
</p>

<p align="justify">
The <i>srm-module</i> is the part of the specific <i>srm-modules</i> that consider camera device raw data as their source classification. It then differs from other <i>srm-modules</i> in the way no source data node has to be provided, the module knowing itself where to search raw data.
</p>

## Presentation

<p align="justify">
The usage of this module is extremely simple requiring only the standard storage structure mount point and a collection of <a href="https://github.com/FoxelSA/srm-kernel/wiki/MMSR%20address_v0.3"><i>MMSR</i></a> addresses. In other words, this module does not require any specific parameter in addition to those provided by the <a href="https://github.com/FoxelSA/srm-kernel/wiki/Standard%20interface_v0.3">standard interface</a>.
</p>

## Demonstration

<p align="justify">
Considering raw data coming from an Elphel camera device, the module usage can be simply illustrated by the following command : 
</p>

    srm-elphel --mount-point /path/to/storage\
               --address 00-0e-64-08-1b-6e/1400683811/1400683814/\
               1400683880_023612-1400684950_023612\
               --address 00-0e-64-08-1b-6e/1400683811/1400683814/\
               1400684000_023612-1400684104_023612\
               --thread 2

<p align="justify">
On this example, the module extract two ranges of pose of the raw data coming from an Elphel camera device and inject them in the standard storage structure in order to allow them to be refined with subsequent <i>srm-modules</i>. Two threads are allowed to performs the injection procedure on this example.
</p>