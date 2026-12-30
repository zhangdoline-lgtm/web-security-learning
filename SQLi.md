# SQLi: Structured Query Language Injection
It is SQL vulnerability that allows an attacker to manipulate how a website communicates with its database.
Website will think that it's normal search, but it's code the attacker send.

## 2. Where it's happen?
- Search box
- Login form (username / password)
- Filter like ?category=Accessories
- URL parameters

## 3. Normal vs Attack

Normal request:
GET /filter?category=Accessories

Attack request:
GET /filter?category=Accessories' OR 1=1 --

What happen:
- The ' : break the query
- OR 1=1 : be always true, so database show everything
- The -- : comment out the rest of the query

## 4. What attacker will do with it?
- See data that are not suppose see
- Bypass login without password
- Steal usernames and passwords
- Delete or change data for database

## 5. How I test it for Lab (PortSwigger)
1. Turn on Burp Intercept
2. Go to the filter / search for the lab website
3. Send the request to Repeater or edit am for Intercept
4. Change category= to category=' OR 1=1 --
5. Click Forward / Send
6. Check if the website show extra data or error change

Note: I only test this for learning lab, not for real websites.

## 6. How to prevent / fix it?
- Use Prepared Statements / Parameterized Queries
- Never join user input directly inside SQL query
- Validate and clean all inputs
- Give database user small permission only
- Show generic error message, no show database error to user

## 7. Portswigger labs 
-Lab 1: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data
In this lab the website has hidden some data so the main goal is to retrieve all those hidden data.
I used burp suite to capture m requests and reedit their query to category=Gift' OR '1'='1.
This payload cause the database or website to display all hiddnen data
Gift'  = ' it closes the strings
OR 1=1 =   since this condition is true it causes the database to trust eery input
--    =    its a comment which remove all restrictions

-Lab 2:SQL injection vulnerability allowing login bypass
The main purpose of this lab is to login as a user (administrator) without knowings the password
Specifically, for tis lab i didnt use burp, from my browser I typed *administrator'--* buh I  I also tried with burp anyways.
 administrator = Identifies a valid username in the database.
' =  Closes the username string in the SQL query.
-- = Starts an SQL comment, causing the remaining part of the query to be ignored (depending on the database syntax)
This vulnerability can be very dangerous because an attacker may bypass an application's authentication mechanism and gain access to another user's account without knowing their password.

-Lab 3:SQL injection attack, querying the database type and version on Oracle


## 8. My lesson for today
SQLi is not magic. It happens because website trust user input too much. If developer check input well and use prepared statements, SQLi will fail. 

I have solved most of the labs in portswigger relating to SQLi and hoping to use such skills in real bug bounty and pen tesing.
# NB: Ya can use burp in kali since it's has it preinstall. Buh I'm using the community edition offered by portswigger. 



