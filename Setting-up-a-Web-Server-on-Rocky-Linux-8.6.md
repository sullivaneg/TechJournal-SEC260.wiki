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
2. Change your system hostname permanently: FirstName
3. Moment of Truth … Enter Exit to close the login session
4. Hostname display check
5. Login using new password check

### Set-up Apache/HTTPD
1. Via CLI, run “ip addr” to confirm you have an non-loopback IPv4 address (We'll use this IPv4 in a bit.)
2. "ping -c1 google.com" for good measure  #ZeroTrust
> * IF network connectivity was successful, then install Apache/httpd: dnf install -y httpd   (may take a moment)
3. Enable the HTTP [DaemonLinks to an external site.](https://en.wikipedia.org/wiki/Daemon_(computing)) to start on boot && start the Apache service && check its status (1-liner): systemctl enable httpd && systemctl start httpd && systemctl status httpd | grep -i “active”
4. Allow HTTP through the firewall: firewall-cmd --permanent --add-port=80/tcp
5. Reload firewall config: firewall-cmd --reload
6. Verify that firewall is open: firewall-cmd --query-port=80/tcp (should report "yes")
*** Should you encounter issues, check Apache error logs for clues: journalctl -u httpd

### Testing your server
1. On the web server, let's[ curlLinks to an external site.](https://en.wikipedia.org/wiki/CURL) it:  curl -s http://Your_IP_Here | grep -i "powered by rocky linux"   
2. Embracing our [CLILinks to an external site.](https://en.wikipedia.org/wiki/Command-line_interface) prowess further, let’s prepare Rocky to use applications like a web browser by installing some needed packages:
3. dnf install -y [dnf-plugins-coreLinks to an external site.](https://github.com/rpm-software-management/dnf-plugins-core) 
4. dnf install -y [epel-releaseLinks to an external site.](https://docs.fedoraproject.org/en-US/epel/)
5. dnf [config-managerLinks to an external site.](https://dnf-plugins-core.readthedocs.io/en/latest/config_manager.html) --set-enabled powertools
6. dnf update -y   (this will take a bit, so launch and enjoy snack time)
7. dnf install -y [lynxLinks to an external site.](https://en.wikipedia.org/wiki/Lynx_(web_browser))
8. Launch your Lynx web browser using your IPv4 address discovered earlier
lynx http://Your_IP_Here
9.Parse through the text, particularly the first two sentences
10. You should see an Apache default test page, via Lynx

***
# Setting up HTTP on Rocky Linux 8.6 using AI prompt
## Prompt Creation
You are a Linux intern. You have one Rocky Linux 8.6 server. This host is a fresh install. You are going to install Apache httpd service on the host. You are going to enable the http Deamon to start on boot, start the Apache service and check it's status all in one line. You are going to allow http through the firewall and reload. You are going to verify that the port tcp/80 is open. 

The webpage should be located at http://10.0.17.22. 

To test the server we are going to curl it and grep for "powered by rocky linux". Then you are going to install some packages. The following packages need to be installed: dnf-plugins-core, epel-release, config-manager. Update. Then install lynx. Then you are going launch the lynx web browser and attempt to see the web page. 

You will provide brief instructions and decode syntax commands and arguments encountered, as well as summarize any files created. 

If you understand so far you may begin after providing a funny joke about moths. 
## AI step output
1. Install and configure Apache   
   
    '''
    sudo dnf install httpd -y && sudo systemctl enable --now httpd && sudo systemctl status httpd
    '''   
   
2. Configure firewall   
   
    '''
    sudo firewall-cmd --permanent --add-service=http && sudo firewall-cmd --reload
    '''
   
3. Verify Open Ports   
   
    '''
    sudo ss -tuln | grep :80
    '''   
   
4. Test the server   
   
    '''
    curl http://10.0.17.22 | grep -i "powered by rocky linux"
    '''   
   
5. Install additional packages   
   
    '''
    sudo dnf install dnf-plugins-core epel-release -y && sudo dng config-manager --set-enabled powertools && sudo dnf update -y
    '''   
   
6. Install and Use Lynx   
   
    '''
    sudo dnf install lynx -y && lynx http://10.0.17.22
    '''   

***

# AI Reflection
I haven't tested this in my Rocky Linux server. I am going to ask perplexity to shift that to Kali Linux and try it on my personal VM. However just from looking at the commands we were given vs. the commands perplexity came up with, there are definitely some differences.

***
# Setting up HTTP on Kali Linux using AI steps
1. Install Apache   
    
    '''
    sudo apt install apache2 -y
    '''   
   
2. Enable, start, and check Apache status.  
   
    '''
    sudo systemctl enable apache2 && sudo systemctl start apache2 && sudo systemctl status apache2
    '''   
   
3. Configure Firewall.  
   
    '''
    sudo ufw allow http && sudo ufw reload
    '''   
   
*** Note: I had to download ufw and start it before I could reload.  
   
4.  Verify Open Ports  
   
    '''   
    sudo ss -tuln | grep :80.
    '''  
   
5. Test the server.  
   
    '''
    curl http://10.211.55.5 | grep "apache"
    '''   
   
<img width="907" alt="Screenshot 2025-02-27 at 2 38 47 AM" src="https://github.com/user-attachments/assets/b8e8569d-0a0b-4b50-b72a-6c219f93ece3" />   
   
Success!!!   
   
6. Install additional packages.  
   
    '''
    sudo apt update && sudo apt install -y lynx
    '''   
   
7. Use Lynx.  
   
    '''
    lynx http://10.211.55.5
    '''   
   
  
<img width="872" alt="Screenshot 2025-02-27 at 2 41 15 AM" src="https://github.com/user-attachments/assets/bab63ecd-f1f6-4790-9a4b-de00a683745b" />   
   
Success!!   
# Kali Linux Test Reflection
It worked! Hopefully this means good things for my midterm tomorrow. 


