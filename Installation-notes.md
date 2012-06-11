**[incomplete]**

## Geo-enabling the items database table

Enable the PL/pgSQL language in your new database:
    
    createlang plpgsql [dbname]

Now load the PostGIS object and function definitions into your database by loading the postgis.sql definitions file (located in [prefix]/share/contrib as specified during the configuration step):

    psql -d [yourdatabase] -f postgis.sql
    psql -d [yourdatabase] -f spatial_ref_sys.sql

With Postgis installed, configured and loaded, create a Geometry column:

    SELECT AddGeometryColumn ('item','geo_latlng',4326,'POINT',2);

Copy the lat/lng data to the new column:

    UPDATE item SET geo_latlng = GeometryFromText( 'POINT(' || media_geo_longitude || ' ' || media_geo_latitude || ')', 4269);

Create an index on the Geometry column:

    CREATE INDEX geo_latlngidx ON item USING GIST (geo_latlng);

## Installing Solr on Tomcat 

We are currently using the nightly build XX-XXX

1. Download and expand SOLR to /usr/local/ 
2. Create a simlink to the SOLR folder

    `ln -s apache-solr-4.0-2012-04-19_08-21-47/ solr/`

3. Duplicate the example project - from the SOLR root directory: 

    `cp -R solr/example/ solr/jda`

4. Create the following configuration file on jda/solr/conf/tomcat-config.xml

    `<?xml version="1.0" encoding="utf-8"?>
     <Context docBase="/usr/local/solr/jda/solr/solr.war" debug="0" crossContext="true">
     <Environment name="solr/home" type="java.lang.String" value="/usr/local/solr/jda/solr" override="true"/>
     </Context>`

5. Get the other configuration files from the Github repository [Zeega-Core / solr ](https://github.com/Zeega/Zeega-Core/tree/master/solr) and deploy them at jda/solr/conf/

6. Duplicate, remove the '.dist' extension and add missing database settings to the files with the extension 'dist'

    `ln -s /usr/local/solr/jda/solr/conf/tomcat-config.xml solr.xml`
cp /usr/local/solr/dist/apache-solr-4.0-2012-04-19_08-21-47.war /usr/local/solr/jda/solr/solr.war