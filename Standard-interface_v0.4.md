## Overview

<p align="justify">
The <i>srm-modules</i> standard interface is the common basis shared by all modules. Module being simple scripts, the standard interface is the formalism with which arguments and parameters are specified during script calls for data refinement processing and storage.
</p>

<p align="justify">
Formally, pose <i>srm-modules</i> are made of two scripts, a main script used to call the refinement processing chain and a <i>kernel</i> script that implements the processing chain itself. Scripts are implemented in this way to allows usage of <i>GNU parallel</i> for parallel processing management. Cluster <i>srm-modules</i> consist in one single script that implements the whole processing chain, the parallelization of the task being left to the underlying softwares.
</p>

## Presentation

<p align="justify">
The first element of the standard interface is given through simple rules that have to be respected by any <i>srm-module</i> being part of the kernel or not. Those rules fix the way arguments and parameters are specified.
</p>

<p align="justify">
The first rule modules are subject to is related to the way arguments and parameters are handled to produce the module hash sum used for data refinement results storage : 
</p>

    Any given argument, specified with '--' or '-' switches, has to
    come with a parameter. In other words, arguments cannot be given
    without one and only one parameter

<p align="justify">
The second rules is also linked to the way module hash sums are computed on the basis of the command line : 
</p>

    An argument starting with '--' switch and its parameter are not 
    considered for the computation of the module hash sum. In other
    words, only arguments starting with '-' switch and their unique
    parameter are kept for the computation of the result storage
    hash value.

<p align="justify">
It follows that a <i>srm-module</i> called with the exact same arguments and parameters except for one single difference in the parameter of an '-' switch argument will generates two different hash sum and so two different storage locations for the refined data. This consideration motivates the last rule : 
</p>

    Arguments specified with '-' switch cannot have default values.

<p align="justify">
It means that an argument engaged in the computation of the hash sum required by the module has to be formally given at each <i>srm-module</i> call. The module has not the right to used a default value.
</p>

<p align="justify">
Finally, a last good practice about implementation in the <i>srm-module</i> kernel script concern re-processing of the same data using the same processing chain : <i>srm-module</i> have the responsibility to detects already processed data, at the level of the poses or the cluster, in order not to process them more than once. Moreover, <i>srm-modules</i> have to check if the forced reprocessing parameter is provided to reprocess already processed data.
</p>

## Standard interface

<p align="justify">
The standard interface formalise the way arguments and parameters not engaged in the computation of the <i>srm-module</i> hash sums have to be specified. Those arguments and parameters are common to all <i>srm-modules</i> and concern specification of the parameters that are not linked to the proper data refinement parameterisation. Starting with the data storage related arguments : 
</p>

    --mount-point

    The parameter of this argument gives the root path on which the 
    standard data storage is mounted on the considered computer

<p align="justify">
The following arguments are related to the <i>srm-module</i> script execution : 
</p>

    --display

    The parameter of this argument gives the execution mode of the
    srm-module. The default value is 'default' and trigger the
    module data refinement processing.

    If 'nodes' is provided and if the mount point of the standard
    storage structure is specified, the modules dumps on the
    standard error output the list of the storage node containing
    data that can be considered by the srm-module as input data.

    If 'hash' is provided, the module dumps on the standard error
    output the value of the hash it will create for the output data
    storage node considering the given arguments and their
    parameters.

    If 'iclass' or 'oclass' is provided as parameter, the module
    dumps in the standard error output the input and output
    classification of the input and output data it considers in its
    processing chain, respectively.

    --thread
    ----------------------------------------------------------------
    The parameter of this argument can be both a number or a path to
    a GNU parallel SSH configuration file in case of pose module and
    is a number in the case of cluster modules.

    If a number is provided, the module executes its task on the
    local machine using the provided number as thread count. If a
    configuration file is provided, the module uses it to specify
    GNU parallel the available nodes and threads count for its data
    processing.

    --local-thread

    The parameter of this argument has to be a number. Its default
    is one and is only available for pose modules.

    This parameter allows to improve parallel processing management
    by allowing locally parallelized software used by the module
    kernel script to be parallelized in addition to the parallel
    processing managed through GNU Parallel and main module script.

    Depending on the software they use, srm-modules have not the
    possibility to trigger parallel processing locally. In those
    cases, the parameter of this argument is simply ignored.

    --force

    If the parameter of this argument is 'false', the module do not
    reprocess data already processed. If 'true' is provided as
    parameter, the module process data and also reprocess data 
    already processed. The default value is 'false'.

<p align="justify">
Finally, the following arguments are used to signify to <i>srm-modules</i> which data have to be considered for the refinement they have to perform : 
</p>

    --address

    The parameter of this argument is a list of MMSR address,
    separated by commas, used to determine which poses have to be
    considered by the module processing stage.

    -n

    Formally, the parameter of this argument is not part of the
    standard interface being engage in the computation of the module 
    hash. Nevertheless it is documented here because it appears in
    each srm-module call.

    The parameter of this argument is used to identify the data 
    storage node to consider for searching poses to process using
    the provided MMSR addresses. A list of the possible node can be
    displayed using : 

        --display nodes (--mount-point required)

    as argument and parameter of the module.

<p align="justify">
More documentation about <i>MMSR</i> can be found on the following <a href="https://github.com/FoxelSA/srm-kernel/wiki/MMSR%20address_v0.3">page</a>.
</p>