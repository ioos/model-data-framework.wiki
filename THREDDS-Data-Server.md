# Install the TDS using easy way, using Docker (Recommended)
* Follow instructions at: https://hub.docker.com/r/axiom/docker-thredds/
* Create a Tomcat admin password: http://www.sha1-online.com/
* Edit this `tomcat-users.xml` file and change the `admin` password: https://github.com/axiom-data-science/docker-thredds/blob/master/files/tomcat-users.xml
* Mount your customized `tomcat-users.xml` file: on docker run `-v /path/to/your/tomcat-users.xml:/opt/tomcat/conf/tomcat-users.xml`

# Install the TDS the hard way, using Unidata Admin Tutorial
* Follow instructions at: http://www.unidata.ucar.edu/software/thredds/current/tds/tutorial/
* Enable ncSOS and ncISO in the `threddsConfig.xml`

# Upgrade your existing TDS to enable latest ncISO and ncSOS
* Check to make sure ncSOS and ncISO are enabled in `threddsConfig.xml`
* If your TDS is older than 4.6.1, you should upgrade your ncISO to version 2.8+.  You can do this by following the instructions here: https://github.com/Unidata/threddsIso/wiki/Upgrading-ncISO-on-an-existing-older-version-TDS

# Set up TDS catalogs
* Some tips for setting up catalogs for ocean model data are here: http://gis.stackexchange.com/questions/70919/setting-up-thredds-catalogs-for-ocean-model-data
