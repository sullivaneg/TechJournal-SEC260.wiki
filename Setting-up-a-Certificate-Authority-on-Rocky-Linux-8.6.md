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

