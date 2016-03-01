We first installed the THREDDS Data Server, sci-wms, pycsw, and the Anaconda Python Distribution with the IOOS environment, as described [here](https://github.com/ioos/model-data-framework/wiki#model-data-providers)

CMG modelers follow this procedure to get their model datasets into pycsw so it can be searched with CSW: https://github.com/USGS-CMG/usgs-cmg-portal/wiki/Procedure-to-contribute-model-output-to-the-portal.

USGS-CMG folks include a tag `CMG_Portal` to the `Project` attribute, which then gets searched by Axiom Data Science, the folks that run the portal.  A similar approach could be used by other groups to decide which datasets are used in which applications. 