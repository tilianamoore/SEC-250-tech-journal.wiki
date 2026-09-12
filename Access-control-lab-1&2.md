# Screenshot Submissions  
## Part One Screenshots  
### Deliverable One  
     
<img width="310" height="39" alt="Screenshot 2026-09-09 095023" src="https://github.com/user-attachments/assets/52cfee47-a474-445d-b7e9-054a5262c7fa" /> 
 
<img width="212" height="39" alt="Screenshot 2026-09-09 095041" src="https://github.com/user-attachments/assets/24f4e6a6-6be1-419e-b48d-ef62a8ce5d40" />  

### Deliverable Two:
<img width="750" height="499" alt="Screenshot 2026-09-09 110337" src="https://github.com/user-attachments/assets/da51e7a5-6683-45f8-a68e-a8df5371625f" />

### Deliverable Three

<img width="673" height="426" alt="Screenshot 2026-09-10 075334" src="https://github.com/user-attachments/assets/e3cd6d87-0ddf-4d9d-913c-83829cd48903" />  

neighbor one being denied access to save there work, it let them edit but it wouldn't let them save their edits.  
<img width="198" height="159" alt="Screenshot 2026-09-10 075537" src="https://github.com/user-attachments/assets/ed146bf7-d75c-41b8-876c-9723dc757f71" />   
 
neighbor 2 was able to edit and save the file adding the stuff after the word.  
## Part two Screenshots
### Deliverable Two
<img width="594" height="73" alt="Screenshot 2026-09-10 082557" src="https://github.com/user-attachments/assets/e6801331-a8dc-42ec-b91d-3873bea59646" />

### Deliverable Three  
<img width="613" height="375" alt="Screenshot 2026-09-11 085105" src="https://github.com/user-attachments/assets/6c4d1d9f-eab2-4361-bc76-9b326eff90b8" />

  
### Deliverable Four
<img width="774" height="366" alt="Screenshot 2026-09-11 085208" src="https://github.com/user-attachments/assets/5db941d5-76f2-480a-95ad-268588ddd210" />

# Written Submissions
## Part One Written
### Deliverable Four
### Question One
Why is it important to have multiple layers of access instead of relying on just one? Give a specific example from the lab.    
  
Its important to have multiple levels of access control to control who has access to a given system for example the cyber test folder permissions granted to my partners where different.  my first partner had read write access to the file and my second partner only had read access.  By implementing these controls it prevented partner two from editing the important file well partner one who was supposed to be able to was able to do so.  in another level we used RDP restrictions and IP blocks to prevent the two partners from gaining access with one partner being blocked using the IP and the other not being blocked in this way.  

### Question Two
When you blocked your neighbor's web access with the firewall, it was very secure… but they couldn't access your website at all. In a real business, you need to balance security with legitimate access. Describe one scenario where you might need to allow access through a firewall while still maintaining security.  
  
If the page had important information but we still didn't want to grant public list we could implement a block for all IPs and create an allow list so that the people who needed the information would be given access. another way to add just a little bit of a more secure connection would be by implementing HTTPS which is more secure and doesn't work using as a basis plaintext.  

### Question Three

Imagine you accidentally gave a user "Full Control" permissions instead of "Read Only" on a folder containing sensitive company financial data. What could go wrong? What would be the potential consequences?  
  
There are a number of potential issues with this. First being that they now have access to the company's finance and are able to edit everything within that folder, if they delete or add anything to it it could lead to massive issues down the road.  second is that they can steal that information and sell it. third they just don't need and shouldn't have that level off access. 

### Question Four

You created user accounts with "simple passwords for sharing purposes" in this lab. Why would this be a terrible idea in a real production environment? What should you do instead?  
  
This would allow any attackers easy access and they could crack the password for RDP far more easily as well as a few other points of compromise using the accounts credentials.  These accounts should have minimal control and strong passwords on a rotating basis.  

### Question Five

Think about a website or online service you use regularly. Identify at least TWO types of access control that service probably uses to protect your data. Be specific.  
  
I frequently use the steam store and launcher on my laptop to run and purchase games and my card is stored on the store so as far as end user logon goes I know multi factor authentication is implemented as an account security feature.  I'd also expect that my financial data like my purchase history and card information is only accessible by a few people in the finance department and maybe purchase history is accessible to the help team if something goes wrong with a purchase.  I'd say either RBAC or ABAC are the primary protections for my financial data. I'd also expect this data to require an encryption key to be accessed.   

## Part Two Written 
### Deliverable One
### Question One
What does "Inbound connections" show for each profile (Domain, Private, Public)? What is the default behavior… block or allow?
  
the default behavior for inbound connections in all three is that any connections not matching any of the rules are blocked. 
### Question Two  
Why might this default make sense from a security perspective?  
  
allowing any connections that don't meet any of the rules configured to allow them could potentially allow attackers easy access to a system. it just creates vulnerabilities all around.  
### Deliverable Five
the attack began on 9/10/26 11:18 with two failed RDP logons followed by two successful logons.  then from another address six failed attempts where made to gain access remotely before finally succeeding three times. after this they attempted to gain access to a webpage failing twice and succeeding twice they also succeeded twice.
| Time |source IP | Action | Result | Log | Notes |
| --- | --- | --- | --- | --- | --- |
| 9/10/26 11:18 AM | 127.0.0.1 | logon | failure | event viewer | ID:4625 |
| 9/10/26 11:18 AM | 127.0.0.1 | logon | failure | event viewer | ID:4625 |
| 9/10/26 11:19 AM | 127.0.0.1 | logon | success | event viewer | ID:4625 |
| 9/10/26 11:19 AM | 127.0.0.1 | logon | success | event viewer | ID:4625 |
| 9/10/26 11:36 AM | 10.0.17.15 | logon | failure | event viewer | ID:4625 |
| 9/10/26 11:36 AM | 10.0.17.15 | logon | failure | event viewer | ID:4625 |
| 9/10/26 11:36 AM | 10.0.17.15 | logon | failure | event viewer | ID:4625 |
| 9/10/26 11:36 AM | 10.0.17.15 | logon | failure | event viewer | ID:4625 |
| 9/10/26 11:36 AM | 10.0.17.15 | logon | failure | event viewer | ID:4625 |
| 9/10/26 11:37 AM | 10.0.17.15 | logon | failure | event viewer | ID:4625 |
| 9/10/26 11:37 AM | 10.0.17.15 | logon | success | event viewer | ID:4624 |
| 9/10/26 11:37 AM | 10.0.17.15 | logon | success | event viewer | ID:4624 |
| 9/10/26 11:37 AM | 10.0.17.15 | logon | success | event viewer | ID:4624 |
| 9/10/26 3:36 PM | 10.17.0.15 | HTTP GET web1.html | IIS log | status code 200 |
| 9/10/26 3:36 PM | 10.17.0.15 | HTTP GET web1.html | IIS log | status code 404 |
| 9/10/26 3:38 PM | 10.17.0.15 | HTTP GET web1.html | IIS log | status code 200 |
| 9/10/26 3:38 PM | 10.17.0.15 | HTTP GET web1.html | IIS log | status code 404 |

### Deliverable Six
### Question One
What activity shows up in IIS logs but NOT in Event Viewer?  
   
the attempts to access the webpage showed up in the IIS logs but not in the event viewer.  

### Question Two
What activity shows up in Event Viewer but NOT in IIS logs?  
  
attempted RPD logins and other system information shows up in event viewer but not in the IIS logs.  
### Question Three
Which neighbor's blocked web attempts appear in your logs? Why?  
  
neighbor two appears in my logs because I specifically restricted access from their IP address.  
### Question Four
If you saw 50 Event ID 4625 entries in 2 minutes, what would that indicate?  
  
It would likely indicate a brute force attack or a similar issue.  
### Question Five
How many failed login attempts before you'd investigate?  
  
I would say that two is where I would start investigating.
