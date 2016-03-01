# The IOOS Model Data Framework

## Background

The IOOS model data framework provides standardized search, access and use of model data.  The framework consists of standardized metadata and data services, which could be delivered with a number of different software components, but here we describe one collection of components that work: THREDDS Data Server, pycsw, sci-wms and Anaconda Python Distribution. 

## Model Data Providers

Data providers should install this collection of free software packages that will provide standardized data, image and catalog services used by the tools described in the section below.

* Docker: https://docs.docker.com/engine/installation/ 
* THREDDS Data Server: https://github.com/ioos/model-data-framework/wiki/THREDDS-Data-Server
* pycsw: https://github.com/ioos/model-data-framework/wiki/pycsw
* sci-wms: https://github.com/ioos/model-data-framework/wiki/pycsw
* Anaconda Python Distribution: https://github.com/ioos/model-data-framework/wiki/anaconda

## Model Data Users

* Matlab users: Install the stable version of NCTOOLBOX from https://nctoolbox.github.io/nctoolbox/ and explore the "geodemo*.m" demos in the `./demos` directory to understand how NCTOOLBOX takes advantage of the Common Data Model delivered via OPeNDAP.   Also check out the `test_csw_search.m` script in the `./demos/contrib` directory, that shows how to do a simple catalog search to locate data. 

* Python users: Install the Anaconda Python Distribution following the instructions at https://github.com/ioos/model-data-framework/wiki/anaconda, then explore the IPython/Jupyter notebooks at http://ioos.github.io/system-test/

* R users: Although we don't know of any tools yet that take advantage of the Common Data Model, we suggest that R users access OPeNDAP using the "r-ncdf4" package.  For an example of how to access OPeNDAP data, see https://github.com/jsignell/intro-to-netcdf/blob/master/Intro%20to%20R.ipynb
