
The production server runs [Monit](https://mmonit.com/monit/).  It is a open source tool for monitoring Linux and Unix systems.  According to "monit -V", version 5.14 is installed.

Monit config files are in /etc/monit.  To allow monit to send email alerts, I created a gmail account name jdarchiveMonit@gmail.com.  Monit can send email alerts to any account, it uses this account to connect to gmail's smtp mail server.  Sending mail is configured in [/etc/monit/monitrc](https://mmonit.com/wiki/Monit/Gmail).  
