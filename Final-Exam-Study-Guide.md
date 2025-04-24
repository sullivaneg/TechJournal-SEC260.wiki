# Introduction
This is the study guide for my SEC-260 final, spring of 2025. 

***
## Web Application Tiers
Three-tier architecture for Web Applications.

### Presentation Tier
The presentation tier is the user interface and communication layer of the application. 
* Displays information
* Collects information for user
* Can be run on a web browser, desktop application or GUI. 
* Web Applications presentation is developed using HTML, CSS and Javascript. 

### Application Tier
AKA the logic tier or middle tier. This is the heart of the application, data that is collected in the presentation tier is processed, sometimes using other data from the data tier. This tier can also add, delete or modify data in the data tier. 
* typically developed using Python, Java, Perl, PHP or Ruby and communicates with the data tier by using API calls. 

### Data Tier
AKA the database tier, data access tier or back-end. This is where the information processed by the application is stored and managed. 

## OWASP Top 10 Overview
* OWASP = Open Web Application Security Project
* OWASP top 10 is the most critical Web app security risks
* Widely used in compliance and regulatory security standards

### OWASP Top 10
* A1 - Injection
* A2 - Broken Authentication and Session Management
* A3 - Cross-Site Scripting (XSS)
* A4 - Insecure Direct Object Reference
* A5 - Security Misconfiguration
* A6 - Sensitive Data Exposure
* A7 - Missing Function Level Access Control
* A8 - Cross-Site Request Forgery
* A9 - Using Known Vulnerable Components
* A10 - Unvalidated Redirects and Forwards

## General Understanding of the 10 OWASP vulnerabilities
### A1 - Injection
Injection attacks occur when an attacker exploits code that hasn't been sanitized sufficiently. Examples include:
* SQL Injection
* XSS
* OS Command Injection

### A2 - Broken Authentication and Session Management
Broken Authentication is usually caused by poorly implemented authentication and session management functions. Broken authentication attacks are used to take over accounts giving the attacker the same privileges at the attacked users. Examples of broken authentication are:
* Compromised passwords
* Compromised keys or session tokens
* Compromised user account information
* Other user information that can help verify the identity of the attacker
Bad credentials, unprotected credentials, exposed session IDs and unencrypted connections make the user more at risk. 

### A3 - Cross-Site Scripting (XSS)
XSS attacks are a type of injection. Attackers inject malicious scripts into trusted websites. XSS attacks occur when an attacker uses a web application to send malicious code to a different user.

### Reflective XSS
Reflected Cross-Site scripting is when an application receives data in an HTTP request and uses that data for a response. For example:
> www.website.com/welcome?name=Emma
> Web application responds: Hello Emma!
This is dangerous if there aren't protections in place such as sanitization of the input, attackers can put script in the URL or whatever search bar or input that the application is using to get that data and it will echo in the response and run.

### Stored XSS
Stored Cross-Site scripting happens when an application receives data, stores it on the server and reflects it back whenever any user accesses the affected webpage. For example, in the case of this level, a social media page without proper protections allows someone to post malicious script that gets executed anytime anyone visits that users page. 

### A4 - Insecure Direct Object Reference (IDOR)
Insecure Direct Object References happen when an application provides direct access to objects based on user-supplied input. As a result of this vulnerability attackers Cana access resources in the system directly. 

### A5 - Security Misconfiguration
Improper configuration of security settings, permissions, and controls that can lead to vulnerabilities and unauthorized access. 

### A6 - Sensitive Data Exposure
This is when information like Credit Cards, PII, Health Records, etc. are exposed. 

### A7 - Missing Function Level Access Control
Access Control makes sure that users can't act outside of their permissions. See POLP. Failures in this realm can lead to people being able to act at a higher level and access unauthorized information, and disclose, delete or edit that data. 

### A8 - Cross-Site Request Forgery
Cross-Site Request Forgery (CSRF) is an attack that forces an end user to execute unwanted actions on a web application in which they’re currently authenticated. With a little help of social engineering (such as sending a link via email or chat), an attacker may trick the users of a web application into executing actions of the attacker’s choosing. If the victim is a normal user, a successful CSRF attack can force the user to perform state changing requests like transferring funds, changing their email address, and so forth. If the victim is an administrative account, CSRF can compromise the entire web application.

### A9 - Using Known Vulnerable Components
Vulnerable Components are issues that are known issues. Keep things updated!

### A10 - Unvalidated Redirects and Forwards
Unvalidated redirects and forwards are possible when a web application accepts untrusted input that could cause the web application to redirect the request to a URL contained within untrusted input. By modifying untrusted URL input to a malicious site, an attacker may successfully launch a phishing scam and steal user credentials.

## JavaScript Overview
* Javascript allows for interactivity in browsers
* * Text, images, tables, frames
* Initially a client-side scripting language
* * Create Dynamic Web Content in the browser
* Improves appearance - graphics and feedback
* Site Navigation
* Performs calculations
* Validation of input
### How does it work?
* Embedded within HTML page
* Executes on client (fast, no connection needed once loaded)
* Programming statements combined with HTML tags
* Interpreted (not compiled)

## JavaScript Statements
```
<html>
<head><title>My Page</title></head>
<body>
<script language="JavaScript">

document.write('This is my first Javascript Page');

</script>
</body>
</html>
```

```
<html>
<head><title>My Page</title></head>
<body>
<script language="JavaScript">

#HTML written inside Javascript
document.write('<h1>This is my first Javascript Page</h1>';

</script>
</body>
</html>
```

```
<html>
<head><title>My Page</title></head>
<body>
<p>
<a href="myfile.html">My Page</a>
<br />
<a href="myfile.html" on Mouseover="window.alert('Hello');">
My Page</A>
</p>
</body>
</html>
```

```
<script language="Javascript">
window.prompt('Enter your name:','');
</script>
```

```
<form>
<input type="button" Value="Press"
  onClick = "window.alert('Hello');">
</form>
```

## JavaScript Alert and OnError
### Alert Box
Used if you want to make sure info comes through to the user
* alert box pops up, the user will have to click "OK"
* Syntax: ```window.alert('sometext');```
* Also: ```alert('I am an alert box!);```

### OnError
Allows you to execute Javascript if an error occurs when loading an image.     
```     
<img src="image.gif" onerror="myFunction()">      
```     
```      
<img src="NoFile.gif onerror=alert('VulnerabletoXSS')>      
````

## PHP Overview
PHP is a server-side scripting language.
* PHP code can be embedded into HTML code
* PHP can also be used with web template systems, web content management systems and web frameworks. 
* PHP code is processed by a PHP interpreter implemented as a module in the web server. 
* Config file: php.ini
* .php file extension by defaults for the pages the server determines are handled by PHP.       

### Anatomy of a PHP page
```
<!-- non-PHP content goes here -->
<?php
  $foo = 'Hello world!';
?>
<h1><?php echo $foo ?></h1>
<!-- content continues (doesn't have to be HTML) -->
```
* PHP Tag Delimiters: Anything inside will be processed as PHP code before the page is returned -> <?php echo 'foo';?>

### PHP Syntax
* Statements separated by semicolons
* Whitespace ignored
* /* C-style comment */
* // C++ style comment 
* "#" Shell-style comment

## PHP Variables
* $var = 'value';
* Must start with letter or underscore (Can have letters, numbers or underscores)
* No need to declare before use
* Loosely typed 
* Variable-named variables are possible: 
> * * $$var = 42; 
> * * echo $value;
> * *    42
* Strings in double quotes are evaluated for escaped characters, variables
> * * <?php $var = "World"; ?>
> * * echo "Hello $var";
> * *        Hello World
* Strings in single quotes are interpreted literally
> * * echo 'Hello $var'
> * *       Hello $var
### Dangerous Operators
> * Backticks
> * * executes content on command line
> * * * $listing = 'ls -la' (pretend those are backticks, markdown will make it a code block if I put actual backticks)

## PHP Function (general overview)
PHP functions are named blocks of code that perform specific tasks. There are built in functions and user-defined functions (like Python). 
> function sum($a, $b){
>      return $a+$b; 
> }

> 
## PHP $_GET and $_POST
### PHP $_GET
> Key-value pairs passed along the query string
``` 
http://example.com/index.php?id=42
echo $_GET['id']; //42
````
* $_GET['parameter]' is the string sent in the GET request 
### PHP $_POST 
> Key-value pairs passed along via POST
```
<form method="post" action="index.php">
      <input type="text" name="color" id="color" />
      <input type="submit" />
</form>
<?php echo $_POST['color']; ?>
```
> $_REQUEST - All key-value pairs that were sent this request

## Web Shell Definition
Web shells are malicious script used by an attacker to escalate privileges and maintain persistent access on a compromised web application.

### To upload the shell
Attackers use common vulnerabilities
* SQL Injection
* Remote file inclusion (RFI)
* FTP
* XSS with social engineering in order to upload the malicious script

## Web Shell - Reasons attackers use
* Persistent Remote Access
* * The Webshell allows repeated access without having to build listeners/conections
* * Attackers can password-protect and patch vulnerabilities so others can't access
* Privilege Escalation
* * Can run commands as a web server user
* * Can attempt local privilege excalation
* Pivot and Launch
* Botnet "zombie"

## PHP and Webshells
PHP is the most popular web programming language for web shells. 
* PHP has functions:
* * system() - accepts command as parameter, runs, and returns result
```
<?php
system("ls -la");
?>
```
* * exec() - accepts command as parameter, runs but doesn't return result
* <?php system($_GET['cmd'];?> 
* * Pretty effective web shell

## SQL Overview
### Basics
* Structured Query Language
* Standard query language for relational databases

### How is it used / What can we do with it
* Major DBMS's come with client tools that allow db managers and users to write SQL queries and send them to the database. 
* Can be used from command line
* SQL has 4 major components
* 1. DQL (Data Query Language): used to retrieve data from db
* 2. DML (Data Manipulation Language): Used to modify the data in a db (inserting, updating, deleting)
* 3. DDL (Data Definition Language): Used to design tables and other database objects.
* 4. DCL (Data Control Language): Used to control access to the data

## 4 Basic Database Operations (CRUD)
### CRUD
**C** - Create (Insert)       
**R** - Read (Select)      
**U** - Update
**D** - Delete
     
## SQL Statements General Syntax
### INSERT
> Allows Data to be inserted into Database
> Three basic components
> * Table
> * Column(s)
> * Values
> Syntax: INSERT INTO table(column(s)) VALUES (value(s))
> * i.e: INSERT INTO Students (StudentName, LastName, StudentID, Address, City, State) VALUES ('Emma', 'Sullivan', '126839102', '123 Nunya rd', 'Burlington', 'VT');
> * Columns and values must be same order

### SELECT
> Selects Data from Database.      
> Syntax: SELECT column(s) FROM table WHERE condition
> * i.e: SELECT * FROM Students WHERE City='Burlington'; 
> * * "*" means all columns from table

### WHERE
> Added to filter results
> Uses conditional Operators
> * =, >, <, >=, <=, !=(<>)
> * between x AND y
> * IN (list)
> * LIKE '%string' ("%" is a wild-card
> * IS NULL
> * NOT {BETWEEN/IN/LIKE/NULL}

### AND & OR
> * Multiple WHERE conditions are linked by AND/OR
> * AND - All conditions True
> * OR - At least one condition true
> * Group with ()

### UPDATE
> Changes to Rows of Data in Table.     
> 3 Basic Parts:
> 1. Table Name
> 2. Column Name
> 3. Value to Update
> * Can update 1+ columns
> * Can include where Clause
> Syntax: UPDATE table SET column = value WHERE column = value
> * i.e: UPDATE Students SET StudentID = '1267777' WHERE StudentName = 'Emma'

### DELETE
> Removes Data.   
> One required part: table name (you can delete all data in table or just what you want)
> Can use WHERE to filter
> Syntax: DELETE FROM table WHERE column = value
> * i.e: DELETE FROM Students WHERE StudentID IS NULL;

## PHP and MySQL connection
* PHP-MySQL extension needs to be installed
* PHP is a database client
* * Must log into the database - so need credentials and privileges
* * Performs a SQL query
* * * SELECT - retrieve data to put in webpage
* * * UPDATE - alter records in the database
* * * DELETE
* mysqli() is a class of functions that allows PHP to interact with the database
* * new mysqli(server,user_name,password,database); -- to open a new connection
* mysqli->query(query syntax) is the function to send a query

## PHP and MySQL Variables
* Queries built with PHP scripts can include user provided variables.
* $zip=$_POST[‘zipcode’];
* e.g.: mysqli->query(SELECT * from customers where cust_zip=$zip);

## SQL Injection Basics
* User can input something other than what they are supposed to when inputing a user variable. 
* i.e (From Champlain college canvas)         
<img width="743" alt="Screenshot 2025-04-23 at 11 29 24 PM" src="https://github.com/user-attachments/assets/44eaeeb0-f13a-4543-8137-ba6a5e0767c4" />


## Prepared Statements Definition
Prepared statements make sure than an attacker is not able to change the intent of the query even if SQL injection is attempted.
* Parameterized quieres force the developer to:
* * Define all SQL code first
* * pass each parameter to the query later
* Using prepared statements with variable binding is the best defense against SQL injection attacks. 
* Without a prepared statement the **complete** SQL query is sent to the server.
* * $cname=$_POST[‘cname’]
* * SELECT * from cats where name=‘$cname’
* Prepared statements define the query **first** and then sends parameters
* * SELECT * from cats where name=? is sent to server
* * Server than waits for the value of ? – which can be defined as a string, integer, etc.

## Prepared Statements - General Steps
The prepared statement execution has two stages:
### Prepare Stage
1. In the prepare state a statement template is sent to the database server. 
2. The server performs a syntax check and initializes server internal resources for later. 
* Uses the mysqli -> prepare function
* * $stmt=$mysqli->prepare(“SELECT birth from cats where name =?”);

### Execute Stage
BIND PARAMETERS:
> 1. In the execute stage the client binds parameter values and send them to server. 
> 2. Server creates a statement from the template and then **binds values** to execute it using the initialized internal resources. 
> * * $stmt->bind_param(‘s’,$cname);
> * * In this case – the ? becomes $cname (taken from the form POST)
and must be interpreted as a string

EXECUTE:      
> To run the query use the execute function: $stmt->execute();

### Results
> * By default, non-prepared statements return results as strings.
> * Results from prepared statements must be retrieved by binding output
variables
> * * Output variables must be bound after statement execution.
> * * One variable must be bound for every column of the statements
result set.

<img width="715" alt="Screenshot 2025-04-23 at 11 22 15 PM" src="https://github.com/user-attachments/assets/0b2c4349-3015-440a-951a-e4c00931cdca" />

