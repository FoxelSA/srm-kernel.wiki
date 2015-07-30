## Overview

<p align="justify">
This page gives the standard for <i>MMSR</i> addresses specification that is typically used by the standard refinement modules. <i>MMSR</i> addresses are used to point poses (camera captures) independently of their refinement stage. In other words, an <i>MMSR</i> describe specific poses taken by given camera at a given time of a given digitisation session. Those addresses are provided as module parameter to signify which data the modules have to process.
</p>

## Presentation

<p align="justify">
To identify a pose without ambiguities a <i>MAC</i> address, a master timestamps, a segment timestamps and the timestamps of the pose has to be given. <i>MMSR</i> addresses are the formalism used to specify those information. 
</p>

<p align="justify">
First of all, timestamps are build using an unix timestamps for the second part and a secondary token representing the microseconds of the event it describes separate with an underscore. As an example, the following line give each an valid timestamp : 
</p>

    1400683880_023612
    1451265121_823612



## Examples