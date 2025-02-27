# Certificate Authority Overview Diagram
![image](https://github.com/user-attachments/assets/09e95d9e-4b99-446e-abe2-c7ad488c0897)
# Cabling, named sudo user and Box Configuration
![image](https://github.com/user-attachments/assets/70ecdcd3-7a24-447b-8f75-5da87dc1865e)
## Cabling
In this environment our boxes are on the WAN. This means our default gateway will be 10.0.17.2 and our ip will be in the 10.0.17.x range.
## Named Sudo User
1. Sign in using defaults
2. Adduser emma
3. usermod -aG wheel emma
## Box Configuration
1. sudo nmtui
2. edit connection for ens192
3. Changed ipv4 from automatic to manual, input an ip of 10.0.17.61, default gateway 10.0.17.2 and DNS of 1.1.1.1.
4. Set system hostname to ca-Emma
# Due Diligence Prelab
## Make sure sshd is running
1. firewall-cmd --list-all
> * if not on the list: firewall-cmd --permanent --zone=public --add-service ssh
2. systemctl status sshd
> * if not enabled: systemctl enable sshd | systemctl restart sshd
## Allow port 22 through firewall
firewall-cmd --add-port=22/sctp
# Using Perplexity ai to set up a CA
## The prompt (courtesy of Joe Eastman)
You are a Linux intern, and you have two Rocky 8.6 Linux servers. Your final objective is to create a Certificate Authority (CA) using OpenSSL. Next, you will then request a digital certificate from a web server, transfer the certificate request from the web server to the CA which then signs a corresponding digital certificate for the web server. Finally, you will securely copy the issued digital certificate to the web server's root user's home directory. This makes for a good save point, to double-check before proceeding any further. 

You will provide brief instructions and decode syntax commands and arguments encountered, as well as summarize any files created.

Host 1 = named "Web Server", it currently has httpd Apache running using a HTTP default URL.

Host 2 = named "Certificate Authority", it is a fresh install.

Sticky Note under Host 2 as hints = Make sure to use "Joyce310" as organization name, org unit name, and common name when prompted. When generating a private key for the web server and a certificate request, make sure the earlier entries match from the last sentence. Make sure to record the password set for the private key. No need for passphrases. Some common items to troubleshoot: syntax, file names, passwords, file paths, access, error messages, logs.

Final Output: Run individually "cat" commands to display the cacert.pem on CA, as well as the websrv.key and websrv.crt files on the web server.

Ok, that's everything. If you understand so far, then you may begin after providing a funny joke or saying involving cats.
# Steps provided
### On the CA server
1. create a directory for the CA   
   
    '''
    mkdir -p /root/ca
    cd /root/ca
    '''   

2. Generate the CA Private Key   
   
    '''
    openssl genrsa -out ca.key 2048
    '''   

This command creates a 2048-bit RSA private key
3. Create the CA certificate   

    '''
    openssl req -x509 -new -nodes -key ca.key -sha256 -days 1825 -out cacert.pem
    '''   

When you are prompted use "Joyce310" as the organization name, the organizational unit name, and common name. This creates a self-signed certificate that is valid for 5 years. 
4. Look at the CA certificate   

    '''
    cat cacert.pem
    '''   

### On the Web Server
1. Generate a private key for the web server   

    '''
    openssl genrsa -out websrv.key 2048
    '''   

2. Create a Certificate Signing Request   

    '''
    openssl req -new -key websrv.key -out websrv.csr
    '''   

It asked for a challenge password. I did a . so there shouldn't be one.
3. Display the private key   

    '''
    cat websrv.key
    '''   

4. Securely copy the CSR to the CA   

    '''
    scp websrv.csr root@10.0.17.61:/root/ca/
    '''   

### Go back to the CA server
5. Sign the CSR to create the web server's certificate   

    '''
    cd /root/ca
    openssl x509 -req -in websvr.csr -CA cacert.pem -CAkey ca.key -CAcreateserial -out websrv.crt -days 365 -sha256
    '''   

![image](https://github.com/user-attachments/assets/99baf6d9-6a92-4587-af48-fa3d17254a9d)
6. Securely copy the signed certificate back to the web server   

    '''
    scp websrv.crt root@10.0.17.22:/root/
    '''   

### Back to Web Server Host
7. Display the received certificate   

    '''
    cat websrv.crt
    '''   

# Post Lab debrief
### Files created
* On CA (Host 1) (10.0.17.61): ca.key (CA private key), cacert.pem (CA Certificate), websrv.crt (Certificate)
* On Web Server (Host 2) (10.0.17.22): websrv.key (Web Server Private Key), websrv.csr (Certificate Signature Request), websrv.crt (Certificate)
### AI Reflection
With the super specific prompt given, every step of this lab was simple and easy. I ran into no hiccups.