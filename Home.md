Welcome to the ENKSARG wiki!

# Some doc here :
https://mycore.core-cloud.net/index.php/s/TSoc57lSsfYC3Qq
# Repositories
* Config    : store Makefiles configuration

* ASSIM     : input files for Enkf
* Tools     : sources for various stuff :perturbations of initial state...
* Prep_Routines : obs formating
* EnKF-MPI-Sarg : sources for Enkf

* Scripts : example of scripts 


# How to start
## Requirements
* fortran compiler
* netcdf [https://www.unidata.ucar.edu/software/netcdf](https://www.unidata.ucar.edu/software/netcdf)
* fftw [http://www.fftw.org](http://www.fftw.org)

## Set up your environment
* Create a file in OPTIBAT/Config containing your compiler name, options and path for the libraries. You may start from an existing one
* Copy or link this file as OPTIBAT/make.inc
* Edit seth_path.sh 
   * Configure the path to use if needed (default values are ok). 
   * Change the assimilation informations if needed. Default variables are dissipation and velocities, default ensemble size is 100
   
Everything is now ready !
## Compile
`gmake`

## Configure and try wkb model
* `cd WKB_MODEL` . By default all components (wkb, Enkf, Pre) , tools are compiled
* Edit the namelist and add the informations for your run
* Try wkb without assimilation `./wkb.exe`

## Try the assimilation mode using WKB

### Compile everything if not done
`cd OPTIBAT`
`gmake`

### Generate fake obs
`cd WKB_MODEL`

`./wkb.exe`

The file _shoreface_out.nc_ will be generated and used for pseudo obs.

### Copy the fake obs into DATA
Find the script 'copy_obs.sh' under the directory "/trunk/scripts/"

`./copy_obs.sh Nobs` with Nobs number of OBS in time

### Compile everything if not done
* `cd OPTIBAT`
* `gmake`

### Create initial state 
* `cd Scripts`
* 'create_pert_ensemble.sh`

It creates perturbated RUN/memXXX/shoreface_out.nc for the ensemble run. Input for perturbation is ASSIM/pert_param.in. 

### Launch assimilation cycle
* `cd Scripts`
* `./cycle_assimilation 0 N` is the master script to cycle on several assimilation cycles. It takes as argument date_begin and date_end. To start, by convention we choose date_begin (=step_model) as 0. The numbering of obs (=step_obs) is the number of the model step plus one.
* `./step_EnKF.sh date_begin step_model step_obs` performs one step in chaining the following operations
* `./build_obs.sh` put observations at correct format
* `./Run_ensemble.sh`runs the forecast
* `./create_forecast.sh` links the forecast results to the ENKF reppository
* `./EnKF`launches the Enkf


 


