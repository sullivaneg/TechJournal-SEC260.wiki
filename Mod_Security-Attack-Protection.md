# Introduction
To see part 1 of this lab [[Mod Security Configuration]]. After part 1, my Apache web server has a configured mod_security module that has the default rules from the official repo activated. This should protect against common attack types like XSS and SQL injection. In part 2 of this lab, we are going to attempt some attacks.

***
# XSS Attack
> 1. In a browser request a simulated bad page from your server.
> ``` https://10.0.17.22/??<script>EVIL</script> ```    
>    
> Now we get a forbidden error message    
> ![image](https://github.com/user-attachments/assets/85a76940-18bd-4086-9f80-52b92ead557f)    
>    
> 2. Check modsec_audit.log    
>    
> ![image](https://github.com/user-attachments/assets/8af40aa4-0f1c-4071-a4e6-80fdc18d9e3a)    


***

# Directory Traversal Attack
Directory transversal attacks are harmful because they can allow attackers to access files they shouldn't be able to. 
> 1. In a browser request a simulated tranversal attack    
> ``` https://10.0.17.22/?../../boot ```    
>   
> Now we get a forbidden message    
> ![image](https://github.com/user-attachments/assets/cee25647-bd02-43e4-9d1a-b15d89ccfad6)    
>    
> 2. Check modsec_audit.log    
>    
> ![image](https://github.com/user-attachments/assets/f472adad-3dec-42e6-8e34-09e77f4601b0)     


***






