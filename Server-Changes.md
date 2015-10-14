This page tracking changes to the production server.

**2015-09-15**

SpacemanSteve delete log files, ran apt-get update, installed monit and emacs.

**2015-09-18**

SpacemsnSteve and Alex modified /etc/default/tomcat7 to increase Java memory from 128m to 256m.

**2015-09-19**

SpacemanSteve restarted tomcat once at about 9am.

**2015-09-20**

SpacemanSteve updated monit based on https://rtcamp.com/tutorials/monitoring/monit/ because apt-get installs an old version.  Added monit script to /etc/monit/conf.d/jda that is all commented out until how to send email from monit is decided.  

**2015-10-05**

Rebecca pulled and released new code from GitHub for [Pop-ups::YouTube Videos submitted through bookmarklet are not playing on the pop-ups. #998](https://github.com/Japan-Digital-Archives/Japan-Digital-Archive/issues/998)