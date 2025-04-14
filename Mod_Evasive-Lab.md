# Introduction
Apache has a module called mod_evasive that helps protect against DoS, DDoS and brute force attacks on a web server. It provides evasive action and report abuses via email and syslog. The module creates an internal dynamic table of IP addresses and can deny any single IP address that does the following:
* Requests the same page more than a few times per second
* Makes more than 50 concurrent requests per second
* Making any requests while temporarily blocked

NOTE: This lab was originally made for CentOS 7, this documentation will reflect changes necessary to run it on Rocky Linux 8.

***

# Installing mod_evasive
EPEL no longer provides mod_evasive so we will have to install it differently. 

### Step 1: Install wget
> 1. ``` def update ```
> 2. ``` dnf install wget ```

### Step 2: wget the package
> ``` wget https://pkgs.sysadmins.ws/e18/base/x86_64/raven-release-1.0-3.e18.noarch.rpm ```

### Step 3: 
