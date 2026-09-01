Question 1 answer: Apache version 2.4.49 is listed in the job listing.  
<img width="1163" height="616" alt="Screenshot 2026-08-31 104906" src="https://github.com/user-attachments/assets/19031996-c483-4764-ba0e-4c59621ec6d4" />
   
Question 2 answer part one: [CVE-2021-41773](https://nvd.nist.gov/vuln/detail/cve-2021-41773)  Is associated with issues in path traversal vulnerabilities on this apache version.  
<img width="358" height="66" alt="Screenshot 2026-08-31 104958" src="https://github.com/user-attachments/assets/a32c9558-db25-430a-9dac-a7fc134de85c" />

Question 2 answer part two: [path traversal is](https://owasp.org/www-community/attacks/Path_Traversal) a type of attack that works by changing variables with file references.  
Question 3 answer: t1190 is the mitre ID for exploit public facing  applications. 
<img width="288" height="432" alt="Screenshot 2026-08-31 104214" src="https://github.com/user-attachments/assets/fc25c534-43e1-4029-a290-734f393a2ac8" />
 
Question 4 answer part one:    
21 is running ftp  
22 is running ssh  
80 is running http  
139 is running samba  
443 is running apache  
445 is running samba  
3306 is running mysql  
8080 is running http
  
<img width="535" height="562" alt="Screenshot 2026-08-31 105503" src="https://github.com/user-attachments/assets/0f4ea20d-5d31-4f86-abb1-23e171907eef" />
  
Question 4 answer part two: ssh or secure shell can run remote sessions.  
Question 5 answer: credentials are first letter of name plus last name except for the   admin account.  
<img width="486" height="321" alt="Screenshot 2026-08-31 100203" src="https://github.com/user-attachments/assets/2b59d194-129e-4732-b1af-25dc02a9482f" />

Question 6 answer Cqrwt-Lxuunlc-Yajlcrlju-Knbc-Proc or Think-Collect-Practical-Best-Gift    
<img width="460" height="595" alt="Screenshot 2026-08-31 105714" src="https://github.com/user-attachments/assets/3a834199-dcab-4083-aad7-1992b9f2a5e6" />
 
Question 7 answer:  I found restricted_bin which held a few simple terminal commands     
<img width="535" height="562" alt="Screenshot 2026-08-31 105503" src="https://github.com/user-attachments/assets/33ff5604-c551-4d26-b727-fcce00f8ba14" />
  
<img width="249" height="161" alt="Screenshot 2026-08-31 111021" src="https://github.com/user-attachments/assets/a6e8d06b-76ae-42f9-9885-3e112d90fb6b" />
  
Reflection  
1. Describe the complete attack path you took from initial reconnaissance to gaining SSH access. What were the critical steps?  
During the initial reconnaissance phase information about the server employee contacts and names were discovered using OSINT  techniques.  Once the employee information was obtained the Github page was scraped for usernames. The usernames followed the pattern of first initial last name.  Using an anonymous tipoff containing a potential password to an unknown account it was possible to gain access to the security analysts account.  Using the account it was possible to access a restricted bin containing some information.  
2. If you were TechNova's security team, at which stage do you think you could have detected this attack? How?  
The stage at which an attack of this form would likely be detected was when ssh was used to login to the apache server with the analyst's name.  It should have been logged as coming from an external address and reviewed accordingly.  It's also possible that nmap probing would be flagged.  
3. Rate the severity of the Apache 2.4.49 vulnerability on a scale of 1-10. Justify your rating using CVSS scores and business context.  
The 2.4.49 vulnerability should be rated between 6-8 as it allows variables with references to be manipulated to the attackers ends.  [CVE-2021-41773](https://nvd.nist.gov/vuln/detail/cve-2021-41773) has received a score of CVSS 7.5.  
4. After reading the risk acceptance form, explain WHY TechNova chose to  keep the vulnerable server running instead of patching immediately.  
They decided to keep it as it was for compatibility testing and three years later it was still in the same shape. They have utilized the argument that it works so why fix it. 
5. Do you agree or disagree with TechNova's decision? Support your answer with specific reasoning about business vs. security trade-offs.   
Using outdated software that has been vulnerable for at least three years is a massive security risk and that server is easily accessible; they should patch it as soon as possible.  
6. What compensating controls (safety measures) did TechNova put in place to reduce risk while keeping the vulnerable server running?  
To protect the server the rest of the network they isolated it on a subnet only accessible using port 2222 SSH.  
7. Are these compensating controls adequate? What additional controls would you recommend?  
No these are not adequate. I would recommend further isolation as well as closing the ssh and any other unnecessary ports for the server as long as it's running outdated software.  
8. Is it ethical for a company to knowingly run vulnerable systems?   
The ethics of the situation is irrelevant, but it would be unethical to allow them to continue on with a compromised system that could put clients at risk.  
9. Under what circumstances is this acceptable vs. negligent?   
I would say if it was running in a virtual environment on the server completely isolated from the rest of the network it would be acceptable. It's generally negligent and will continue to be as such in my eyes.  
10. If TechNova were breached by a real attacker, should the leadership team face legal consequences? Why or why not?  
Yes they would as it was a known unpatched vulnerability that they had ignored for a significant amount of time.  The consequences would depend on the severity of the beach.