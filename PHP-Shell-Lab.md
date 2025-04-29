# Introduction
Web shells are often used by attackers to get access to a web server and gain persistence.

***

# Lab - Prep - Install PHP
### Step 1: Install PHP
> 1. ```dnf module list php``` to check for available php versions
> 2. Activate a newer module -> ```dnf module enable php:8.2```
> 3. Install PHP with modules -> ```dnf install php php-client php-gd php-curl php-zip php-mbstring```
> 4. Validate installed version -> ```php -v```

### Step 2: Create info page
> 1. Create the file /var/www/html/info.php with the following syntax.      
>     
> 

***

# Challenge 1: 
Build a simple PHP Shell that allows command execution through GET request


