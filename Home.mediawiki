=Welcome to the LEAF-Toolbox wiki!=
Richard Fernandes,
Canada Centre for Remote Sensing,
Government of Canada 

==Select One Method To Run LEAF==
#[[Google Earth Engine Code Editor | https://code.earthengine.google.com/9e332df369a631578694dfbb569db04f]] 
#[[Google Chrome Browser App |  https://ee-modis250.projects.earthengine.app/view/leaf-toolbox-sl2p]]
#[[Python Time Series|  https://github.com/richardfernandes/LEAF-Toolbox/tree/master/Source-Python/production]]
#[[Python Mosaic Products | https://github.com/fqqlsun/LEAF_production]]
==Abstract==

The LEAF-Toolbox is a Google Earth Engine application that produces Level 2 Vegetation Biophysical Products with associated uncertainty estimates from analysis ready medium (20m-30m) resolution satellite imagery. 


The products include: 

#Surface Reflectance
#Black-Sky Shortwave Albedo
#Fraction of Absorbed Photosynthetically Active Radation
#Fraction Canopy Cover
#Leaf Area Index
#Canopy Chlorophyll Content
#Canopy Water Content
#Directional Area Scattering Factor and Land Cover.


The input data currently includes Google Earth Engine (GEE) Collections for Landsat 7 Enhanced Thematic Mapper, Landsat 8 and Landsat 9 Operational Line Imagers, Sentinel 2A and 2B Multispectral Instrument, and NASA Harmonized Landsat surface reflectance.


Regression algorithms are applied to produce estimates of biophysical parameter maps given data from the selected collection together with land cover .  Individual products or composites of either inputs or outputs can be visualized or exported to a Google Drive.  Both the regression algorithms and region of interest can be modified by the user prior to execution of the Toolbox.

Two algorithms are available:

#Simplified Level 2 Prototype Processor Version 0 (SL2PV0) - A land cover independent algorithm defined in [Weiss and Baret, 2020](https://step.esa.int/docs/extra/ATBD_S2ToolBox_V2.0.pdf).
#Simpliifed Level 2 Prototype Processor Version 1 (SL2PV1) - A land cover dependent algorithm defined in [Fernandes et al. (2024)](https://doi.org/10.1016/j.rse.2024.114060).


Both SL2PV0 and SL2PV1 rely on land cover maps to mask water and, for SL2PV1, choose an appropriate regression solution.  Default land cover consists of the North American Land Cover 2015 and 2020 (30m) from the North American Land Cover Monitoring System and the Dynamic Land Cover Map for 2015 (100m) from Copernicus Global Land Service outside North America.


LEAF is open source software originally released under the Government of Canada's [[Open Government License| https://open.canada.ca/en/open-government-licence-canada]]


Fernandes, R. et al., 2021, "LEAF Toolbox", Canada Centre for Remote Sensing, https://github.com/richardfernandes/LEAF-Toolbox, DOI: 10.5281/zenodo.4321298.
 
