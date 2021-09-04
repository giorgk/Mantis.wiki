* __loadScen__ [string] This is a keyword from the following list:

|N Loading scenarios | Description |
|--|---|
|GNLM | The N loading is based on [GNLM](https://ucd-cws.github.io/nitrates/maps/) historic and future predictions. It covers a period between 1945 - 2050 with 15 years increments |
|SWAT1 | Concentrations history (1990 - 2015) based on _Baseline_|
|SWAT2 | Concentrations history (1990 - 2015) based on _High Fertilization_|
|SWAT3 | Concentrations history (1990 - 2015) based on _High Irrigation_|
|SWAT4 | Concentrations history (1990 - 2015) based on _High Irrigation and High Fertilization_|
Eventually the SWAT scenarios will use a mixed of GNLM and SWAT loading. At the moment the SWAT period 1990-2015 is repeated during the simulation.