## SRM - Standard Refinement Modules<br />Kernel modules

<p align="justify">
The standard refinement modules (SRM) are responsible of data processing engaged
in the standard data storage structure. In this way, they are also responsible
of maintaining the storage structure through the management of the data processing.
</p>

<p align="justify">
The standard refinement modules are said standard in the way the data processing
interface they offer is identical from a module to another, providing and simple
and standardized front-end to data processing and storage management.
</p>

<p align="justify">
This repository contains the kernel standard refinement module. The kernel
modules are responsible of the most fundamental processing steps of the data
coming out of the digitizing devices. In other word, they offer a data processing
interface that allows to obtain most important and fundamental refined data that
can be used by external modules to produce more refined and complex results.
</p>

## Presentation

## Development

<p align="justify">
The <i>srm-kernel</i> is currently in beta. The master branch contains the state of the current beta version. Read the <a href="https://github.com/FoxelSA/srm-kernel/wiki/Development">development logs</a> for more information and documentation about the current state of the master branch.
</p>

## Dependencies

The _srm-kernel_ has been validated under Ubuntu 14.04 LTS and comes with the following package dependencies : 

* _

The _srm-kernel_ comes also with the following external dependencies : 

* _

that have to be installed following their own documentation.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/srm-kernel.git
    $ cd srm-kernel
    $ git checkout v0.1

To build the binaries directory using make, use the command : 

    $ make clean && make

To install or uninstall the binaries on the local computer, use the command : 

    # make install
    # make uninstall