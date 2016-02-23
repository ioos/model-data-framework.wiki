We recommend using Docker to run your THREDDS Data Server (TDS).   It will not only make installation easier, but will make updates easier in the future, and will help ensure consistency with other TDS installations. 

* Install Docker: https://docs.docker.com/engine/installation/ 
* Install the TDS using Docker: https://hub.docker.com/r/axiom/docker-thredds/
* Create a Tomcat admin password: http://www.sha1-online.com/
* Edit this `tomcat-users.xml` file and change the `admin` password: https://github.com/axiom-data-science/docker-thredds/blob/master/files/tomcat-users.xml
* Mount your customized `tomcat-users.xml` file: on docker run `-v /path/to/your/tomcat-users.xml:/opt/tomcat/conf/tomcat-users.xml`
* Set up TDS catalogs:  http://gis.stackexchange.com/questions/70919/setting-up-thredds-catalogs-for-ocean-model-data