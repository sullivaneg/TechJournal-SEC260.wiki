# Introduction
Cross-site scripting (XSS) bugs are common and dangerous. They can allow bad actors to steal or modify user data. In this lab we are going to be playing two levels of https://xss-game.appspot.com

***
# Level 1: Reflective XSS
![image](https://github.com/user-attachments/assets/a42f8a63-2436-421e-9edc-a32968a6b1fb)    

### Brief Explanation of Reflective XSS:
Reflected Cross-Site scripting is when an application receives data in an HTTP request and uses that data for a response. For example:
> www.website.com/welcome?name=Emma
> Web application responds: Hello Emma!
This is dangerous if there aren't protections in place such as sanitization of the input, attackers can put script in the URL or whatever search bar or input that the application is using to get that data and it will echo in the response and run.

### Step 1: Check if the search bar accepts script tags.
> 1. Input <script>BAD</script> into the seach bar    
>    
> ![image](https://github.com/user-attachments/assets/ff1af49c-38df-44a4-9f44-0fed0ad694c6)    
>    
> Now we know that this website will run script tags entered in the search bar.    

### Step 2: Input <script>alert('')</script>    
>       
> ![image](https://github.com/user-attachments/assets/e95047e8-9ea4-4fec-864b-83bf725fa3d7)      
>     
> ![image](https://github.com/user-attachments/assets/b98bd9b8-e7c2-477c-93aa-6640c02e70b6)     
>     

# Level 2: Stored XSS    
![image](https://github.com/user-attachments/assets/867c3129-aa82-4b5d-bc71-237d08a77280)      

### Brief Explanation of Stored XSS
Stored Cross-Site scripting happens when an application receives data, stores it on the server and reflects it back whenever any user accesses the affected webpage. For example, in the case of this level, a social media page without proper protections allows someone to post malicious script that gets executed anytime anyone visits that users page. 

### Hints: 
![image](https://github.com/user-attachments/assets/b5fe5760-4784-4aad-ab86-17ef6eb34f4c)

### Step 1: See if passing an image url will work
> 1. In my post I wrote <img src = <Cat picture link>" and posted it    
>     
> ![image](https://github.com/user-attachments/assets/58653d6a-f8e3-44e2-8f08-0254ce452fc5)     
>    
> It's massive but that is my cat picture. So, the post executes the image and also stores it because it's keeping the image up even when I reload. I should be able to pass a fake image url and do an onerror script.

### Step 2: Pass fake img url and onerror
> 1. ``` <img src = "fake" onerror=alert('')>```    
>     
> ![image](https://github.com/user-attachments/assets/b97234a1-e54b-440a-bb59-c65407f0adf4)      
>  



