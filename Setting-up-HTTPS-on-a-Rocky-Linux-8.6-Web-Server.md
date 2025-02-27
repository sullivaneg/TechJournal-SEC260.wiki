# Objective of this Lab
Finishing the CA Lab via AI, you pick up from the previous AI lab: you should have the web server's certificate on the web server. Next, you will complete the process of making your site HTTPS (using Perplexity or another AI platform of your choosing). 

=========================

Copy the files into the following locations:

Web Server certificate: /etc/pki/tls/certs
Web server private key: /etc/pki/tls/private

Install mod-ssl


Update /etc/httpd/conf.d/ssl.conf

Find SSLCertificateFile and make sure the path and filename match your certificate file
Find SSLCertificateKeyFile and make sure the path and filename match your key file

Update firewall 

=================================================================
# Creating an AI Prompt to use on Perplexity
You are a Linux intern with two Rocky Linux 8.6 servers. You have created a Certificate Authority (CA) using OpenSSL on one of your servers. You have previously requested a digital certificate from a web server, transferred the certificate request from the web server to the CA and which then signed a corresponding digital certificate for the web server. Then finally you securely copied the issued digital certificate to the web server's root user's home directory. Your final goal is to use the Web server certificate created to set up HTTPS on the Web Server
   
Host 1 = named "Web Server", it currently has httpd Apache running using a HTTP default URL
Host 2: named "Certificate Authority" is a fresh install with sshd running and the following documents

File Locations: 
Host 1 has websrv.key (web server private key), websrv.csr, and websrv.crt (certificate) located in /host/
Host 2 has ca.key (CA Private Key), cacert.pem (CA Certificate), websrv.crt (certificate) located in /host/ca/

You will copy the files into the following locations:

Web Server certificate: /etc/pki/tls/certs
Web server private key: /etc/pki/tls/private

Install mod-ssl

Update /etc/httpd/conf.d/ssl.conf

Find SSLCertificateFile and make sure the path and filename match your certificate file
Find SSLCertificateKeyFile and make sure the path and filename match your key file

Update firewall 

Final result: You will be able to load your web server into a browser with HTTPS. 

You will provide brief instructions and decode syntax commands and arguments encountered, as well as summarize any files created.

If you understand so far, then you may begin after providing a funny joke or saying involving some type of insect.

# Generated AI steps
### On Host 1: Web Server
1. Install mod_ssl, the Apache Module for SSL Support   

    '''
    sudo dnf install mod_ssl
    '''   

2. Copy the certificate and private key   

    '''
    sudo cp /host/websrv.crt /etc/pki/tls/certs/
    sudo cp /host/websrv.key /etc/pki/tls/private/
    '''   

*** Edits Made: I got rid of /host/ when I entered it since everything was stored in the home directory of the web server   

3. Update SSL configuration   
   

    '''
    sudo nano /etc/httpd/conf.d/ssl.conf
    '''   

Add/update the following lines:   

    '''
    SSLCertificateFile /etc/pki/tls/certs/websrv.crt
    SSLCertificateKeyFile /etc/pki/tls/private/websrv.key
    '''   

*** Edits made: changed to vi because I prefer it. Leave me alone!   

*** Note: Listen 443 HTTPS   

4. Update Firewall to let through HTTPS traffic   
   

    '''
    sudo firewall-cmd --permanent --add-service=https
    sudo firewall-cmd --reload
    '''   

5. Restart Apache   

    '''
    sudo systemctl restart httpd
    '''   

This should apply the new SSL configuration.
# Moment of Truth
![image](https://github.com/user-attachments/assets/9a6323e2-b9ae-4cfa-8639-f7393b2e59f0)   


We have achieved https status. 

![image](https://github.com/user-attachments/assets/20137f8b-ac40-442a-a930-6ab54d9aeedc)   

It doesn't like us because it's a self signed certificate. 

![image](https://github.com/user-attachments/assets/86556027-1b27-4962-ab32-9c762c3edf9d)   

But we do have a working certificate!
# AI Reflection
I took a lot of inspiration from the prompt from our previous lab [Certificate Authority AI Lab](https://github.com/sullivaneg/SEC260/wiki/Setting-up-a-Certificate-Authority-on-Rocky-Linux-8.6), however I updated it with changes reflected in the first lab and specific needs for the current lab. Aside from one or two changes in specific file paths that I didn't specify in my prompt, the output from the AI gave me no errors and I was able to complete the lab in like ~20 minutes. 


