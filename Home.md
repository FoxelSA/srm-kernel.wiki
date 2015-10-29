## Standard Refinement Modules<br />Kernel modules - srm-kernel 0.4.1

<p align="justify">
The standard refinement modules (<i>SRM</i>) are responsible of data processing engaged in the standard data storage structure. In this way, they are also responsible of maintaining the storage structure through the management of the processed data.
</p>

<p align="justify">
The standard refinement modules are designated as standard in the way the data processing interface they offer is identical from a module to another, providing a simple and standardised front-end to data processing and storage management.
</p>

<p align="justify">
This repository contains the kernel standard refinement module. The kernel modules are responsible of the most fundamental processing steps of the data coming out of the digitising devices. In other word, they offer a data processing interface that allows to obtain most important and fundamental refined data that can be used by external modules to produce more refined and complex results.
</p>

## Presentation

<p align="justify">
The <i>srm-modules</i>, being part of the kernel or not, offer a standardised interface for data refinement processing. This standardisation is deeply linked to the standardisation of the data storage structure. The following page gives the description of the modules standard interface : 
</p>

* [Module standard interface](Standard interface_v0.4)

<p align="justify">
Two major type of refinement module are offered : pose modules and cluster modules. Pose modules are used to refine pose producing refined data at the level of the pose, the results still being considered as poses. Cluster modules consider more than one pose as source data to produce more complicated results that becomes a refinement of a collection of poses. The following pages give the documentation of each implemented kernel pose <i>srm-module</i> explaining all their specificities : 
</p>

* [Elphel injection module - srm-elphel](srm-elphel_v0.4)
* [Raw to equirectangular tile module - srm-raw-eqrtile](srm-raw-eqrtile_v0.4)
* [Raw to rectilinear tile module - srm-raw-rectile](srm-raw-rectile_v0.4)
* [Rectilinear to equirectangular tile module - srm-rectile-eqrtile](srm-rectile-eqrtile_v0.4)
* [Equirectangular tile to rectilinear - srm-eqrtile-rectile](srm-eqrtile-rectile_v0.4)
* [Equirectangular tile to panorama - srm-eqrtile-panorama](srm-eqrtile-panorama_v0.4)
* [Panorama to panorama - srm-panorama-panorama](srm-panorama-panorama_v0.4)

<p align="justify">
The following pages give the documentation of each implemented kernel cluster <i>srm-module</i> : 
</p>

* [Panorama to HDR panorama - srm-panorama-hdrpanorama](srm-panorama-hdrpanorama_v0.4)
* [Rectilinear to point cloud - srm-rectile-cloud](srm-rectile-cloud_v0.4.1)

<p align="justify">
Being central in the module standard interface and linked to the standardised data storage structure, the <i>MMSR</i> addresses standardisation is described on the following page : 
</p>

* [MMSR address standard](MMSR address_v0.4)

## Development

<p align="justify">
The <i>srm-kernel</i> current release is 0.4.1 (v0.4.1). The master branch contains the state of the current beta version. Read the <a href="https://github.com/FoxelSA/srm-kernel/wiki/Development">development logs</a> for more information and documentation about the current state of the master branch.
</p>

## Dependencies

<p align="justify">
The <i>srm-kernel</i> has been validated under Ubuntu 14.04 LTS and comes with the following package dependencies : 
</p>

* __bash__
* __coreutils__
* __parallel__
* __enblend__
* __enfuse__
* __dcraw__
* __imagemagick__
* __rsync__
* __exiv2__
* __libtiff-tools__

<p align="justify">
The <i>srm-kernel</i> comes also with the following external dependencies : 
</p>

* __Fiji/ImageJ__ <[Official site](http://fiji.sc/Fiji)> - [Specific instructions](ImageJ-Elphel instruction_v0.4)
* __imagej-elphel__ <[Github repository](https://github.com/FoxelSA/imagej-elphel)> - [Specific instructions](ImageJ-Elphel instruction_v0.4)
* __norama-suite 0.3.1__ <[Github repository](https://github.com/FoxelSA/norama-suite)>
* __Movie2DNG__ <[Github repository](https://github.com/FoxelSA/Movie2DNG)>
* __openMVG 0.8__
* __openMVS__

<p align="justify">
that have to be installed following their own documentation.
</p>

## Compilation

<p align="justify">
To clone the repository, use the command : 
</p>

    $ git clone https://github.com/FoxelSA/srm-kernel.git
    $ cd srm-kernel
    $ git checkout v0.4.1

<p align="justify">
To build the binaries directory using make, use the command : 
</p>

    $ make clean && make

<p align="justify">
To install or uninstall the binaries on the local computer, use the command : 
</p>

    # make install
    # make uninstall