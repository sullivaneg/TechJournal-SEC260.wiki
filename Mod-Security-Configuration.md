# Introduction
Mod security is an open-source Web Application Firewall that can be used with Apache. In this lab the goal is to compile and install the Mod_security module. From canvas "the Core Rules use the following techniques:
* **HTTP Protection** – detects violations of the HTTP protocol and a locally defined usage policy
* **Real-time Blacklist Lookups** – utilizes 3rd Party IP Reputation
* **Web-based Malware Detection** – identifies malicious web content by check against the Google Safe Browsing API.
* **HTTP Denial of Service Protections** – defends against HTTP Flooding and Slow HTTP DoS Attacks.
* **Common Web Attacks Protection** – detects common web application attacks
* **Automation Detection** – Detects bots, crawlers, scanners and other recognizable malicious activity
* **Integration with AV Scanning for File Uploads** – detects malicious files uploaded through the web application.
* **Tracking Sensitive Data** – Tracks Credit Card usage and blocks leakages.
* **Trojan Protection** – Detects access to Trojans horses.
* **Identification of Application Defects** – alerts on application misconfigurations.
* **Error Detection and Hiding** – Disguises error messages sent by the server. "


***

# Pre-Lab
1. With the previous lab I now have 3 index files at the following locations:
> * /var/www/vhosts/Emma.com/html/index.html - Emma.com index file
> * /var/www/vhosts/Sullivan.com/html/index.html - Sullivan.com index file
> * /var/www/html/index.html - web server index file
2. I deleted the index files for Sullivan.com and Emma.com
> Important note that since my HTTPS configuration in Assessment 01, I can only access my web server at **https**://10.0.17.22. http://10.0.17.22 takes me to the default apache test page.
4. I have an existing index.html file in var/www/html
5. Prelab simulated attack #1: 
> https://10.0.17.22/?../../boot
> Nothing happens but it allows me to pass it through.
> ![image](https://github.com/user-attachments/assets/745a3ae7-0834-40f9-815a-9e331bb1b6f8)
6. Prelab simulated attack #2:
> https://10.0.17.22??<script>XSS Attack</script>
> Again nothing happened but the server let me pass it through. 
> ![image](https://github.com/user-attachments/assets/5283ee8e-0ef2-45ce-adb2-22ced7342fb3)
7. Disable Apache "Testing 123" sample page
> Rename /etc/httpd/conf.d/welcome.conf to something without conf so it doesn't load.
> 1. ``` cp welcome.conf welcome.txt ```
> 2. ``` rm welcome.conf ```
> 3. ``` systemctl restart httpd ```


***

# Download and Installation
### Step 1: Install Mod_security Package on Apache-based VM (Rocky Linux VM)
> ``` [root@localhost]# def install mod_security -y ```

### Step 2: Check and confirm the integration of the module into Apache
> 1. Find the configuration file generated with the default rules at /etc/httpd/conf.d/mod_security.conf      
>    
> ![image](https://github.com/user-attachments/assets/5ad36006-6afa-4e13-8906-51d2b5b7ffa2)      
>      
> ![image](https://github.com/user-attachments/assets/254b1894-6df6-4bab-8c28-045032b70832)      
>      
> 2. Restart Apache and verify that the Mod_security module is loaded on restart.         
>  ```systemctl restart httpd ```                   
>  ```tail /etc/httpd/logs/error_log ```   
>          
> ![image](https://github.com/user-attachments/assets/f09094da-e662-4dbe-9d0c-9cb9397a46d2)

### Step 3: Reviewing Configuration and Log Files
The Mod_Security Configuration file has the path for the rules that we can add for customization and can help and the log file. 
> 1. Inspect /etc/httpd/conf.d/mod_security.conf and verify that the activated_rules folder is there:
> ```
> # ModSecurity Core Rules Set configuration
> IncludeOptional modsecurity.d/*.conf
> IncludeOptional modsecurity.d/activated_rules/*.conf
> ```    
>     
> ![image](https://github.com/user-attachments/assets/4172c345-86b0-4d89-a264-8c55364cccb0)   
>     
> 2. Verify that the log file was created at /var/log/httpd/modsec_audit.log    
>    
> ![image](https://github.com/user-attachments/assets/a8f3a8d7-6fbf-4db5-9772-e4fa3ab286ce)    


***


# Core Ruleset Configuration
We can get custom rulesets from the official repo. They are automatically symlinked to the activated rules and made effective by default. 

### Step 1: Install Mod_security_crs
> /etc/httpd/modsecurity.d/activated_rules before this step:     
>     
> ![image](https://github.com/user-attachments/assets/db6528f0-1d94-4eaa-81bb-eccc03bbfb15)    
>    
> 1. ``` [root@web conf.d]# def install mod_security_crs ```
> 2. Check /etc/httpd/modsecurity.d/activated_rules to make sure the rules were loaded.    
>    
> ![image](https://github.com/user-attachments/assets/d31fd735-48be-42c7-ae72-e8e7dc7e6516)    


***


# Core Ruleset Modification
This is to disable a rule that might cause problems in our lab environment. 

### Step 1: Go to /etc/httpd/modsecurity.d/activated_rules
> 1. vi modsecurity_crs_21_protocol_anomalies.conf
> 2. Find the rule "Check that the host header is not an IP address"
> 3. Comment out the line ``` SecRule REQUEST_HEADERS:Host "^[\d.:+$""phase:2,rev:'2',:ver... ```
> 4. Save file
> 5. ```systemctl restart httpd ```

*NOTE: THIS FILE DIDN'T EXIST IN MY FOLDER SO IF PROBLEMS COME UP LATER I'M GOING TO COME BACK TO THIS *
