## Overview

<p align="justify">
The <i>SRM</i> module standard interface is the usage common basis shared by all modules. Module being simple scripts, the standard interface is the formalism with which arguments and parameters are specified during script calls for data refinement processing.
</p>

## Presentation

<p align="justify">
The first element of the standard interface are given by simple rules that have to be followed by any srm-module being part of the kernel or not. Those rules fix the way argument and parameters are specified and the way data refinement results have to be stored.
</p>

<p align="justify">
The first rule modules are subject to is the following : 
</p>

> Any given argument, specified with '--' or '-' switches, has to come with a parameter. In other work, arguments cannot be given without one and only one parameter

## Standard interface