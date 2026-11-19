# Input message options:

The keywords have to use the exact lower Capital case as it appears on the list but they can be listed in any order

> [!NOTE]  
> The default values in the description column and in the tables below correspond to our Central Valley simulation which are available upon request. Alternatively one can use our web interface at [https://npsat.ucdavis.edu](https://npsat.ucdavis.edu) to run Mantis. 

## Scenario Options
|Keyword | Type |Description|
|--|--|--|
|modelArea|String| Currently the only valid entry is `CentralValley`|
|bMap|String| The background map. This is one of the entries of the [Background Map table](#background-maps)|
|Nregions| [integer string1 string2 </br>: </br>stringN]| This is the number of subregions to consider during the simulation. This number is followed by `Nregions` names of the regions. Therefore, the format should look like the following: <ul><li> 1 CentralValley (If the user has selected _CentralValley_ as background map) </li><li>2 SanJoaquinValley TulareLakeBasin (if the user has selected _Basins_ as background map)</li><li>4 Subregion2 Subregion17 Subregion12 Subregion8 (if the user has selected _Subregions_ as background map)</li></ul> See also the [Regions table](#regions)|
|flowScen| String | The name of the flow scenario to use in the simulation. The list of the [flow scenario table](#flow-scenarios) shows the current valid entries.|
|wellType|String| The types of wells to simulate. Valid options are: <ul><li> `VI` Virtual Irrigation and Public supply wells </li><li>`VD` Virtual Domestic wells </li><li>`VM` Virtual Monitoring wells (**Currently unavailable**)</li></ul>|
|unsatScen| String | The unsaturated scenario name. Valid options are given in the [unsaturated scenarios table](#unsaturated-scenarios).|
|unsatWC| Float | This is the unsaturated mobile water content coefficient. This is a multiplier coefficient to the Depth/Recharge value. A reasonable range is 0 - 0.5. |
|endSimYear| Integer | The simulation always starts at 1945 and continues up to this year. The value has to be greater than 1945. At the moment, there is an upper hardcoded limit of 2500. Yet if the end year is less than 2020 or greater than 2500 it gets reset to 2100.|    



## Modify Selection options
The following four options can be used to modify further the spatial selection of the simulated wells
|Keyword | Type |Description|
|--|--|--|
|RadSelect|Float| After the keyword 3 floating numbers are expected `cx`, `cy`, `radius`. The coordinates must be given in the 3310 coordinate system and the radius in m. The simulation will use only wells that are closer than `radius` from the center (`cx`, `cy`).|
|RectSelect| Float|After the keyword 4 floating numbers are expected. `xmin`, `ymin`, `xmax`, `ymax`. The simulation will include the wells inside the rectangle defined by the two points (`xmin`,`ymin`) and (`xmax`, `ymax`). The coordinates must be defined in 3310 coordinate system|
|DepthRange|Float|After the keyword 2 floats are expected. `Dmin`, `Dmax`. The simulation will include the wells that the depth is greater than `Dmin` and less than `Dmax`.|
|ScreenLenRange|Float| After the keyword 2 floats are expected. `SLmin`, `SLmax`. The simulation will include the wells that their screen length is greater than `SLmin` and less than `SLmax`.|
|UnsatRange|Float|After the keyword 2 floats are expected. `Umin`, `Umax`. The simulation will include the wells that the unsaturated zone depth is greater than `Umin` and less than `Umax`.|
|Wt2tRange|Float| After the keyword 2 floats are expected. `WTmin`, `WTmax`. The simulation will include the wells that the distance between water table and the top of the screen is greater than `WTmin` and less than `WTmax`.|



## Loading Scenario Options
|Keyword | Type |Description|
|--|--|--|
|loadScen| String | The name of the Loading scenario. The list of loading scenarios is given at the [Loading scenario table](#nitrate-loading-scenarios). | 
|loadSubScen|String| If the loading scenario `loadScen` is of type `RASTER` and it is loaded during initialization then this is the sub Scenario name. For the [RASTER example of NO3 data](https://github.com/giorgk/Mantis/wiki/Initialization-Data#data) valid loadSubScen names would be `test100`, `test50`.|
|modifierName| String| If the `loadScen` is of type raster then it is possible to use another raster to modify the original raster. This is the name of the file with the new raster. It has to be in hdf5 format. If the `loadScen` is not of type `RASTER` any modifier option will be ignored.
|modifierType| String| This is used only when a modifier is supplied. There are two available modifiers the `Replace` and `Multiply`.|
|modifierUnit| Integer| <ul><li> `CONC` if the loading is in `mg/l` </li><li> `MASS` if the loading is in `kg/ha/year`</li></ul> If the modifierType is set to Multiply then the units are disregarded.|
|Ncrops|Mixed|[integer, integer1 float1, integer2 float2,...,integerN floatN] The first integer is the number of crops to select for loading reduction. Then `Ncrops` pair of [int float] values which correspond to crop ids reduction percent.|
|startRed| Integer YYYY| The year to start the reduction applications. This should be always between 1945 and `endSimYear`. If not it gets reset to 2020.|
|endRed| Integer YYYY|The year to fully implement the reduction application rates. This should always be between `startRed+1` and `endSimYear`. If not it gets reset to `startRed` + 1.
|constRed|float|This is a scalar parameter that allows to set a uniform modification of the loading across the simulated area. For GNLM and SWAT this is equivalent to setting reduction to all crops using the -9 flag. However, crop loading modifications cannot affect RASTER loading. This parameter affects all types of loading. This parameter is also influenced by the `startRed` and `endRed` values. </br> **This parameter cancels out any crop specific modification**| 
|minRch|Float| This parameter is used when the unit of the selected loading is `MASS`. The Mass loading is converted to concentration after the loading value is divided by the respective recharge. However, in some cases the recharge maybe very small which would result unrealistically large concentrations. To avoid this situation if the recharge of the flow simulation is less that `minRecharge` then the `minRecharge` value is used. The `minRecharge` value should be set in **`mm/year`**. The default value is 10 mm/year. This is a required parameter and cannot be negative or zero.|
|rchMap | String | For every flow scenario there is a default recharge map specified in the well files. If the `rchMap` is empty Mantis will use the default.  It is possible to use a different one by specifying a recharge map. The available maps are listed in the [recharge table](#recharge-maps)|
|maxConc| Float | In some cases it is difficult to estimate a good value for `minRecharge`. `maxConc` it is used as an additional upper limit for the concentration loading. The units for this parameter is **`mg/l`**. By default a value of 250 `mg/l` is used. The use of negative or zero value disables this limit |
|loadTrans|Mixed| This option allows to mix the loading between different scenarios at different times. After the keyword 3 parameters are expected <ul><li> Loading scenario Name: (_string_) This is the starting loading scenario</li><li>startMixYear: (_integer_) This is the year to start the blending of the two loading scenarios</li><li>endMixYear: (_integer_) This is the year to end the blending of the two loading scenarios</li></ul> Lets suppose that `loadScen = SWAT1` and `LoadTrans = GNLM 2005 2020`. The final loading will be `GNLM` from 1945-2005, `SWAT1` from 2020 -end of simulation and from 2006 - 2019 `GNLM*(t-1) + SWAT1*t` where `t = (year-startMixYear)/(endMixYear - startMixYear)` </br> By default the server sets this parameter to `NONE 0 0`. |

# Miscellaneous options
|Keyword | Type |Description|
|--|--|--|
|por|integer|This is the porosity for the transport simulation. The default value is 10%. Other available values are {10,20,30,40,50,60,70,80}. Note that you **can't** select intermediate values eg. 35|
| surfConc | float | This is the concentration of the surface water. The default value is 0. |
| surfRivDist| float | This is the distance from the river. If any streamline originates at a distance closer that `surfRivDist` the concentration will be set to `surfConc`. The default value is 50 |
| surfRivInfl| float | This is the distance that controls the zone of inlfuence of the river. If any streamline originates at a distance closer that `surfRivInfl` but greater that `surfRivDist` the concentration will be set to `surfConc` multiplied by a factor that is inversely proportional to the distance from the river. The factor is calculated as `(surfRivDist - distance)/(surfRivInfl - surfRivDist)` |
|initConcParam|[float float float float]| This is used to assign an initial concentration to wells. The first two numbers coorespond to the mean and standard deviation of the lognormal distribution. The third and fourth numbers are the minimum and maximum initial concentration. The format of the option is `initConcParam mean std min max`. If this option is missing then a zero initial concentration is assigned. If any of the `std min max` is negative the option is disabled and the concentration is set to zero.|
|urfType| `LGNRM` or `ADE` | This specifies the type of URF. By default the `LGNRM` is used|
|ADELR| [float float]| If the `urfType` is `ADE` we can further define decay $\lambda$ and retadration $R$. The first float correspond to decay and the second to retardation|
|SourceArea|Mixed| This is used to modify the source area of the Irrigation wells. This is only for experimental purposes. After the keyword 4 numbers are expected <ul><li> Npixels: (_integer_) The number of cells to consider as the source area </li><li>minPixels: (_integer_) The minimum number of cells to consider as the source area</li><li>maxPixels: (_integer_) The maximum number of cells to consider as the source area</li><li>percPixels: (_float_) The number of cells to consider as the source area is calculated as percentage of the total source area for each streamline</li></ul>| 
|PixelRadius|integer| The default value is 0 which means that the loading function is taken directly from the pixel that intersects with the exit point of the streamline. Setting that to 1, the simulation will also use the average loading including the 8 surrounding pixels. Every increment of this value adds a layer of pixels. The simulation runtime increases exponentially with this number. Each pixel is 0.25 ha. Setting this to 1 will use the loading from an area of 2.25 ha, while for 2 the contributing area becomes 6.25 ha|
|getids| 0 or 1|When this is 1 the first column of the output breakthrough curves hold the id of the well| 
|DebugID| String| If this is present in the input message then printing is enabled for the following 4 files:<ul><li> DebugID_urf.dat with the all the urfs expanded </li><li>DebugID_lf.dat with all the loading functions</li><li>DebugID_btc.dat with the streamline breakthrough curves</li><li>DebugID_well_btc.dat with the averaged well btcs.</li></ul>Which files are printed is determined by the flags below.</br> Printing all the files is time consuming and the urf, lf and btc files tend to be very large for areas with many wells. __This should be used for debug purposes only, and for small regions__</br> If the [Prefix](https://github.com/giorgk/Mantis/wiki/Initialization-Data#serveroptions) is empty the files will be printed in the directory that was used to start the MantisServer. If the prefix is empty one can supply a full path as DebugID. However, if the Prefix is not empty DebugID should a path relative to Prefix. **If the file cannot be created the Server will crash!!!**
|printLF| 0 or 1 | Prints the file DebugID_urf.dat where the first two columns are the well and streamline id and the remaining columns are the loading time series |
|printURF| 0 or 1 | Prints the file DebugID_urf.dat where the first two columns are the well and streamline id, the 3rd and 4th are the parameters of the streamlines e.g mean abd starnadr deviation or length and age and the remaining columns are the URF series |
|printBTC| 0 or 1| Prints the file DebugID_btc.dat where the first two columns are the well and streamline id and the remaining columns are the btcs for the streamlines|
|printWellBTC| 0 or 1| Prints the file DebugID_well_btc.dat where the first columns is the well id and the remaining columns are the averaged well btcs. This should be identical to the output of mantis but it is written before the data are sent to client |
|ENDofMSG|String| This is a keyword that when found indicates that the message has been read in a correct way|. 


# Tables
## Flow Scenarios
|Flow scenario| Description |
|--|---|
|C2VSIM_MAR24_Padj | Steady state simulation that reflects the period 2000 - 2015 based on C2VsimFG with pumping adjusted to match groundwater recharge|
|C2VSIM_MAR24_Radj | Steady state simulation that reflects the period 2000 - 2015 based on C2VsimFG with groundwater recharge adjusted to match pumping|
|CVHM2_MAR24_Padj | Steady state simulation that reflects the period 2009 - 2019 based on C2VsimFG with pumping adjusted to match groundwater recharge|
|CVHM2_MAR24_Radj | Steady state simulation that reflects the period 2009 - 2019 based on C2VsimFG with groundwater recharge adjusted to match pumping|



## Nitrate Loading Scenarios 
|N Loading scenario | Unit | Description |
|--|--|--|
|GNLM_Full |MASS | The N loading is based on [GNLM](https://ucd-cws.github.io/nitrates/maps/) historic and future predictions. It covers a period between 1945 - 2050 with 15 years increments |
|GNLM_Half |MASS | The N loading is based on [GNLM](https://ucd-cws.github.io/nitrates/maps/) historic and future predictions. It covers a period between 1945 - 2050 with 15 years increments |
|GNLM_No |MASS | The N loading is based on [GNLM](https://ucd-cws.github.io/nitrates/maps/) historic and future predictions. It covers a period between 1945 - 2050 with 15 years increments |
|SWAT1 (obsolete) | CONC | Concentrations history (1990 - 2015) based on _Baseline_|
|SWAT2 (obsolete) | CONC | Concentrations history (1990 - 2015) based on _High Fertilization_|
|SWAT3 (obsolete) | CONC | Concentrations history (1990 - 2015) based on _High Irrigation_|
|SWAT4 (obsolete) | CONC | Concentrations history (1990 - 2015) based on _High Irrigation and High Fertilization_|


## Unsaturated Scenarios
| Unsaturated scenario | Description |
|--|--|
|none|Assumes instantaneous transport through the zone|
|CVHM2_MAR24 | Unsaturated depth based on CVHM2 water level simulation conditioned on DWR water level data [see more](https://github.com/UCD-GW-Nitrate/cv-unsat/blob/main/ConditionCVHM_WaterLevel.ipynb)|
|C2VSIM_MAR24 |  Unsaturated depth based on C2VSimFG water level simulation conditioned on DWR water level data [see more](https://github.com/UCD-GW-Nitrate/cv-unsat/blob/main/ConditionC2VSim_WaterLevel.ipynb) |

## Recharge Maps
[link to recharge maps](https://giorgk.users.earthengine.app/view/cvhm-recharge-redistribution)
| Recharge maps | Description |
|--|--|
|C2VSIM_MAR24_Padj | This correspond to the C2VSIM_MAR24_Padj flow scenario |
|C2VSIM_MAR24_Radj | This correspond to the C2VSIM_MAR24_Radj flow scenario |
|CVHM2_MAR24_Padj | This correspond to the CVHM2_MAR24_Padj flow scenario |
|CVHM2_MAR24_Radj | This correspond to the CVHM2_MAR24_Radj flow scenario |
|SWAT_II | This is the original unmodified swat recharge map |


## Background Maps 
|Background map keys | Description |
|--|---|
|CentralValley | This is the entire Central Valley |
|Basins | The CV is divided into 3 Subbasins|
|Counties | The CV is divided into 58 counties|
|B118 | The CV is divided into 45 groundwater basins|
|Townships | The CV is divided into 703 townships|
|Subregions | The CV is divided into 21 subregions named as _Subregions_|


## Regions
|Keyword| Description|
|--|---|
|CentralValley| has only one option which is  `CentralValley`|
|Basins| is divided into `SacramentoValley`, `SanJoaquinValley` and `TulareLakeBasin`.|
|Counties| The list of counties can be found in the shapefile _counties_simple_ under the field _name_. The names in the field name contain spaces, which have to be stripped.|
|B118| The list of B118 can be found in the shapefile _B118_simple_ under the field _Basin_Subb_. The names have a format similar to 5-22.13, 2-31 etc. The dashes and dots have to be replaced by `_` For example the above codes will be converted to 5_22_13, 2_31 etc.|
Townships| The list of Townships can be found in the shapefile _CVHM_Townships_3310_simplified_ under the field _CO_MTR_.|
|Subregions| The C2Vsim subregions take their names by appending to the word `Subregion` the _IRGE_ field of the shapefile _C2Vsim_Subregions_3310_.|

## Crop Options 

`-9` is a special crop id, which means global crop reduction. For example, if the input line is

```
2 -9 0.5 303 0.8
```
then the loading for all crops, except the crop with id 303, will be multiplied by 0.5. The crop 303 will be multiplied by 0.8. 

The -9 crop id does not override the crop reduction of the crop ids specified in the incoming message even if this is set at the end of the crop list. However if the same crop id is found twice then only the first occurrence is considered.

## Codes for crops
For the GNLM the list of crops is identical to the one used in the LanduseTable_2017_0515 file which can be found [here](https://github.com/thharter/GNLM/tree/master/Input_Data). The column DWR/CAMLCode is what the server expects to find.

For the SWAT the codes the crop IDs are in the SWAT_LULC.csv under the Local folder of the repository. Valid ID codes are 1-57




