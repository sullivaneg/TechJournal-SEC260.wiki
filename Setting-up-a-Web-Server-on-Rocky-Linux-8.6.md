# Overview
The first section of this tech Journal will focus on setting up a HTTP server on Rocky Linux 8.6 with the instructions we were given in the first lab of this course. The second section is my attempt to recreate those instructions using an AI prompt to prepare for my midterm. 

***
# Setting up HTTP on Rocky Linux 8.6 (Direct Copy from SEC260 Canvas) 
## Installing a Simple Rocky OS Web Server 
### Cabling
1. In vCenter, select the Rocky VM and then edit its settings (it's a right-click)
2. Validate its network adapter is set to to WAN, and OK out
3. Power on VM, then login using default credentials (Canvas Homepage)
### To tidy up the OS a bit after logging in: 
1. Change your root’s default password & do not forget it
> * I usually create a named root user and an associated password ([Adding a new Sudo user to Linux](https://github.com/sullivaneg/SEC260/wiki/Creating-a-Named-Sudo-User-in-Linux)
Change your system hostname permanently: FirstName ([hostnamectlLinks to an external site.](https://manpages.org/hostnamectl))
Moment of Truth … Enter Exit to close the login session
Hostname display check
Login using new password check
  Set-up Apache/HTTPD

Via CLI, run “ip addr” to confirm you have an non-loopback IPv4 address (We'll use this IPv4 in a bit.)
"ping -c1 google.com" for good measure  #ZeroTrust
IF network connectivity was successful, then install Apache/httpd: dnf install -y httpd   (may take a moment)
Enable the HTTP [DaemonLinks to an external site.](https://en.wikipedia.org/wiki/Daemon_(computing)) to start on boot && start the Apache service && check its status (1-liner): systemctl enable httpd && systemctl start httpd && systemctl status httpd | grep -i “active”
Allow HTTP through the firewall: firewall-cmd --permanent --add-port=80/tcp
Reload firewall config: firewall-cmd --reload
Verify that firewall is open: firewall-cmd --query-port=80/tcp (should report "yes")
Should you encounter issues, check Apache error logs for clues: journalctl -u httpd
 
Testing your server

On the web server, let's[ curlLinks to an external site.](https://en.wikipedia.org/wiki/CURL) it:  curl -s http://Your_IP_Here | grep -i "powered by rocky linux"   
Embracing our [CLILinks to an external site.](https://en.wikipedia.org/wiki/Command-line_interface) prowess further, let’s prepare Rocky to use applications like a web browser by installing some needed packages:
dnf install -y [dnf-plugins-coreLinks to an external site.](https://github.com/rpm-software-management/dnf-plugins-core) 
dnf install -y [epel-releaseLinks to an external site.](https://docs.fedoraproject.org/en-US/epel/)
dnf [config-managerLinks to an external site.](https://dnf-plugins-core.readthedocs.io/en/latest/config_manager.html) --set-enabled powertools
dnf update -y   (this will take a bit, so launch and enjoy snack time)
dnf install -y [lynxLinks to an external site.](https://en.wikipedia.org/wiki/Lynx_(web_browser))
Launch your Lynx web browser using your IPv4 address discovered earlier
lynx http://Your_IP_Here
Parse through the text, particularly the first two sentences
You should see an Apache default test page, via Lynx