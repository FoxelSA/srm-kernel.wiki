## Overview

<p align="justify">
This page is committed to the specific implementation of the <a href="https://github.com/FoxelSA/imagej-elphel"><i>imagej-elphel</i></a> plug-in and the related installation of <a href="http://fiji.sc/Fiji"><i>Fiji/ImageJ</i></a> software.
</p>

## ImageJ installation

<p align="justify">
The installation starts by getting the software implementation package : 
</p>

    $ cd /some/install/path/
    $ wget http://jenkins.imagej.net/job/Stable-Fiji/\
           lastSuccessfulBuild/artifact/fiji-linux64.tar.gz

<p align="justify">
Simply unpack the downloaded package as follows : 
</p>

    $ tar -vxf fiji-linux64-20140602.tar.gz

<p align="justify">
To finish the installation, it is a good practice to run the software once in order for it to complete it implementation (mostly regarding java environment). The last steps simply consist in creating a soft link as follows : 
</p>

    # ln -s /some/install/path/Fiji.app/ImageJ-linux64 /usr/bin/ImageJ-linux64

<p align="justify">
in order to add <i>Fiji/ImageJ</i> in the standard path variable.
</p>

## ImageJ-Elphel installation

<p align="justify">
As soon as <i>Fiji/ImageJ</i> is installed as previously described, the <i>ImageJ-Elphel</i> plugin is installed as follows. First get the plugin source files :  
</p>

    $ cd /some/install/path/Fiji.app/plugins
    $ git clone https://github.com/F0x06/imagej-elphel.git Elphel-git
    $ mv Elphel-git/src/main/java/ ./Elphel
    $ rm -rf ./Elphel-git/

<p align="justify">
The plugin is simply built using the following command : 
</p>

    $ ../ImageJ-linux64 --headless \
                        --compile-and-run Elphel/Eyesis_Correction.java

<p align="justify">
without taking into account the error on missing <i>XML</i> configuration file.
</p>