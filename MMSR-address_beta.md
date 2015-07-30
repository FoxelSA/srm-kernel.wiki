## Overview

<p align="justify">
This page gives the standard for <i>MMSR</i> addresses specification that is typically used by the standard refinement modules. <i>MMSR</i> addresses are used to point poses (camera captures) independently of their refinement stage. In other words, an <i>MMSR</i> describe specific poses taken by given camera at a given time of a given digitisation session. Those addresses are provided as module parameter to signify which data the modules have to process.
</p>

## Presentation

<p align="justify">
To identify poses without ambiguities a <i>MAC</i> address, a master timestamps, a segment timestamps and the timestamps range of the poses have to be given. <i>MMSR</i> addresses are the formalism used to specify those information. 
</p>

<p align="justify">
First of all, timestamps are build using an unix timestamps for the second part and a secondary token representing the microseconds of the event it describes separate with an underscore. As an example, the following line give each an valid timestamps : 
</p>

    1400683880_023612
    1451265121_823612

<p align="justify">
An <i>MMSR</i> address simply gives the required information needed to identify poses in a specific order and using the following format : 
</p>

    aa-bb-cc-dd-ee-ff/1400683811/1400683814/1400683880_023612-1400684104_023612

<p align="justify">
The first element of the address gives the camera <i>MAC</i> address when the second and third elements give the master and segment timestamps, respectively. Two timestamps are then given, separated by a minus, that gives the range of the poses pointed by the <i>MMSR</i> address. In order to point a single pose, the following address has to be given : 
</p>

    aa-bb-cc-dd-ee-ff/1400683811/1400683814/1400683880_023612-1400683880_023612

<p align="justify">
that only point the pose with timestamps <i>1400683880_023612</i>. Standard refinement module always expect poses specification using this formalism of <i>MMSR</i> addresses.
</p>