# The IOOS Model Data Framework

## Background

The IOOS model data framework provides standardized search, access and use of model data.  The framework consists of standardized metadata and data services, which could be delivered with a number of different software components, but here we describe one collection of components that work: THREDDS Data Server, pycsw, sci-wms and Anaconda Python Distribution. 

## Modeling Group System Adminstrators

System administrators should install this collection of free software packages that will provide standardized data, image and catalog services used by the tools described in the section below.

* Docker: https://docs.docker.com/engine/installation/ 
* THREDDS Data Server: https://github.com/ioos/model-data-framework/wiki/THREDDS-Data-Server
* pycsw: https://github.com/ioos/model-data-framework/wiki/pycsw
* sci-wms: https://github.com/ioos/model-data-framework/wiki/pycsw
* Anaconda Python Distribution: https://github.com/ioos/model-data-framework/wiki/Anaconda-Python-Distribution-with-IOOS-environment

THREDDS Data Server (TDS) catalog configuration:

* Make sure the `ncISO` service is enabled in the `threddsConfig.xml` file. 
* Create a `datasetScan` catalog that will serve files located below a specified directory (e.g. `/data`) following the instructions here: http://gis.stackexchange.com/questions/70919/setting-up-thredds-catalogs-for-ocean-model-data

Pycsw catalog configuration:

Run a script at specified intervals (e.g. hourly) using cron to
* flush the pycsw database of records
* harvest ISO metadata from specified THREDDS catalogs and save records in a metadata folder
* populate the pycsw database with the harvested ISO records 

The crontab entry specifies to run the script every day at 05:20:
```
20 5 * * * /opt/pycsw/do_update
```
and the `do_update` script is:
```
#!/bin/bash

WAF_TOPDIR='/usgs/data0/iso/iso_records'
PYCSW_CONFIG='/opt/pycsw/default.cfg'

# delete all records from DB
sqlite3 /opt/pycsw/records.db 'delete from records'

# thredds crawler scripts use the 'ioos' Anaconda environment
source deactivate
source activate ioos
python /opt/pycsw/usgs-cmg-portal/catalog_harvest/get_daily_iso.py
python /opt/pycsw/usgs-cmg-portal/catalog_harvest/get_ncml_daily_iso.py

# pycsw uses the 'pycsw' Anaconda environment
source deactivate
source activate pycsw
# load all records into DB
python /opt/pycsw/bin/pycsw-admin.py -c load_records -f $PYCSW_CONFIG -p $WAF_TOPDIR -r
```
The ISO metadata is harvested using two scripts in our case.  One script `get_daily_iso.py` harvests from forecast model catalogs, and the other script `get_ncml_daily_iso.py` harvests only NcML files that start with `00_dir*`.   These scripts may be found here: https://github.com/USGS-CMG/usgs-cmg-portal/tree/master/catalog_harvest

## Modelers

Modelers who want to contribute to the portal follow the procedure here: https://github.com/USGS-CMG/usgs-cmg-portal/wiki/Procedure-to-contribute-model-output-to-the-portal



## Model Data Users

* Matlab users: Install the stable version of NCTOOLBOX from https://nctoolbox.github.io/nctoolbox/ and explore the "geodemo*.m" demos in the `./demos` directory to understand how NCTOOLBOX takes advantage of the Common Data Model delivered via OPeNDAP.   Also check out the `test_csw_search.m` script in the `./demos/contrib` directory, that shows how to do a simple catalog search to locate data. 

* Python users: Install the Anaconda Python Distribution following the instructions at https://github.com/ioos/model-data-framework/wiki/Anaconda-Python-Distribution-with-IOOS-environment, then explore the IPython/Jupyter notebooks at https://github.com/ioos/notebooks_demos and https://ocefpaf.github.io/python4oceanographers/

* R users: Although we don't know of any tools yet that take advantage of the Common Data Model, we suggest that R users access OPeNDAP using the "ncdf4" package.  For an example of how to access OPeNDAP data, see https://github.com/jsignell/intro-to-netcdf/blob/master/Intro%20to%20R.ipynb