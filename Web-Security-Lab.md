# SEC250 Gruyere Class Activty
# Challenge 1 file upload XSS  
## Screenshot of link for file  
  
<img width="682" height="47" alt="Screenshot_20260920_002252" src="https://github.com/user-attachments/assets/36e4c739-6768-4a27-995c-d40c495a44eb" />   
  
## Screenshot of pop up alert  
  
<img width="682" height="235" alt="Screenshot_20260920_002345" src="https://github.com/user-attachments/assets/46f747f7-c9f5-4f3b-8d1e-b1c1a381c821" />  
  
## Reflection questions  
Which OWASP Top 10 category (or categories) does this fit into? ([owasp.org/Top10](https://top10.owasp.org/2025/))  
A05:2025 Injection both fit XSS in this case as the attack is being used to bypass restrictions that should prevent the users account information from appearing on a secure website.  
What kind of impact could this vulnerability have?                               It can allow any attackers to access the data of the user including the session ID and the account name it also allows them to gain.                                                                                                                                                                          How would you fix this vulnerability?                                                                     Using either a safer API or separating the data from the commands.  Using escape syntax where possible and server side input verification can also help limit the attack surface though it doesn't work in all cases.  
# Challenge 2 Reflected XSS   
## Screenshot of does nottexist  
<img width="682" height="38" alt="Screenshot_20260920_002508" src="https://github.com/user-attachments/assets/936a98b5-93da-4df0-9cb8-9251e05ac0fb" />  

## Screenshot of pop up
<img width="682" height="235" alt="Screenshot_20260920_002428" src="https://github.com/user-attachments/assets/56da5889-f2ae-43b6-896b-dd3f2ea8e6f0" />  

## Reflection questions 
Which OWASP Top 10 category (or categories) does this fit into? ([owasp.org/Top10](https://top10.owasp.org/2025/))  
A05:2025 injection via the URL running a script.    
  

What kind of impact could this vulnerability have?                                               
It allows an attacker to run a script or create a popup by editing the URL to run it.  This could lead to anything from credential theft to running code that could upload malware onto a system.  Overall its uses can be varied but it's a massive security vulnerability.  
  

How would you fix this vulnerability?  
The best way to prevent this is simply to not click unknown or suspicious links. It is also possible to use a WAF to block abnormal requests on a website.    

# Challenge 3 stored XSS 
## Screenshot of pop up
<img width="573" height="199" alt="Screenshot_20260920_002558" src="https://github.com/user-attachments/assets/0f0801fd-6a80-4e41-b060-8c2909a5e3ee" />

## Reflection questions  
Which OWASP Top 10 category (or categories) does this fit into? ([owasp.org/Top10](https://top10.owasp.org/2025/))  
A05:2025 injection via hovering over text attached to code which creates an alert displaying the session ID and author in this case.    
  
What kind of impact could this vulnerability have?  
It could run processes and create popups simply by hovering over a link.  This could compromise a system simply by dragging the mouse over the text.  If this was in a comments segment it could easily compromise a few devices if proper precautions aren't taken in the website.   
How would you fix this vulnerability?  
Utilizing proper input validation to only allow trusted user inputs.  Escaping special characters so the user can't run raw html through the input. These are two methods that can be used to help prevent stored XSS.  
  
# Challenge 4 elevation of privilege 
## Is-admin source code appearance screenshot  
<img width="342" height="440" alt="Screenshot_20260920_002638" src="https://github.com/user-attachments/assets/3234a353-c190-418a-8404-de92de2cff3b" />
## Admin elevated home page screenshot of manage server option  
<img width="672" height="129" alt="Screenshot_20260920_002716" src="https://github.com/user-attachments/assets/26b920d8-d30e-4ec8-8e0a-5893f0359cef" />

## Reflection questions
Which OWASP Top 10 category (or categories) does this fit into? ([owasp.org/Top10](https://top10.owasp.org/2025/))   
A01:2025 - broken access control as privilege escalation falls under this because it utilizes weaknesses in access control to gain elevated levels of access to a webpage.     

What kind of impact could this vulnerability have?  

This vulnerability can as shown here be utilized to lift the level of access someone has on an account allowing them to perform actions or gain access they shouldn't have with their standard permissions level.  

How would you fix this vulnerability?  

Use the  PLP, reduce the minimum number of high access accounts to only those required.  Using timed credentials to prevent the use of the same instance over and over again through the privileged account.  In this case maybe hiding the admin variable better in the source code would help reduce the risk.  Also making the code base less accessible would help prevent this.  

# Challenge 5: Cross-Site Script Inclusion  
## Screenshot of private snippet  
  
<img width="719" height="30" alt="Screenshot_20260920_002829" src="https://github.com/user-attachments/assets/a6d8e6fb-1c51-447f-abfd-ed95282ce305" />

## Reflection questions
Which OWASP Top 10 category (or categories) does this fit into? ([owasp.org/Top10](https://top10.owasp.org/2025/))
A01:2025 - broken access control as this uses the fact that the site gives out the information without checking who is requesting it. 

 
What kind of impact could this vulnerability have?
It could expose important private information well leaving little if any trace as it uses totally legitimate pathways in the site's code.  


How would you fix this vulnerability?  
In this case implementing proper checks on who is trying to access this private data and allowing only people who should have access to the data.  

# Challenge 6: Path Traversal (Information Disclosure)  
## Screenshot of secret.txt   
  
<img width="678" height="82" alt="Screenshot_20260920_002905" src="https://github.com/user-attachments/assets/d5a79176-a21d-49ea-bd0f-20173c9cd59a" />

## Reflection questions
Which OWASP Top 10 category (or categories) does this fit into? ([owasp.org/Top10](https://top10.owasp.org/2025/))  
It falls under A01:2025 - broken access control as it utilizes the way a site transfers data to use a request with a piece of code that pulls from a file above to give out its contents.   
What kind of impact could this vulnerability have?  
It could use the path traversal  to dig further around and find other hidden or important files with personal or website based confidential information.  
How would you fix this vulnerability?  
By matching user input against a whitelist before processing to ensure no variables or commands from being registered as valid input.   Also keeping all input in the right directory is the way to do it.  

# Challenge 7: Configuration / Information Disclosure

## Screenshots of code
<img width="678" height="601" alt="Screenshot_20260920_003012" src="https://github.com/user-attachments/assets/c9abda3a-e824-4b6e-a07b-f06cab95dbdf" />


## Reflection questions  
Which OWASP Top 10 category (or categories) does this fit into? ([owasp.org/Top10](https://top10.owasp.org/2025/))  
A02:2025 - security misconfiguration  as this is sensitive information containing technical details that should not be available to most people.   

 
What kind of impact could this vulnerability have?  
It gives out the login information of all the users meaning once they have it they can access all accounts in the dump.   

 
How would you fix this vulnerability?  
Simply keep it separate from the main directories of the site and put proper access controls on it to ensure only those who should see it do see it.  
# Challenge 8: Code Execution (Template Injection)  
## Database printout in private snippet
<img width="678" height="195" alt="Screenshot_20260920_003148" src="https://github.com/user-attachments/assets/c3e32af7-2a3a-48e4-afb3-73a754f51f6a" />

## Reflection questions  
Which OWASP Top 10 category (or categories) does this fit into? ([owasp.org/Top10](https://top10.owasp.org/2025/))  
A05:2025 injection as it uses injection of code to pull the data base into the private snippet box.


 
What kind of impact could this vulnerability have?  
It allows for massive amounts of data to be stolen with no effort and a very short piece of code meaning it compromises the entire database.  
How would you fix this vulnerability?  
Treating user input as data rather than executable code is the most important piece of preventing template injection.






# Challenge 9: Denial of Service (Quit the Server)  
## Screenshots of the quit server option and the page that follows  
 
<img width="678" height="598" alt="Screenshot_20260920_003241" src="https://github.com/user-attachments/assets/d2ac4304-8553-4dee-8f36-da6ebb7e973d" />  



## Reflection questions  
Which OWASP Top 10 category (or categories) does this fit into? ([owasp.org/Top10](https://top10.owasp.org/2025/))  
A010:2025 mishandling of exceptional conditions.   

 
What kind of impact could this vulnerability have?  
It could allow an attacker to shut down/overload the server to force users to log back in for some reason.  

 
How would you fix this vulnerability?  
Restricting the number of requests a single IP address can make per set amount of time.   
  
# Final reflection on activity  
Which of these ten bugs could a teammate have caught just by reviewing the code, before the app ever shipped?  
    
XSS, XSSI, path traversal, DOS, and configuration / information disclosure, should have all been tested and found in the codebase as weaknesses and the XSS stuff should have already been dealt with as default best practice.  
Which ones would only ever show up by actually running and attacking the app?  
  
code execution and privilege elevation would be hard to spot in  the code base.  
If you could only add one fix to Gruyere's codebase to wipe out the most bugs at once, what would it be, and why?  
  
It would be to treat user input as data rather than executable code and prevent execution through those methods that used it as there were several XSS attacks that used the weakness in the input to exploit the site.  
  
# Citations:  
How privilege escalation works and 6 ways to prevent it. Exabeam. (2025, July 17). https://www.exabeam.com/explainers/insider-threats/how-privilege-escalation-works-and-6-ways-to-prevent-it/  
Reflected XSS: How to prevent a non-persistent attack: Imperva. Learning Center. (2023, December 20). https://www.imperva.com/learn/application-security/reflected-xss-attacks/  
Web Security Academy. What is cross-site scripting (XSS) and how to prevent it? | Web Security Academy. (n.d.). https://portswigger.net/web-security/cross-site-scripting#reflected-cross-site-scripting  
Web Security Academy. What is path traversal, and how to prevent it? | Web Security Academy. (n.d.). https://portswigger.net/web-security/file-path-traversal