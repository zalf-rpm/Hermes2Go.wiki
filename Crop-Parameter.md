## General and Crop Parameter

Parameters are stored in a separate parameter folder “./parameter/” by default.
 
In the data structure it lies next to the project folder. (see [Hermes2Go/examples/parameter](https://github.com/zalf-rpm/Hermes2Go/tree/main/examples/parameter)

It contains:
* crop parameter files (PARAM.<cropId>, e.g. PARAM.WW(WinterWeat), PARAM.SM(SilageMaize)),
* crop parameter files for variaties (<PARAM_<variaty>.<cropid>, e.g. PARAM_ecudor.SOY(Soybean, variaty ecduor)),
* crop parameter files in YML format (PARAM.<cropId>.yml, e.g. PARAM.WW.yml)
* crop parameter files in YML format for variaties  (PARAM_<variaty>.<cropId>.yml, e.g. PARAM_iii.SOY.yml)
* default parameters for soil texture class related hydrologic capacity parameters (<HYPAR.TRU>),
* capillary rise flux (<PARCAP.TRU>),
* fertilizer parameter definitions (<FERTILIZ.TXT>), 
* crop residue parameters (<crop_N.TXT>) and general crop 
* evaporation parameter file EVAPO.HAU 

Crop parameter in YML are relative new, and will not work with older versions of Hermes.



