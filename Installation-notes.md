## Geo-enabling the items database table

With Postgis installed, configured and loaded, create a Geometry column:

    SELECT AddGeometryColumn ('item','geo_latlng',4326,'POINT',2);

Copy the lat/lng data to the new column:

    UPDATE item SET geo_latlng = GeometryFromText( 'POINT(' || media_geo_longitude || ' ' || media_geo_latitude || ')', 4269);

Create an index on the Geometry column:

    CREATE INDEX geo_latlngidx ON item USING GIST (geo_latlng);

## Installing Solr on Tomcat

1. Download Solr (currently using the nightly build XX-XXX)
2. Create a configuration file for SOLR

`<?xml version="1.0" encoding="utf-8"?>
   <Context docBase="/usr/local/solr/jda/solr/solr.war" debug="0" crossContext="true">
        <Environment name="solr/home" type="java.lang.String" value="/usr/local/solr/jda/solr" override="true"/>
    </Context>`