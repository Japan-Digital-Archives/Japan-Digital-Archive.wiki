
Creating a new development environment on the dev server is documented [here](Development-Setup).  Each developer has a working directory under /var/www.

Solr runs on the dev server at port 8080 under tomcat.  The tomcat config file/var/lib/tomcat7/conf/Cataline/locahost/solr.xml says Solr can be found at /opt/solr/.  The [Java plugin](Solr-Plugin-For-Data-Import) used for data import is at /opt/solr/lib/zeega-solr.jar.  The schema is defined in /opt/solr/config/solr/conf/schema.xml.  The dev server was running Solr version 4.0 before it was upgraded to support heatmaps.  

