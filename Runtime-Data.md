Input message options:

The keywords have to use the exact lower Capital case as it appears on the list but they can be listed in any order

# __endSimYear__ 
[integer YYYY] The simulation always starts at 1945 and continues up to this year. The value has to be greater than 1945 of course. Currently there is an upper hardcoded limit of 2500. Yet if  the end year is less than 1990 or greater than 2500 it gets reset to 2100.

# __startRed__ 
[integer YYYY] The year to start the reduction applications. This should be always between 1945 and `endSimYear`. If not it gets reset to 2020

# __endRed__ 
[integer ####] The year to fully implement the reduction application rates. This should always be between `startRed+1` and `endSimYear`. If not it gets reset to `startRed` + 1. 

# __flowScen__ 
[string] This is a keyword from the following list: 

|Flow scenarios| Description |
|--|---|
|C2VsimRun01Ref6 | Simulation based on C2Vsim average flow conditions. Each basin has been averaged on a different period |
|CVHMRun01| Simulation based on C2Vsim average flow conditions. Each basin has been averaged on a different period |

# __loadScen__ 
[string] This is a keyword from the following list:

|N Loading scenarios | Description |
|--|---|
|GNLM | The N loading is based on [GNLM](https://ucd-cws.github.io/nitrates/maps/) historic and future predictions. It covers a period between 1945 - 2050 with 15 years increments |
|SWAT1 | Concentrations history (1990 - 2015) based on _Baseline_|
|SWAT2 | Concentrations history (1990 - 2015) based on _High Fertilization_|
|SWAT3 | Concentrations history (1990 - 2015) based on _High Irrigation_|
|SWAT4 | Concentrations history (1990 - 2015) based on _High Irrigation and High Fertilization_|
Eventually the SWAT scenarios will use a mixed of GNLM and SWAT loading. At the moment the SWAT period 1990-2015 is repeated during the simulation.

# __unsatScen__
[string] The unsaturated scenario name. Valid options are

| Unsaturated scenarios | Description |
|--|--|
|C2VSIM_SPRING_2000 | Depth and recharge for spring 2000. This corresponds to slow travel times |
|C2VSIM_SPRING_2015 | Depth and recharge for spring 2015. This corresponds to fast travel times |

For any other non valid option the Unsaturated travel is disabled

# __unsatWC__ 
[float] This is the unsaturated mobile water content coefficient. This is a multiplier coefficient to the Depth/Recharge value. 

# __bMap__ 
[string] The name of the background map. This should be one of the following values:

|Background map keys | Description |
|--|---|
|CentralValley | This is the entire Central Valley |
|Basins | The CV is divided into 3 Subbasins|
|Counties | The CV is divided into 58 counties|
|B118 | The CV is divided into 45 groundwater basins|
|Townships | The CV is divided into 703 townships|
|Subregions | The CV is divided into 21 subregions named as _Subregions_|

# __Nregions__ 
[integer string1 string2,...,stringN] This is the number of subregions to consider during the simulation. This number is followed by `Nregions` names of the regions. Therefore the format should look like the following:

1 CentralValley (If the user has selected _CentralValley_ as background map)

2 SanJoaquinValley TulareLakeBasin (if the user has selected _Basins_ as background map)

4 Subregion2 Subregion17 Subregion12 Subregion8 (if the user has selected _Subregions_ as background map)

## Codes for Regions

1. _CentralValley_: has only one option which is  `CentralValley`

2. _Basins_: is divided into `SacramentoValley`, `SanJoaquinValley` and `TulareLakeBasin`

3. _Counties_: The list of counties can be found in the shapefile _counties_simple_ under the field _name_. The names in the field name containts spaces, which have to be stripped.

4. _B118_: The list of B118 can be found in the shapefile _B118_simple_ under the field _Basin_Subb_. The names have a format similar to 5-22.13, 2-31 etc. The dashes and dots have to be replaced by `_` For example the above codes will be converted to 5_22_13, 2_31 etc

5. _Townships_: The list of Townships can be found in the shapefile _CVHM_Townships_3310_simplified_ under the field _CO_MTR_.

6. _Subregions_: The C2Vsim subregions take their names by appending to the word `Subregion` the _IRGE_ field of the shapefile _C2Vsim_Subregions_3310_.

# __Ncrops__ 
[integer, integer1 float1, integer2 float2,...,integerN floatN] The first integer is the number of crops to select for loading reduction. Then `Ncrops` pair of [int float] values which correspond to crop ids reduction percent. 

`-9` is a special crop id, which means global crop reduction. For example, if the input line is

```
2 -9 0.5 303 0.8
```
then the loading for all crops, except the crop with id 303, will be multiplied by 0.5. The crop 303 will be multiplied by 0.8. 

The -9 crop id does not override the crop reduction of the crop ids specified in the incoming message even if this is set at the end of the crop list. However if the same crop id is found twice then only the first occurrence is considered.

## Codes for crops
For the GNLM the list of crops is identical to the one used in the LanduseTable_2017_0515 file which can be found [here](https://github.com/thharter/GNLM/tree/master/Input_Data). The column DWR/CAMLCode is what the server expects to find.

For the SWAT the codes the crop IDs are in the SWAT_LULC.csv under the Local folder of the repository. Valid ID codes are 1-57

At some point the crops codes will be identical for all loading scenarios.

# SourceArea
[integer, integer, integer, float]. After the keyword 4 numbers are expected
* Npixels: The number of cells to consider as the source area
* minPixels : The minimum number of cells to consider as the source area
* maxPixels : The maximum number of cells to consider as the source area
* percPixels: : The number of cells to consider as the source area is calculated as percentage of the total source area for each streamline

## __PixelRadius__ 
[Disabled] This is an integer with default value equal to 0. Zero means that the loading function is taken directly from the pixel that intesects with the exit point of the streamline. Setting that to 1, the simulation will also use the average loading including the 8 surrounding pixels. Every increment of this value adds a layer of pixels. The simulation runtime increases exponentially with this number. Each pixel is 0.25 ha. Setting this to 1 will use the loading from an area of 2.25 ha, while for 2 the contributing area becomes 6.25 ha 

Set any of the above parameters to -9 to deactivate them.

# Methods to narrow the simulation ranges
The input message allows to narrow the simulation using any combination of the following methods:
## __RadSelect__ 
After the keyword 3 floating numbers are expected </br>
`cx`, `cy`, `radius`. The coordinates must be given in the 3310 coordinate system and the radius in m.
The simulation will use only wells that are closer than `radius` from the center (`cx`, `cy`).

## __RectSelect__ 
After the keyword 4 floating numbers are expected. </br> 
`xmin`, `ymin`, `xmax`, `ymax`. The simulation will include the wells inside the rectangle defined by the two points (`xmin`,`ymin`) and (`xmax`, `ymax`)

## __DepthRange__ 
After the keyword 2 floats are expected.</br>
`Dmin`, `Dmax`. The simulation will include the wells that the depth is greater that `Dmin` and less that `Dmax`.

## __ScreenLenRange__ 
After the keyword 2 floats are expected.</br>
`SLmin`, `SLmax`. The simulation will include the wells that their screen length is greater that `SLmin` and less that `SLmax`.

# __DebugID__ 
[string optional] If this is present in the input message then the simulation prints 4 files with the following names 
- DebugID_urf.dat with the all the urfs expanded
- DebugID_lf_dat with all the loading functions
- DebugID_btc.dat with the streamline breakthrough curves
- DebugID_well_btc with the averaged well btcs.
    
Printing all the files is time consuming while the urf, lf and btc files tend to be very large for areas with many wells. 

__This should be used for debug purposes only__

# __ENDofMSG__ 
This is a keyword that when found indicates that the message has been read in a correct way.