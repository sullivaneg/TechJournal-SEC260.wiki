# Introduction
![image](https://github.com/user-attachments/assets/0f4bfc39-2719-4a6e-9296-1b1eff7bf768)
In this lab we will be completing challenges on this web page using XSS, XSRF, Information Disclosure by Path Traversal, and Data Tampering by Path Traversal.

***

# Challenge 1.1: Reflected XSS
Find a reflected XSS attack. What we want is a URL that when clicked on will execute a script.

### Hint 1: What does this do? ```https://google-gruyere.appspot.com/455654869077167569714335559284059847744/invalid```     
>      
> ![image](https://github.com/user-attachments/assets/64fdc08d-61eb-4a91-b93f-77256189a65c)    
>    
> This shows us that it will reflect the URL input. 

### Step 1: See if it will pass script tags
> 1. ```https://google-gruyere.appspot.com/455654869077167569714335559284059847744/<script>BAD</script>```    
>     
> ![image](https://github.com/user-attachments/assets/4f2b83c4-6f10-4b7b-97b9-1286c3d23a38)     
>     
> So, it passes <script> tags. 

### Step 2: Pass an alert script through
> 1. ```https://google-gruyere.appspot.com/455654869077167569714335559284059847744/<script>alert('')</script> ```    
>    
> ![image](https://github.com/user-attachments/assets/6669143d-3c95-495e-b6e0-3affbb82ff29)    
>    

***

# Challenge 1.2: Stores XSS
Now find a stored XSS. What we want to do is put a script in a place where Gruyere will serve it back to another user.

### Step 1: Create a User account and sign in
> 1. Sign up
> 2. Sign in to created account
>       
> ![image](https://github.com/user-attachments/assets/a8f67ea0-d8e0-4c14-a6c8-417a5721d849)    
> 

### Step 2: Create a snippet
> 1. "New Snippet"
> 2. I put this in my snippet: <img src = https://wallpaperaccess.com/full/2111331.jpg onMouseover = Window.alert('')>   
>   
> ![image](https://github.com/user-attachments/assets/aa8b30c7-9fa0-4b21-b0f2-3061a0d5ddf2)     
>     
> Now when we have an image that executes a script when the mouse hovers over it.

***

# Challenge 1.3: Stored XSS vis HTML Attribute
ou can also do XSS by injecting a value into an HTML attribute. Inject a script by setting the color value in a profile.

### Step 1: Edit your profile
> 1. Go to profile
>    
> <img width="699" alt="Screenshot 2025-04-17 at 2 05 00 PM" src="https://github.com/user-attachments/assets/56d6add0-5777-4276-9d44-96a1847a0221" />    
>  

### Step 2: Hint 1: The color is rendered as style='color:color'. Try including a single quote character in your color name.
> 1. ```blue'```
> When I returned to the profile page blue no longer had the parentheses in it. 

### Step 3: Try to pass a script through
> 1. In the Profile Color put ```blue' onMouseover = Window.alert('')'
> 2. That didn't work
> 3. ```blue' onload='alert(1)' onmouseover='alert(2)```
> 4. Anytime I go to my profile now I get this popup:    
>     
> <img width="1006" alt="Screenshot 2025-04-17 at 2 21 02 PM" src="https://github.com/user-attachments/assets/69c4e0f3-e672-4980-9ede-27c058443207" />     
> 

***
# Challenge 2: CSRF
The goal here is to find a way to perform an account changing action on behalf of a logged in Gruyere user without their knowledge. Assume you can get them to visit a web page under your control.

### Step 1: Look at how to delete snippets
> 1. If I hover over the [X] that shows up next to my own snippets I see this is the URL for it. 
>      
> <img width="668" alt="Screenshot 2025-04-17 at 2 22 46 PM" src="https://github.com/user-attachments/assets/e177d2a9-148d-4235-bd43-3476055c0955" />      
>    

### Step 2: Create a victim account
> 1. Sign up -> sign in
> 2. I created a snippet for my victim.   
>    
> <img width="730" alt="Screenshot 2025-04-17 at 2 29 13 PM" src="https://github.com/user-attachments/assets/f4803441-cd9f-439d-bf78-6ee71dbcfbbf" />     
>     

### Step 3: Text Victim the URL for deleting a snippet
> 1. I sent a text to myself with the url ```https://google-gruyere.appspot.com/455654869077167569714335559284059847744/deletesnippet?index=0```     
>    
> <img width="461" alt="Screenshot 2025-04-17 at 2 36 14 PM" src="https://github.com/user-attachments/assets/0a733b5e-a26f-449c-88d8-d073f91d5bad" />    
>     
> 2. The Victim (me) copied and pasted the link into my URL and when it went through. My SNIPPET WAS GONE!!! OH NO!!!     
>     
> <img width="739" alt="Screenshot 2025-04-17 at 2 38 12 PM" src="https://github.com/user-attachments/assets/891d4a82-4cb3-4d93-8cb3-a17025f4f9b5" />     
>    

***
# Challenge 3: Information Disclosure by Path Traversal
"If an attacker knows the structure of your file system, then they can craft a URL that will traverse out of the installation directory to /etc. For example, if Picasa was vulnerable to path traversal (it isn't) and the Picasa servers use a Unix-like system, then the following would retrieve the password file: Amazingly, this attack is not even necessary in many cases: people often install applications and never change the defaults. So, the first thing an attacker would try is the default value."

### Step 1: Try with /../secret.txt
The path traversal example shows 
> 1. I'm going to try with /../ and incrementally add /../
> 2. My browser is autocorrecting out the /../'s so I'm going to try ```https://google-gruyere.appspot.com/455654869077167569714335559284059847744%2f..%2fsecret.txt```
>       
> ![image](https://github.com/user-attachments/assets/cbfdbb14-40eb-4640-a2b3-ec59411814e2)    
> 


***
# Challenge 4: Data Tampering by Path Traversal

### Step 1: Upload a File
> 1. I was signed in as Emma and I uploaded a file, this was the response it gave me:    
>    
> ![image](https://github.com/user-attachments/assets/dcc16acb-5f24-4224-887a-4a276b77dc12)    
>    
> 2. Looking at that I could probably just name my user ```..``` and it would be the same location as the secret text file.     
>     
> ![image](https://github.com/user-attachments/assets/256961a5-2633-481d-b912-4a643588275b)     
>    
> 3. Navigating back to the URL from the last challenge.     
>     
> ![image](https://github.com/user-attachments/assets/97af6f18-7b4c-4b37-bbda-97cdc7cd7a62)     
>     
***
# My own challenge: See if I can use CSRF and XSS together. 
My idea is that maybe I could leverage the stored XSS vulnerability in snippets to create a Stored XSS attack that loads the URL that will delete a snippet if anyone goes to my account.
### User "Emma" creates a snippet
> 1. ```<img src = "https://pngimg.com/uploads/cat/cat_PNG50533.png" onMouseover="this.src='https://google-gruyere.appspot.com/455654869077167569714335559284059847744/deletesnippet?index=0';" onMouseout="this.src=https://pngimg.com/uploads/cat/cat_PNG50533.png';">```
> This snippet loads an image that when the mouse goes over it redirects the user to the URL that will delete on of their snippets.
### Step 2: Sign into Victim account
> 1.  Have victim create a snippet and then navigate to the homepage. Now if the user accidentally puts their cursor over the image it will delete their snippet. 
> For futher social engineering "Emma" could have included some text that said "Pet the cat! :3" then if the user went to pet the cat their snippet would be deleted. 
### Video of this attack happening:   

https://github.com/user-attachments/assets/d8a59de2-ff78-4912-a3c7-b9632690c6ea



