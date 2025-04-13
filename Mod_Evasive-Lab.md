# Introduction
Apache has a module called mod_evasive that helps protect against DoS, DDoS and brute force attacks on a web server. It provides evasive action and report abuses via email and syslog. The module creates an internal dynamic table of IP addresses and can deny any single IP address that does the following:
* Requests the same page more than a few times per second
* Makes more than 50 concurrent requests per second
* Making any requests while temporarily blocked

NOTE: This lab was originally made for CentOS 7, this documentation will reflect changes necessary to run it on Rocky Linux 8.

***

# Installing mod_evasive
EPEL no longer provides mod_evasive so we will have to install it manually.
### Step 1: Install dependencies
> ``` dnf install httpd-devel gcc make ```

### Step 2: Download mod_evasive source code
> ``` cd /usr/local/src
> wget http://www.zdziarski.com/blog/wp-content/uploads/2010/02/mod_evasive_1.10.1.tar.gz ```

### Step 3: Extract and Compile
> ``` tar xzf mod_evasive_1.10.1.tar.gz
> cd mod_evasive 
> sudo apxs -cia mod_evasive20.c ```

### Step 4: Verify Module Installation
> ```httpd -M | grep evasive ```

### Step 5: Create Configuration File
> 1. ``` sudo vi /etc/httpd/conf.d/mod_evasive.conf ```     
> 2. Add these parameters
> > <IfModule mod_evasive20.c>      
> > DOSHashTableSize    3097     
> > DOSPageCount        2      
> > DOSSiteCount        50     
> > DOSPageInterval     1     
> > DOSSiteInterval     1     
> > DOSBlockingPeriod   10     
> > DOSEmailNotify      admin@yourdomain.com     
> > DOSLogDir           "/var/log/httpd/mod_evasive"      
> > </IfModule> 

### Step 6: Set Up Log Directory
> 1. ```mkdir -p /var/log/httpd/mod_evasive```
> 2. ``` chown apache:apache /var/log/httpd/mod_evasive```

### Step 7: Restart Apache
> ```systemctl restart httpd```