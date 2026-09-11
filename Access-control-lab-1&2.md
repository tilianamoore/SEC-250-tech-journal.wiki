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
  
### Question Two
When you blocked your neighbor's web access with the firewall, it was very secure… but they couldn't access your website at all. In a real business, you need to balance security with legitimate access. Describe one scenario where you might need to allow access through a firewall while still maintaining security.
    
### Question Three
Imagine you accidentally gave a user "Full Control" permissions instead of "Read Only" on a folder containing sensitive company financial data. What could go wrong? What would be the potential consequences?  
  
### Question Four
You created user accounts with "simple passwords for sharing purposes" in this lab. Why would this be a terrible idea in a real production environment? What should you do instead?  
  
### Question Five
Think about a website or online service you use regularly. Identify at least TWO types of access control that service probably uses to protect your data. Be specific.  
## Part Two Written 
### Deliverable One
### Question One
What does "Inbound connections" show for each profile (Domain, Private, Public)? What is the default behavior… block or allow?
  
### Question Two
Why might this default make sense from a security perspective?  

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
### Question Two
What activity shows up in Event Viewer but NOT in IIS logs?
### Question Three
Which neighbor's blocked web attempts appear in your logs? Why?
### Question Four
If you saw 50 Event ID 4625 entries in 2 minutes, what would that indicate?
### Question Five
How many failed login attempts before you'd investigate?
