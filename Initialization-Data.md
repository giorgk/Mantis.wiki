Mantis reads the initialization data from a configuration file as follows:
```
MantisServer.exe -c config.ini
```


While the file can have any extension we use the *.ini extension because the format of the file is similar to *.ini files and most editor know how to color the data.

The configuration options are divided into sections:</br>
The section names are enclosed in square brackets

# [CV_Raster]
The simulated domain is discretized into a raster where all the information is aggregated to. The following is a list of options that describe the rasterization of the domain:

* __Ncells__ : is the total number of active pixels of the domain.
* __Nrows__ : is the number of rows of the raster
* __Ncols__ : is the number of the columns of the raster
* __Raster__ : is the the name of the file that contains the active area. 
The raster is a 2D array that contains -1 to the pixels that correspond to the area outside the domain. Every pixel in the active area contains a unique id from 0 to __Ncells-1__. 

The format of the file if the input is ASCII is 
```
ROW COL
```
or an HDF dataset with name `Raster` which contains a 2D array with -1 for the inactive areas and the linear indices for the active areas

## Example code
Here is an example code how to prepare the raster for Central Valley. Since we are using the same raster as in other application first we are going to load a few data from the [GNLM repository](https://github.com/ucd-cws/nitrates-cv/)
```
gnlm_years = 1945:15:2050;
for ii = 1:5
    LU{ii,1} = double(imread(fullfile('GNLM',['model_input_LU' num2str(gnlm_years(ii)) '.tif'])));
end
for ii = 1:8
    NGW{ii,1} = double(imread(fullfile('GNLM',['Ngw_' num2str(gnlm_years(ii)) '.tif'])));
end
```
We Identify as active cells the ones that have information to at least one of the above maps
```
CVpixels  = false(size(LU{1,1}));
for ii = 1:length(LU)
    CVpixels(LU{ii} > 0) = true;
end
for ii = 1:length(NGW)
    CVpixels(NGW{ii} > 0) = true;
end
```
Create a linear index for the pixels
```
[CVpixels_II, CVpixels_JJ] = find(CVpixels);
CVpixels_lin_ind = sub2ind(size(CVpixels),CVpixels_II, CVpixels_JJ);
```
Write a raster with the active indices positions
```
CVpixel_pos = zeros(size(CVpixels));
CVpixel_pos(CVpixels_lin_ind) = [1:length(CVpixels_lin_ind)]';
```
Write the active raster indices to HDF5 format. Here we print the entire 2D raster map
```
h5create('CVraster.h5','/Raster',[size(CVpixel_pos,1) size(CVpixel_pos,2)], 'Datatype','int32');
h5write('CVraster.h5','/Raster', (CVpixel_pos-1));
```
Write the active raster indices as ASCII file. Here we write only the active indices
```
fid = fopen('CVraster.mnts','w');
fprintf(fid,'%d %d\n',[CVpixels_II-1 CVpixels_JJ-1]');
fclose(fid);
```


# [Data]
The Data section provides the input files of the main data
## __MAPS__
This is a file which contains all the background maps. 
This file contains only the names of the background maps and subregions not the actual geometry.
The format of the file is as follows:
```
Nbmaps
bMapName Nregions
RegionName1
:
:
RegionNameNregions
(repeat Nbmaps)
```

## __NO3__ 
This is a filename that contains a list of the loading scenarios.

Each line in the file describes an N loading scenario as follows
```
TYPE NAME UNIT filename
```
where 

* TYPE:  is one of the `GNLM`, `SWAT` or `RASTER` keywords.
* NAME: is a descriptive name of the loading scenario that should not have any spaces or symbols. This name it is used in the incoming message in the `loadScen` variable.
* UNIT: is either `CONC` or `MASS`, depending the type of loading. If the type is `MASS` then it is converted to concentration during the simulation. The units are `mg/l` for `CONC` and `kg/ha/year` for `MASS`. 
* filename: is the name along with the path

For example
```
GNLM GNLM MASS MantisData/GNLM_LU_NGW
SWAT SWAT1 CONC MantisData/SWAT_LOADING_SCEN_1
SWAT SWAT2 CONC MantisData/SWAT_LOADING_SCEN_2.h5
RASTER TESTLOAD CONC ../../path/to/test01Load.h5
```
If the line starts with `#` then it is ignored. This is a way to comment lines.

### GNLM
The [GNLM loading](https://github.com/ucd-cws/nitrates-cv/) estimates the nitrate loading from 1945 to 2050 with 15 years increment ([see the map](https://giorgk.users.earthengine.app/view/no3load)). Besides the loading the land use is also changing at the same intervals until 2005. After that the land use remains constant.
There are two option for preparing the input files: ASCII and HDF5
* ASCII </br>
For the ASCII option two files are required
    - #######.idxlu </br> The format of the idxlu file is the following
    ```
    Npixels Ndata
    id LU1 LU2 LU3 ...
    :
    ```
    where `Npixels` is the number of rows in the file which should be identical with the `Ncells` of the CV_Raster and `Ndata` is the number of columns which is equal to the land use changes + 1. The `id` is the row of the `.nload`. The `LU1, LU2` etc are the land use codes for the years 1945:15:2005.    
    - #######.nload </br> The format of the nload file is
    ```
    Nrows Ndata
    N1 N2 N3 ...
    ```   
    where `Nrows` is the number of rows of the file and `Ndata` is the number of columns. `N1 N2` are the loading values.</br>
    To calculate the loading of a streamline we start from the I,J cell that the streamline gets its loading. The I,J cell is converted to linear index _lidx_ with the help of CV_RASTER which points to the _lidx_<sup>th</sup> row of the idxlu table. Using the id of the  _lidx_<sup>th</sup> row we read the nitrate time series from the  _id_<sup>th</sup> row of the nload file. The reduction of loading is based on the year and the crop type of the idxlu table. </br> The filename for the ASCII option should be given without the suffixes .idxlu and .nload.


* HDF5 </br>
The HDF5 format includes the data of the two files into one as different data sets. In particular three data sets are expected
    - **LU** which contains the `LU1 LU12 ...` values without the `id`
    - **Nidx** which containts the id only
    - **NLoad** contains the `N1 N2 N3 ...` data

### SWAT
The SWAT type is identical to GNLM in terms of file organization. The difference is that SWAT has only one `LU` value and 25 `N` yearly values which are repeated for the past and future years.

### RASTER
The RASTER type allows to setup unique loading values at each cell of the CV Raster which remain constant over the entire simulation.

The following snippet shows how to prepare a `RASTER` N loading type.
```
testLoad = [100*rand(length(CVpixels_JJ),1) 50*rand(length(CVpixels_JJ),1)];
h5create('test01Load.h5','/Data',[size(testLoad,1) size(testLoad,2)], 'Datatype','single');
h5write('test01Load.h5', '/Data', [testLoad]);
h5create('test01Load.h5','/Names',2, 'Datatype','string');
h5write('test01Load.h5', '/Names', {'test100', 'test50'});
```

## __WELLS__
A file that lists the files (one in each row) that contain the wells for each flow scenario.</br>
Each well file has the following format:
```
Nwells ScenarioName CalcSourceArea recharge
Eid X Y D S Q R A name1 name2 ...nameNbmaps 
```
where `Nwells` is the number of the wells in this set `ScenarioName` is the well scenario name. This name has the format `flowScen_wellType` and `CalcSourceArea` is set to 1 if Mantis should calculate the source area for each streamline. In that case the `R` and `A` should be valid entries. `recharge` is the recharge map to use during the source area computation. The `recharge` should be present even if `CalcSourceArea = 0` but it is not used. </br>
`Eid` is the well id, `X,Y,D,S,Q` are the coordinates, depth, screen length and pumping rate of the well. `R` and `A` are the ratio and angle of the source area and names are the background map region names that the well belongs to. 
## __URFS__ 
A file that lists the files (one in each row) that contain the URFS for each flow scenario.</br>
Each urf file has the following format
```
nurfs ScenarioName LGNRM
Eid Sid ROW COL InRiver m s w Npxl
```
where `Eid` and `Sid` are the well and streamline ids, `ROW COL` are the cell indices where this streamline exits the domain, `m s` are the mean and standard deviation parameter and `w` is the weight. `Npxl` is an approximation of the source area in cells for the streamline.

## __UNSAT__ 
A file that contains the values of `Depth/Recharge`. The format is identical to RCH file that follows.

## __RCH__ 
A file the contains the recharge values. The units of recharge have to be `mm/year`</br>
Both `UNSAT` and `RCH` have the same format.
```
N
ScenarioName1
:
ScenarioNameN
Col1 Col2 ... ColN
```
where `N` is the number of scenarios, followed by a list of scenario names and a table of size __Ncells__ x N.

Here is an example how to write the recharge data as HDF5 format. First we read the geotiff with the recharge values.
```
RCH = imread(fullfile('path','to','C2VSimII_Mod_3310.tif'));
RCH(RCH == RCH(1,1)) = nan;
RCH = double(RCH);
RCH_linear = RCH(CVpixels_lin_ind);
RCH_linear(isnan(RCH_linear)) = 0;
RCH_linear = RCH_linear*365000;

h5create(fullfile('MantisData', 'RCH_mapsII.h5'),'/Data',[length(RCH_linear) 1], 'Datatype','single');
h5write(fullfile('MantisData', 'RCH_mapsII.h5'), '/Data', [RCH_linear]);
h5create(fullfile('MantisData', 'RCH_mapsII.h5'),'/Names',1, 'Datatype','string');
h5write(fullfile('MantisData', 'RCH_mapsII.h5'), '/Names', {'C2VSIM_II_01'});
```
Note that the recharge has to be multiplied by 365000. This is used to convert the m/day values of the tif file to mm/year.  

## __RFURF__
RFURF stands for Region and Flow specific unit response functions. The URFs of the previous sets can be sliced into different sets at run time. The region/flow specific URFs correspond to a particular region and cannot be grouped in a different way. These are used only for the Virtual monitoring wells and they are grouped into Townships. The format of the files is the following
```
Nameset1 N
file1
:
fileN
Nameset2 N1
file1
:
fileN1
:
```
where `Nameset` is the representative name of the set and `N` is the number of files that contain the data for that set followed by a list of files with the data

The data have to be in HDF5 format and contain 4 datasets 
* **EID** A table with the entity (virtual well) ids.
* **EXY** A table with the x,y coordinates of the virtual wells
* **SEIJR** A table with 4 columns Eid, urfI, urfJ, Riv, where Eid is the entity id with values from the EID dataset, urfI urfJ are the row and column of the starting point of the streamline and Riv is 1 if the starting point is from a stream.
* **SMSWD** A table with 4 columns Mean, Std, Weight, Depth.

## __Path__ 
If the path is not empty then all the input files will be relative to this path. </br> 
**The path should always contain the / or \ character** </br>
- `Path = /my/path`  :x:
- `Path = /my/path/` or `Path = f:\bla\bla\`  :+1: 


# [ServerOptions]
Options specific to server
* __PORT__ is the port number
* __IP__ is the ip address. If it is empty the ip gets the value 127.0.0.1
* __NTHREADS__  is the number of threads.
* __RFmem__ controls for how long the RFURF data will remain into the memory.
* __logFile__ If it is not empty all the console output will be printed in this file. The `Data.Path` does not affect this file. It is better to specify the full path along with the name for better control.
* __logClearFreq__ If `logFile` is present this specify how often the `lofFile` will be cleared.
* __Prefix__ 
This is used as a prefix if ```DebugID``` is provided in the input scenario. It will use this prefix for the various files that are printed.


 