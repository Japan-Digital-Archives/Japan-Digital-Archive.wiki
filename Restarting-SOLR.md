Why
=========

Sometimes the SOLR index gets corrupted or just starts acting weird and not updating. Not really sure why this happens, but it does.

What to do
=========
You need to restart SOLR by SSH'ing into production and then running the following command:
`sudo service tomcat7 restart`

This restarts the tomcat process which is running the server. You can then force SOLR to update yourself by running the python script `python /opt/solr/config/solr/updatesolr.py` or just wait the minute it takes for it to be run by the cron job.