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
   

2. 
