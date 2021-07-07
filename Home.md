Welcome to the ENKSARG wiki!

# Repositories
* Config    : store Makefiles configuration
* Tools     : sources for various stuff :perturbations of initial state...
* Prep_Routines : obs formating
* EnKF-MPI-Sarg : sources for Enkf

* Scripts : example of scripts 


# How to start
## Requirements
* fortran compiler
* netcdf [https://www.unidata.ucar.edu/software/netcdf](https://www.unidata.ucar.edu/software/netcdf)
* optional : fftw [http://www.fftw.org](http://www.fftw.org)

## Set up your environment
* Create a file in ENKSARG/Config containing your compiler name, options and path for the libraries. You may start from an existing one
* Copy or link this file as OPTIBAT/make.inc
* Edit seth_path.sh (to be changed)
   * Configure the path to use if needed (default values are ok). 
   * Change the assimilation informations if needed. 
   
Everything is now ready !
## Compile
`gmake`

# How to Use

## 1. Build observations
### Execution 
* `cd Prep_Routines`
* edit the namelist
*  `./prep_obs_sarg`
### Output
* observations.uf : binary file of data (new format) used by Enkf
* observations-SARGC.nc : observations 1D (new format) in netcdf used by Enkf for diagnostic
* Observations_2D.nc : optional file with observation in2D
### Description of the routines in Prep_Routines/src
* p_prep_obs_sarg.F90 : read, format and write the data
### Data format :

>   type measurement
>
>      real d                       ! Measurement value 
>      real var                     ! Error variance of measurement
>      character(len=OBSTYPESTRLEN) id ! Type, can be one of those:
>                                   ! 'SST' 'SLA' 'ICEC' 'SAL' 'TEM'
>                                   ! 'GSAL' 'GTEM' 'TSLA'
>      real lon                     ! Longitude position
>      real lat                     ! Latitude position
>      real depth                   ! depths of position
>      integer ipiv                 ! i-pivot point in grid
>      integer jpiv                 ! j-pivot point in grid
>      integer ns                   ! representativity in mod cells (meas. support)
>                                   ! ns=0 means: point measurements
>                                   ! used in m_Generate_element_Sij.F90
>      real a1                      ! bilinear coefficient (for ni=0)
>      real a2                      ! bilinear coefficient
>      real a3                      ! bilinear coefficient
>      real a4                      ! bilinear coefficient
>      logical status               ! active or not
>      integer i_orig_grid          ! KAL - orig grid index for ice drift
>                                   ! processing
>      integer j_orig_grid          ! orig grid index
>      real h                       ! PS - layer thickness, sorry for that
>      integer date                 ! FanF - age of the data
>      integer orig_id              ! PS - used in superobing
>   end type measurement


## 2. Create initial state
### Execution 
* `cd Tools`
* edit namelist (pert_param.in)
* `./create_paramSARG_ensemble.sh`
### Description of the routines in Tools/src
* p_create_paramSARG_ensemble.F90 : main program, read an initial file, call perturabtions on the size of the ensemble N (for initial state and parameters),  and write N members
* m_paramSARG_ensemble.F90 :


## 3. Launch analysis
### Execution 
* `cd EnKF-MPI-Sarg`
* edit namelist (pert_param.in)
* `./Enkf`
### Description of the routines in EnKF-MPI-Sarg/src
*  :
*  :

## 4. Example of a full assimilation cycle
* `cd Scripts`
* `./cycle_assimilation 0 N` is the master script to cycle on several assimilation cycles. It takes as argument date_begin and date_end. To start, by convention we choose date_begin (=step_model) as 0. The numbering of obs (=step_obs) is the number of the model step plus one.
* `./step_EnKF.sh date_begin step_model step_obs` performs one step in chaining the following operations
* `./build_obs.sh` put observations at correct format
* `./Run_ensemble.sh`runs the forecast
* `./create_forecast.sh` links the forecast results to the ENKF reppository
* `./EnKF`launches the Enkf


 


