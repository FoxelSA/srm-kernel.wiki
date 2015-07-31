## Overview

<p align="justify">
The <i>srm-elphel</i> module is dedicated validation and injection of the <a href="http://www3.elphel.com/index.php">Elphel</a> camera device data in the standard storage structure. In other word, in addition to the injection of the data in the structure, this module is also used to select data useful to be refined.
</p>

<p align="justify">
The srm-module is the part of the specific srm-modules that consider camera device raw data as their source classification. It then differs from other srm-modules in the way no source data node has to be provided, the module knowing itself where to search raw data.
</p>

## Presentation

<p align="justify">
The usage of this module is extremely simple requiring only the standard storage structure mount point and a collection of <i>MMSR</i> addresses. It means that this module does not require any specific parameter in addition to the <a href="https://github.com/FoxelSA/srm-kernel/wiki/Standard%20interface">standard interface</a> arguments and parameters.
</p>

## Demonstration