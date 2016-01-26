## The Problem
During the week of 1/25/2016 I noticed both the production and the development system was under a brute force password attack.  This was detected with "tail -f /var/log/auth.log" and watching the constant flow of failed login attempts:
>Jan 26 14:53:48  sshd[7887]: last message repeated 5 times

>Jan 26 14:53:48 ip-10-73-128-167 sshd[7887]: Disconnecting: Too many authentication failures for root [preauth]
>Jan 26 14:53:48 ip-10-73-128-167 sshd[7887]: PAM 5 more authentication failures; logname= uid=0 euid=0 tty=ssh ruser= rhost=59.63.188.53  user=root
>Jan 26 14:53:48 ip-10-73-128-167 sshd[7887]: PAM service(sshd) ignoring max retries; 6 > 3
>Jan 26 14:53:51 ip-10-73-128-167 sshd[7889]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=59.63.188.53  user=root
>Jan 26 14:53:53 ip-10-73-128-167 sshd[7889]: Failed password for root from 59.63.188.53 port 10066 ssh2

On prod, it seems all the attacks are to the account with username root.  On dev, other usernames are being guessed.  

##Susceptibility
For production, the root account does not accept logins (only available via sudo, but I need to double check).  Also the ubuntu account requires a ssh key and does not use passwords.  So, I do not think production is really susceptible.  This is not the case for the dev server.  The server does use username and passwords to authenticate so this attack could succeed.  

##Prevention
A quick review of the options points to Fail2ban.  It is [the most popular](https://www.google.com/trends/explore#q=fail2ban%2C%20denyhosts%2C%20ossec&cmpt=q&tz=Etc%2FGMT%2B5) option, has been recently updated, has [useful documentation](http://www.fail2ban.org/wiki/index.php/Main_Page) and is discussed on stackoverflow.  Like similar tools, fail2ban scans for attacks by reading standard log files.  For example, from /var/log/auth.log it can see repeated failed login attempts from a specific IP address and add the address to a blacklist.  Other kinds of attacks are also detected.

##Configuring Fail2ban
Fil2ban is installed with:
>sudo apt-get install fail2ban

