The entry point to provide the initialization data is a configuration file. 

While the file can have any extension we use the *.ini extension because the format of the file is similar to *.ini files and most editor know how to color the data.

The configuration options are divided into sections:

# CV_Raster
The simulated domain is discretized into a raster where all the information is aggregated to. The following is a list of options to describe the rasterization of the domain

* __Ncells__ : is the total number of active pixels of the domain.
* __Nrows__ : is the number of rows of the raster
* __Ncols__ : is the number of the columns of the raster
* __Size__ : is the raster size.
* __Raster__ : is the the name of the file that contains the active area. 
The raster is a 2D array that contains -1 to the pixels that correspond to the area outside the domain. Every pixel in the active area contains a unique id from 0 to __Ncells-1__. 

The format of the file if the input is ASCII is 
```
ROW COL
```
or an HDF dataset with name `Raster` which contains a 2D array with -1 for the inactive areas and the linear indices for the active areas

# Data
The Data section provides the input files of the main data
* __MAPS__ : This is a file which containts all the background maps.
* __NO3__ a filename that contains a list of loading scenarios.

Each line in the file describes an N loading scenario as follows

[TYPE] [NAME] [filename]

where 

[TYPE] is one of the `GNLM` or `SWAT` flags

[NAME] is a descriptive name of the loading scenario that should not have any space or weird symbols. This name it is used in the incoming message in the `loadScen` variable.

[filename] is the path  where the data live. e.g

GNLM GNLM MantisData/GNLM_LU_NGW.dat

SWAT SWAT1 MantisData/SWAT_LOADING_SCEN_1.dat

SWAT SWAT2 MantisData/SWAT_LOADING_SCEN_2.dat

If the line starts with ```#``` then it is ignore. This is a way to comment lines.

* __WELLS__ A file that lists the files (one in each row) that contain the wells for each flow scenario.
* __URFS__ A file that lists the files (one in each row) that contain the URFS for each flow scenario.
* __UNSAT__ A file that contains the values of `Depth/Recharge`. 

* __Path__ If the path is not empty then all the input files will be relative to this path

# ServerOptions
Options specific to server
* __PORT__ The port number
* __NTHREADS__ The number of threads.
* __Prefix__ This is used as a prefix if ```DebugID``` is provided in the input scenario. It will use this prefix for the various files that are printed


 