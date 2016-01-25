## Overview 
The production server runs [Monit](https://mmonit.com/monit/).  It is a open source tool for monitoring Linux and Unix systems.  According to "monit -V", version 5.14 is installed.

Monit config files are in /etc/monit, mostly /etc/monit/conf.d/jda.  

## Gmail Account
To allow monit to send email alerts, I created a gmail account named jdarchiveMonit@gmail.com.  Monit can send email alerts to any email account, it uses the jdarchiveMonit account to connect to gmail's smtp mail server.  Sending mail is configured in [/etc/monit/conf.d/jda](https://mmonit.com/wiki/Monit/Gmail).  

## Receiving Email Alerts
There are two ways you can receive email alerts from Monit.  One option is to add your email address in the monit config file "jda".  Currently, the email recipients are configured as:
>set alert spacemansteve@gmail.com with reminder on 2 cycle
>
>set alert jdarchiveMonit@gmail.com with reminder on 2 cycle

The other option is to log into the jdarchiveMonit@gmail.com email account and [forward emails to your email address](https://support.google.com/mail/answer/10957?hl=en).  

## Changing Monit Config Files
After editing a config file, you should check it for syntax errors using "sudo monit -t".  To have Monit process the new config files, run "sudo monit reload".

## Trivia
Since the outgoing mail port (587) was already open, I did not have to change the server's firewall settings.

Monit logs to /var/log/monit.log.