# AD-Attack
Kerberoasting Active directory Attack has been taken placed on windows server 20** system . Disclamer : Attack has been done to know the security level of AD  on windows server 2019 nothing could be illegal here .... Everything has been covered in ethical hacking and pentesting .. Do not Use for Illegal Purpose of unethical way






Kerberoasting on Active Directory:
Exploitation Weak Service Account Passwords
A Practical Network Penetration Testing Report on Active Directory Security 




Submitted by Mohd. Arslan Nasir 
Submitted to [ Supervisor Name]
Date of Submission : [DD/MM/YYYY]
Classification : Highly Confidential







Table Of Contents:
1.)	Executive Summary
2.)	Scope and Objective 
3.)	Lab Environment Setup
4.)	Information Gathering (Enumeration)
5.)	Exploitation – Kerberoasting
6.)	Password Cracking 
7.)	Priviledge Escalation 
8.)	Detection Evidence 
9.)	Risk Assessment Summary
10.)	Remediation 
11.)	Conclusion 
12.)	References










1.	Executive Summary 

The report documents a practical security assessment of an Active Directory (AD) environment, focused on the kerberoasting exploits the Kerberos ticket-granting service(TGS) to request service tickets for accounts with Service Principal Names (SPN), which can then be cracked offline if the associated account uses a weak password.

Using a low-priviledge domain account as a starting point , service tickets were required, extracted , and cracked offline to recover the plaintext password of a vulnerable service account (svc_sql) . This compromised credential was then used to demonstrated potential priviledge escalation. Detection evidence was captured via Windows Security Event Logs , and remediation steps are provided.












2.) Scope and Objective 
Objective: To assess whether weak service account passwords in Active Directory can be exploited via kerberoasting to gain unauthorized access and escalate priviledges.


     Serial No.	Item	Detail
           1.	Domain Controller	Windows Server 2019, domain (lab.local)
           2.	Attacker Machine	Kali linux
           3.	Target Machine	Kali (SPN: MSSQLSvc/dbserver.lab.local:1433)
           4.	Starting Access	Low-priviledge domain user (low-priv_user)
           5.	Tools Used	Nmap, enum4linux / enum4linux-ng,impacket(GetUserSPNs), Hashcat, Event Viewer

Authorization note: This assessment was conducted entirely within as isolated , self-owned virtual lab environment for educational purposes. No production systems were tested.





3. ) Lab Environment Setup
Step 1: Deploy Windows Server 2019 as a Domain Controller
1.	Install Windows Server 2019 in a hypervisor (VirtualBox / VMware / Hyper-V).
2.	Open Server Manager → Add Roles and Features → select Active Directory Domain Services → install.
3.	Click the post-install notification flag → Promote this server to a domain controller.
4.	Choose Add a new forest, enter a domain name, e.g. lab.local.
5.	Set a Directory Services Restore Mode (DSRM) password and complete the wizard.
6.	Allow the server to reboot and complete promotion.
[Insert Screenshot: AD DS role installation] [Insert Screenshot: Domain controller promotion wizard / completion]
Step 2: Create a Vulnerable Service Account
1.	Open Active Directory Users and Computers (dsa.msc).
2.	Create a new user, e.g. kali, and assign it a weak password (for lab demonstration purposes).
3.	Register a Service Principal Name (SPN) for the account using PowerShell (run as Administrator):
setspn -A MSSQLSvc/dbserver.lab.local:1433 svc_sql
4.	Verify the SPN was registered:
setspn -L svc_sql
[Insert Screenshot: svc_sql account creation] [Insert Screenshot: setspn command output confirming SPN registration]
Step 3: Create a Low-Privileged Domain User
1.	Create a standard domain user, e.g. lowpriv_user, with no elevated rights. This represents the attacker's initial foothold.
[Insert Screenshot: lowpriv_user account creation]
Step 4: Configure Kali Linux
1.	Place the Kali VM on the same virtual network as the Domain Controller.
2.	Confirm network connectivity to the DC.
ping <DC-IP>




 <img width="1003" height="797" alt="image" src="https://github.com/user-attachments/assets/9d4f1db2-2f9f-472d-93bc-f0246dbda5ae" />

________________________________________


4. Information Gathering (Enumeration)
Step 1: Port and Service Scan
nmap -p 88,389,445,3268 <DC-IP>
This confirms Kerberos (88), LDAP (389), SMB (445), and Global Catalog (3268) services are active — indicating the host is a Domain Controller.

 


<img width="1379" height="878" alt="image" src="https://github.com/user-attachments/assets/b78f936e-8a8f-44ab-b4e1-476c9133afe8" />


 <img width="1359" height="916" alt="image" src="https://github.com/user-attachments/assets/78e1bf22-c383-4c4b-9f7b-42942943c9bb" />



Step 2: Confirm Domain Name and SID using enum4linux
enum4linux -a <DC-IP>
Key fields to look for in the output:
Domain Name: LAB
Domain Sid: S-1-5-21-xxxxxxxxx-xxxxxxxxx-xxxxxxxxx
A non-null SID confirms a live Active Directory domain.

Additional targeted commands:
enum4linux -w <DC-IP>   # Workgroup/domain name
enum4linux -o <DC-IP>   # OS/server info
enum4linux -U <DC-IP>   # Null session user enumeration
enum4linux -S <DC-IP>   # Share enumeration
Save full output for evidence:
enum4linux -a <DC-IP> > enum4linux_output.txt
 

<img width="1698" height="1072" alt="image" src="https://github.com/user-attachments/assets/bbda742e-646d-4164-aeb5-f073d1d1c4d4" />

<img width="1691" height="1064" alt="image" src="https://github.com/user-attachments/assets/a13060f7-d7c4-49af-b9f8-b1a7000f2977" />






Step 3 (Optional): Domain User Enumeration via Kerberos
kerbrute userenum -d lab.local --dc <DC-IP> userlist.txt

 

<img width="1367" height="914" alt="image" src="https://github.com/user-attachments/assets/e46cb7b9-2811-4024-8820-49858586f36b" />






Finding: [Document whether null session / anonymous enumeration was possible]
Risk Rating — Enumeration Stage: Low–Informational individually, but enables all later stages. Anonymous SMB/LDAP enumeration should be restricted.
________________________________________


5. Exploitation — Kerberoasting
Step 1: Request Service Tickets (TGS) Using Low-Privileged Credentials
impacket-GetUserSPNs -dc-ip <DC-IP> lab.local/lowpriv_user -request
Enter the password for lowpriv_user when prompted. The tool will:
•	Query LDAP for accounts with registered SPNs
•	Request a TGS ticket for each SPN account
•	Output the ticket as a crackable hash (format: $krb5tgs$23$...)
 

<img width="1641" height="1081" alt="image" src="https://github.com/user-attachments/assets/b4d8d02d-dfa0-4c90-b7a8-bfbb69da06d1" />

<img width="1407" height="253" alt="image" src="https://github.com/user-attachments/assets/8d6710d6-50dd-4550-bdae-81b9788e03b7" />
 

Why This Works
Any authenticated domain user — regardless of privilege level — can request a service ticket for any account with a registered SPN. This is by design in the Kerberos protocol and does not require elevated access. The security of this mechanism depends entirely on the strength of the service account's password.

(#) Finding 1: Weak / Guessable Administrator Password 

•	Vulnerability Classification: CWE-521 (Weak Password Requirements); MITRE ATT&CK T1558.003 (Steal or Forge Kerberos Tickets: Kerberoasting)
•	Risk Rating — Exploitation Stage: High (authentication alone, not authorization, is the control gating this action)
•	Evidence : Administrator account password (Lab@server2019) was successfully guessed using a small, predictable list of common patterns combining the lab / domain name with a year.
•	Likelihood : Critical – Administrator is the highest-priviledge account in the domain, compromising it grants full domain control.
•	Impact :  Critical 


(#) Finding 2 : No Account Lockout Policy Enforced 
•	CWE-307 :  Improper Restriction of Excessive Authentication Attempts.
•	Evidence :  Four consecutive failed authentication attempts against the same account produced no lockout , delay or alert – allowing unlimited guessing .
•	Risk Rating :   High
•	Likelihood :  High (enables Brute force / password spraying )
•	Impact : High (directly enabled Finding 1 to succeed)
________________________________________

6. Password Cracking
Step 1: Save the Extracted Hash
echo '<hash_from_GetUserSPNs>' > svc_sql_hash.txt
Step 2: Crack Offline with Hashcat
hashcat -m 13100 svc_sql_hash.txt rockyou.txt
Mode 13100 corresponds to Kerberos 5 TGS-REP etype 23 (RC4).
Step 3: Record Results
•	Plaintext password recovered: [document result]
•	Time taken to crack: [document result]
•	Wordlist used: rockyou.txt (or custom list)




<img width="1653" height="1081" alt="image" src="https://github.com/user-attachments/assets/c7157532-6004-4dc0-95ec-ce64ce2614b4" />

<img width="1656" height="1089" alt="image" src="https://github.com/user-attachments/assets/f05e25fa-3708-4c2c-a25c-d37f2cfb8543" />


<img width="1050" height="558" alt="image" src="https://github.com/user-attachments/assets/37e51fbc-f694-4499-958f-cbb8cafab45e" />



Risk Rating — Cracking Stage: Critical if the password is cracked within a short timeframe (e.g., under one hour) using a standard wordlist — this quantifiably demonstrates weak password policy enforcement.
________________________________________
7. Privilege Escalation / Post-Exploitation
Step 1: Use the Cracked Credential
With svc_sql's plaintext password, test what access it grants:
impacket-wmiexec lab.local/svc_sql:'<cracked_password>'@<target-ip>
or, if applicable:
impacket-psexec lab.local/svc_sql:'<cracked_password>'@<target-ip>



Step 2: Document the Access Level Obtained
•	Local administrator on the target system? [Yes/No]
•	Domain Admin or privileged group membership? [Yes/No]
•	Lateral movement possible to other systems? [Yes/No]
[Insert Screenshot: Successful authentication / shell access using cracked credential] [Insert Screenshot: Privilege level confirmation, e.g., whoami /groups]
Risk Rating — Post-Exploitation Stage: Scales with the compromised account's actual privileges. Medium if limited to service-account-only access; Critical if the account has Domain Admin rights or is reused across multiple systems.
________________________________________


8. Detection Evidence

Step 1: Review Security Event Logs on the Domain Controller
1.	Open Event Viewer → Windows Logs → Security.
2.	Filter for Event ID 4769 (A Kerberos service ticket was requested).
3.	Locate the entry matching the attack timestamp.
4.	Inspect the Ticket Encryption Type field:
o	0x17 (RC4) — commonly associated with Kerberoasting activity, especially when requested in bulk or for accounts that normally use AES.
o	0x12 (AES256) — stronger, expected default on hardened environments.
 

<img width="1591" height="1206" alt="image" src="https://github.com/user-attachments/assets/af3541d1-6e4a-44a2-8c1a-fb39f9730485" />

<img width="1589" height="1192" alt="image" src="https://github.com/user-attachments/assets/6d8adf3c-0af9-4f42-b368-83d6d580c377" />


<img width="1581" height="1200" alt="image" src="https://github.com/user-attachments/assets/b239ab60-2ea7-46ec-9397-94a10ede1840" />

 

<img width="1594" height="1206" alt="image" src="https://github.com/user-attachments/assets/4149f273-9ac5-49e3-8011-3e80e20e18d3" />







Finding: This confirms the attack is detectable through standard Windows Security logging, provided logs are actively monitored (e.g., via SIEM correlation rules for high-volume 4769 events or RC4 usage anomalies).
________________________________________

9. Risk Assessment Summary

Stage	               Vulnerability / Activity	Risk Rating	                Likelihood	            Impact
Information Gathering	User/domain enumeration via SMB/LDAP/Kerberos	Low–Informational	            High /  Low
Exploitation (Kerberoasting)	Any authenticated user can request SPN tickets	High	High	Medium
Password Cracking	Weak service account password	Critical	High	High
Post-Exploitation	Privilege reuse / lateral movement	Critical (conditional on account rights)	Medium	High
Detection	Visibility via Event ID 4769	N/A (control, not vulnerability)	—	—






Overall Risk Rating: High — weak service account password hygiene allowed a low-privileged foothold to be escalated using a legitimate, built-in Active Directory/Kerberos feature, with no exploit or malware required.
________________________________________

10. Remediation Recommendations
1.	Enforce long, random passwords (25+ characters) for all service accounts, or migrate to Group Managed Service Accounts (gMSAs), which use automatically rotated, non-human-manageable passwords.
2.	Disable RC4 Kerberos encryption where possible; enforce AES-only ticket encryption via Group Policy.
3.	Audit and remove unused or unnecessary SPNs.
4.	Monitor Event ID 4769 for abnormal volume from a single account or unexpected RC4 (0x12) encryption usage.
5.	Deploy honeypot/honey-SPN accounts to detect Kerberoasting attempts early.
6.	Disable anonymous/null SMB and LDAP sessions (RestrictAnonymous setting) to reduce enumeration exposure.
7.	Apply least-privilege principles to service accounts — avoid granting Domain Admin or broad local admin rights to service accounts used for application/service functions.
________________________________________


11. Conclusion
This assessment demonstrated that a low-privileged domain user, without any special access, could enumerate the Active Directory environment, request Kerberos service tickets for SPN-registered accounts, and crack a weak service account password offline. The recovered credential provided escalated access within the lab environment, illustrating how a single weak password can undermine the security of an otherwise properly configured Active Directory domain. Kerberoasting does not exploit a software flaw — it abuses legitimate Kerberos functionality — making strong password policy and proactive log monitoring the primary and most effective defenses.
________________________________________
12. References
•	MITRE ATT&CK: T1558.003 – Steal or Forge Kerberos Tickets: Kerberoasting
•	Microsoft Learn: Kerberos Authentication Overview
•	Impacket Project Documentation (GetUserSPNs.py)
•	Hashcat Wiki: Kerberos 5 TGS-REP e-type 23 (Mode 13100)



