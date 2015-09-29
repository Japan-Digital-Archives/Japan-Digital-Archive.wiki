
Creating a new development environment on the dev server is documented [here](Development-Setup).  Each developer has a working directory under /var/www.

Solr version 5.x is needed for heatmaps.  Solr releases [no longer include](https://cwiki.apache.org/confluence/display/solr/Major+Changes+from+Solr+4+to+Solr+5) war files.  So, running it under Tomcat makes less sense.  Instead, Solr is provided as a standalone server with a script to start and stop it.  As part of the Solr upgrade, SpacemanSteve had to upgrade Java from version 6 to version 7 (sudo add-apt-repository ppa:webupd8team/java ; sudo apt-get update ; sudo apt-get install oracle-java7-installer).  To support running both the old and new versions of Solr port 8983 was opened via the AWS console.

Solr 4.x runs on the dev server at port 8080 under tomcat.  The tomcat config file/var/lib/tomcat7/conf/Cataline/locahost/solr.xml says Solr can be found at /opt/solr/.  The [Java plugin](Solr-Plugin-For-Data-Import) used for data import is at /opt/solr/lib/zeega-solr.jar.  The schema is defined in /opt/solr/config/solr/conf/schema.xml.  The dev server was running Solr version 4.0 before it was upgraded to support heatmaps.  

