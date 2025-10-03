This section describes how you can run LEAF-Toolbox using python to process sampled pixels from a collection of GIS polygons.

1. Create list of feature collections to sample in GEE

Make polygons for sites in a GIS with unique IDs.
Add a 'system:time_start' column with a default date the polygon is valid from (e.g. the first in situ sampling date)
Export as shape file and upload as a GEE feature collection
Make the collection readable and copy the asset ID
Repeat if you have more collections

2. Download and install LEAF-Toolbox

Download LEAF from https://github.com/richardfernandes/LEAF-Toolbox
Unzip 

3. Start Anaconda

Create a new environment if need be with the following packages: earthengine-api,  pandas, jupyter lab

change directory to local directory corresponding to /LEAF-Toolbox/Source-Python/production

start jupyter lab

4. Open the LEAF-Toolbox-Sites.ipynb notebook


5. Configure and run LEAF for each parameter - this will result in either output CSV files or GEOTIFF files in specified goolge drive,. GEE asset, or GCP bucket.
 