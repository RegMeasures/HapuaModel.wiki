The directory structure of the HapuaModel repository is:

## [hapuamod](../tree/master/hapuamod)
hapuamod is structured as a python "package" containing all of the main model code within python "modules". The main modules are:
* [core](../tree/master/hapuamod/core.py) - main code for running model, calls other modules and contains main time-stepping loop.
* [coast](../tree/master/hapuamod/coast.py) - calculation of longshore and cross-shore transport rates
* [riv](../tree/master/hapuamod/riv.py) - calculation of river hydrodynamics and bedload transport
* [mor](../tree/master/hapuamod/mor.py) - morphological updating including interaction of different model components
* [loadmod](../tree/master/hapuamod/loadmod.py) - reading model inputs and all required pre-processing/variable initialisation.
* [out](../tree/master/hapuamod/out.py) - functions to write model outputs to netCDF file.
* [geom](../tree/master/hapuamod/geom.py) - basic geometry functions for converting between real-world and model coordinate systems and dealing with spatial interaction of different model components.
* [visualise](../tree/master/hapuamod/visualise.py) - plotting functions
* [animation](../tree/master/hapuamod/animation.py) - function to create an animation by post-processing netCDF outputs.

## [inputs](../tree/master/inputs)
Inputs contains the model configuration file and other associated input files for an example model of the Hurunui Hapua.

## [preprocessing](../tree/master/preprocessing)
Preprocessing contains scripts to help prepare model inputs.

## [tests](../tree/master/tests)
Scripts to test different specific parts of model functionality during model development.