## Overview 
The production server runs [Monit](https://mmonit.com/monit/).  It is a open source tool for monitoring Linux and Unix systems.  According to "monit -V", version 5.14 is installed.

Monit config files are in /etc/monit, mostly /etc/monit/conf.d/jda.  

## Gmail Account
To allow monit to send email alerts, I created a gmail account named jdarchiveMonit@gmail.com.  Monit can send email alerts to any email account, it uses the jdarchiveMonit account to connect to gmail's smtp mail server.  Sending mail is configured in [/etc/monit/conf.d/jda](https://mmonit.com/wiki/Monit/Gmail).  

## Receiving Email Alerts
There are two ways you can receive email alerts from Monit about errors.  One option is to add your email address in the monit config file "jda".  Currently, the email recipients are configured as:
>set alert spacemansteve@gmail.com with reminder on 2 cycle
>
>set alert jdarchiveMonit@gmail.com with reminder on 2 cycle

The other option is to log into the jdarchiveMonit@gmail.com email account and [forward emails to your email address](https://support.google.com/mail/answer/10957?hl=en). 

Note that monit sends an alert when an error condition is detected and when its config files are reloaded/changed.  When someone reloads a modified monit config file, monit will send an email for
>Monit instance changed Service ip-10-73-128-167.ec2.internal, Monit reloaded


## Disk Nearly Full Monitoring
An error state can occur when old log files fill completely fill up the disk.  When that happens, Solr stops working.  To prevent this from happening, monit will send an email alert when the disk reaches 93% full.  When the disk reaches 98% full monit will send an alert and automatically run a shell script that deletes many old log files.

## Server Status Monitoring
Monit sends http requests to jdarchive.org and sends alerts when the http server is down or Solr is not working properly.  

## Changing Monit Config Files
After editing a config file, you should check it for syntax errors using "sudo monit -t".  To have Monit process the new config files, run "sudo monit reload".

## Trivia
Since the outgoing mail port (587) was already open, I did not have to change the server's firewall settings.

Monit logs to /var/log/monit.log.