# Introduction
IIS stands for Internet Information Services, it's a web server application for Windows Servers. It is not active by default but can be enabled as a server "role". The goal for this lab is to install and configure IIS on our Windows Server VM.

***
# Installation
1. In Server Manager -> Manage -> "Add Roles and Features"    
2. **"Before you begin"** Page -> Next
3. **"Installation Type"** Page -> Select "role-based or feature-based installation"     
 
![image](https://github.com/user-attachments/assets/ecf7cd4e-fd0f-416c-a7ef-20394881438f)     
     
4. **"Server Selection"** Page -> Select a server from the server pool, select desired computer.    
 
![image](https://github.com/user-attachments/assets/39af19db-5b31-4376-89d1-86ba0173bdf4)    
    
5. **"Server Roles"** Page -> Select Web Server (IIS)
> * Pop up box: Check the dialog box to "Include Management tools" -> Add Features     
>     
> ![image](https://github.com/user-attachments/assets/15503915-cee2-457b-a0a6-97693e0e96ad)    
>    
> Next

6. **"Select Features"** Page -> Notice the preselected role services     
> * .NET Framework 4.7 Features (2 of 7 installed)
> * * .NET Framework 4.7 (Installed)
> * * WCF Services (1 of 5 installed)
> * * * TCP Port Sharing (Installed)
> * System Data Archiver (Installed)
> * Windows PowerShell (2 of 5 installed)
> * * Windows Powershell 5.1 (Installed)
> * * Windows Powershell ISE (Installed)
> * WoW64 Support (Installed)
> * XPS Viewer (Installed)
    
7. **"Web Server Role (IIS)"** Page -> Next 
8. **"Select Role Services"** Page -> Note preselected role services
> My Installed Roles
> * Web Server
> * * Common HTTP Features
> * * * Default Document
> * * * Directory Browsing
> * * * HTTP Errors
> * * * Static Content
> * * Health and Diagnostics
> * * * HTTP Logging
> * * Performance
> * * * Static Content Compression
> * * Security
> * * * Request Filtering
> * * Management Tools
> * * * IIS Management Console

9. **"Confirm Installation Selections"** Page -> Install

### Verify that IIS installed successfully
On the Windows 10 Workstation: ``` http://10.0.17.18 ```      
![image](https://github.com/user-attachments/assets/20629090-5a8f-4a39-9917-7da0227ce4b4)


***

# Add a Website to IIS
1. Open IIS Manager
2. On the connections panel, right-click the Sites node in the tree and click "Add Website"     
![image](https://github.com/user-attachments/assets/5c7176c5-438c-48cb-bc71-3bb6aa9a1382)     
3. In the Add Website dialog box input a name for your website in the "Site Name" box    
> * In the "Physical Path" box click the (...) button 
> * Go to c:\inetpub
> * Make a New Folder called "SEC260Site"
> * Accept the defaults for "Binding" and run on port 80
> * Check the dialog box that says "Start Website Immediately"     
>    
> ![image](https://github.com/user-attachments/assets/f9a966d6-4486-4dc5-9074-e2cbe7cb4fde)    
> ![image](https://github.com/user-attachments/assets/9764eae8-a720-4d25-bf42-a91ee70b51d4)    
> 
> Accept the Warning.    
>     
> ![image](https://github.com/user-attachments/assets/18d3e8a2-1a05-4eef-a282-61b132aa2fb2)      
>    
4. Under the connections panel -> Sites -> Default Website -> Stop    
![image](https://github.com/user-attachments/assets/bcbc3ab0-7871-47d6-ba05-8805cc3cdec7)

5. Under the connections panel -> Sites -> Emma-Website -> Start     
![image](https://github.com/user-attachments/assets/0294420f-ee3f-41b9-a235-74de2263bd01)


***

# Configure Anonymous Authentication
From the canvas: "Anonymous authentication gives users access to the public areas of your website without prompting them for a user name or password. You can configure anonymous authentication by using the default anonymous user account (IUSR), or you can set up a local user account for anonymous users."
1. In the Home View click "Authentication"     
![image](https://github.com/user-attachments/assets/46cb5849-d478-4e50-bc20-353cff199c9a)
2. On the Authentication page -> Anonymous Authentication -> Edit: We're going to set the security principal.
> In the "Edit Anonymous Authentication Credentials" dialog box you can do one of the following:
> 1. Select Application pool identity as the default is IUSR
> 2. Select OK because the Specific user default is also IUSR.    

***

# Set "Default Document"    
1. Open Notepad
2. Create a text file with some text.    
![image](https://github.com/user-attachments/assets/3920c465-4b86-49e1-a422-2475b9a6775a)

3. Save file as sec260.html to desktop and *make sure to change "Save as" type to "All files" so it doesn't add .txt. 
4. Move sec260.html to ``` c:\inetpub\SEC260Site ```
5. Go back to IIS manager and select Emma-Website
6. Double click "Default Document"     
![image](https://github.com/user-attachments/assets/85e42896-2246-427c-9636-6cb3c2fcd577)     
7. Click "Add" and put in sec260.html -> enter and then move sec260.html to the top of the list. 
8. Click on your website in the Connections panel again and restart under the Actions -> Manage Website
9. Reload the page from my Kali browser and I should see my sec260.html file    

![image](https://github.com/user-attachments/assets/641ee8a2-cce1-40e3-be9f-5c80e362d4bf)


***

# Lab Questions
### What is the default user account that runs IIS?
IUSR
### Where is the path of the default location for websites with IIS?
%SystemDrive%\inetpub so in my case c:\inetpub
### What is the default path for web server logs?
%SystemDrive%\inetpub\logs\LogFiles so in my case c:\inetpub\logs\LogFiles       
![image](https://github.com/user-attachments/assets/1fc66c0c-9573-4712-b52b-b317e99ffd1e)
