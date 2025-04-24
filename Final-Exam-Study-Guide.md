# Introduction
This is the study guide for my SEC-260 final, spring of 2025. 

***
## Web Application Tiers
## OWASP Top 10 Overview
## General Understanding of the 10 OWASP vulnerabilities
## JavaScript Overview
## JavaScript Statements
## JavaScript Alert and OnError
## PHP Overview
## PHP Variables
## PHP Function (general overview)
## PHP $_GET and $_POST
## Web Shell Definition
## Web Shell - Reasons attackers use
## SQL Overview
## 4 Basic Database Operations (CRUD)
## SQL Statements General Syntax
## PHP and MySQL connection
## PHP and MySQL Variables
## SQL Injection Basics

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

