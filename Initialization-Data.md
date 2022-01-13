Mantis reads the initialization data from a configuration file as follows:
```
MantisServer.exe -c config.ini
```


While the file can have any extension we use the *.ini extension because the format of the file is similar to *.ini files and most editor know how to color the data.

The configuration options are divided into sections:</br>
The section names are enclosed in square brackets

# CV_Raster
The simulated domain is discretized into a raster where all the information is aggregated to. The following is a list of options to describe the rasterization of the domain:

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
Here is an example code how to prepare the raster for Central Valley. Since we are using the same raster as in other application first we are going to load a few data from the [GNLM repository]()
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
Write the active raster indices to HDF5 format. Here we print the entire 2D raster maps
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


# Data
The Data section provides the input files of the main data
### __MAPS__
This is a file which contains all the background maps.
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

### __NO3__ 
This is a filename that contains a list of loading scenarios.

Each line in the file describes an N loading scenario as follows
```
TYPE NAME UNIT filename
```
where 

* TYPE:  is one of the `GNLM`, `SWAT` or `RASTER` flags.
* NAME: is a descriptive name of the loading scenario that should not have any spaces or symbols. This name it is used in the incoming message in the `loadScen` variable.
* UNIT: is either `CONC` or `MASS`, depending the type of loading. If the Type is `MASS` then it is converted to concentration during the simulation.
* filename: is the name along with the path

For example
```
GNLM GNLM MASS MantisData/GNLM_LU_NGW.dat
SWAT SWAT1 CONC MantisData/SWAT_LOADING_SCEN_1.dat
SWAT SWAT2 CONC MantisData/SWAT_LOADING_SCEN_2.dat
RASTER TESTLOAD CONC ../../path/to/test01Load.h5
```

The following snippet shows how to prepare a `RASTER` N loading type.
```
testLoad = [100*rand(length(CVpixels_JJ),1) 50*rand(length(CVpixels_JJ),1)];
h5create('test01Load.h5','/Data',[size(testLoad,1) size(testLoad,2)], 'Datatype','single');
h5write('test01Load.h5', '/Data', [testLoad]);
h5create('test01Load.h5','/Names',2, 'Datatype','string');
h5write('test01Load.h5', '/Names', {'test100', 'test50'});
```

If the line starts with ```#``` then it is ignored. This is a way to comment lines.

### __WELLS__
A file that lists the files (one in each row) that contain the wells for each flow scenario.</br>
Each well file has the following format:
```
Nwells ScenarioName CalcSourceArea
Eid X Y D S Q R A name1 name2 ...nameNbmaps 
```
where `Nwells` is the number of the wells in this set `ScenarioName` is the well scenario name. This name has the format `flowScen_wellType` and `CalcSourceArea` is set to 1 if Mantis should calculate the source area for each streamline. In that case the `R` and `A` should be valid entries.</br>
`Eid` is the well id, `X,Y,D,S,Q` are the coordinates, depth, screen length and pumping rate of the well. `R` and `A` are the ratio and angle of the source area and names are the background map region names that the well belongs to. 
### __URFS__ 
A file that lists the files (one in each row) that contain the URFS for each flow scenario.</br>
Each urf file has the following format
```
nurfs ScenarioName LGNRM
Eid Sid ROW COL InRiver m s w Npxl
```
where `Eid` and `Sid` are the well and streamline ids, `ROW COL` are the cell indices where this streamline exits the domain, `m s` are the mean and standard deviation parameter and `w` is the weight. `Npxl` is an approximation of the source area in cells for the streamline.

### __UNSAT__ 
A file that contains the values of `Depth/Recharge`. 

### __RCH__ 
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
Note that the recharge has to be multiplied by 365000. This is used to improve the printed accuracy. Mantis always divide the recharge by this number.  


### __Path__ 
(Experimental! It's better not to use this) If the path is not empty then all the input files will be relative to this path

# ServerOptions
Options specific to server
### __PORT__ 
The port number

### __NTHREADS__ 
The number of threads.

### __Prefix__ 
This is used as a prefix if ```DebugID``` is provided in the input scenario. It will use this prefix for the various files that are printed.


 