# ApexPlanet-Task-4
Task 4 – Penetration Testing and Security Awareness
A controlled cybersecurity lab completed as part of the ApexPlanet Cybersecurity & Ethical Hacking Internship.
Scope and safety: All testing described here was performed or planned for an isolated lab using Kali Linux and the intentionally vulnerable Metasploitable2 virtual machine. Do not run these tests against systems without explicit authorization.

Objectives
- Follow a structured penetration-testing workflow.
- Identify exposed services on a lab target.
- Validate a known vulnerable service in a controlled environment.
- Build a phishing-awareness demonstration that does not collect credentials.
- Perform basic static inspection of a harmless file and observe a benign process.
- Apply basic host hardening controls on Kali Linux.
Lab Environment
Component	Details
Attacker / analysis VM	Kali Linux
Target VM	Metasploitable2
Initial Kali IP	192.168.18.130
Metasploitable2 IP	192.168.18.129
Kali IP after switching VM networking to NAT	192.168.181.134
IP addresses can change when the VM network mode or DHCP lease changes. Confirm current addresses before repeating any lab steps.
Methodology
1. Reconnaissance: Identify the target in the authorized virtual lab.
2. Scanning: Use Nmap to enumerate services and versions.
3. Vulnerability validation: Review the Metasploit module for the FTP service and run its check function.
4. Awareness simulation: Host a local HTML phishing-awareness demonstration.
5. Basic file analysis: Hash and inspect a harmless text file.
6. Hardening: Update package indexes, enable UFW, review running services, and inspect listening sockets.
7. Reporting: Record findings, limitations, screenshots, and mitigations.
Activities and Results
1. Network Scanning
The Nmap scan identified multiple services on Metasploitable2, including:
Port	Service / observed version
21/tcp	FTP – vsftpd 2.3.4
22/tcp	SSH – OpenSSH 4.7p1
23/tcp	Telnet
25/tcp	SMTP – Postfix
53/tcp	DNS – BIND 9.4.2
80/tcp	HTTP – Apache 2.2.8
139/445	Samba
1524/tcp	Bindshell
3306/tcp	MySQL 5.0.51
5432/tcp	PostgreSQL
5900/tcp	VNC
6667/tcp	UnrealIRCd
8180/tcp	Tomcat
Finding: The target exposes multiple legacy services. These should be removed, upgraded, or restricted in a real environment.
2. Metasploit Vulnerability Validation
- Identified exploit/unix/ftp/vsftpd_234_backdoor.
- Configured the lab target as 192.168.18.129 on TCP port 21.
- Ran the module's check function.
- Metasploit reported that the target appeared vulnerable based on the FTP banner.
Important status: This is vulnerability identification/validation only. A successful exploit session, reverse shell, and post-exploitation commands were not demonstrated in the evidence currently recorded. Do not describe this as a successful compromise.

Recommended mitigation: Upgrade or remove the vulnerable FTP service, restrict access, and monitor FTP authentication and service logs.
3. Password-Attack Tool Verification
- Hydra help output was displayed.
- John the Ripper was launched and its build banner was displayed.
Important status: Tool availability was verified, but no authorized Hydra login test or John hash-cracking result was recorded. This activity is therefore tool verification only, not a completed password-attack demonstration.

Defensive controls: Use unique strong passwords, MFA, SSH keys, rate limiting, and monitoring for repeated authentication failures.
4. Phishing Awareness Simulation
A local HTML page named index.html was created and served from Kali using Python's built-in HTTP server.

The page:
- Shows a demo username/password form.
- Displays an awareness warning when the form is submitted.
- Provides tips to check URLs, avoid suspicious links, and use MFA.
- Does not send, collect, or store credentials.
This is an awareness simulation, not a credential-harvesting page.
5. Malware Basics – Harmless File Demonstration
Created a harmless text file named sample.txt and inspected it using md5sum, sha256sum, file, ls, cat, and strings.

Recorded output:
MD5:
4bfe5a593625a0332635c34840f18d3d

SHA-256:
0bd8302af73ecc8d73bc04daddf88c0a88156451ba1611cb1b1ae4e2818887e6

File type:
ASCII text
A benign Python process printed a start message, waited five seconds, and printed a finish message.

Important limitation: This demonstrates basic file inspection and a benign process only. No real malware sample was analyzed, and no isolated malware sandbox analysis was performed.
6. System Hardening – Kali Linux
- sudo apt update completed successfully after network connectivity was restored.
- UFW was installed and enabled.
- sudo ufw status verbose showed:
  - Status: active
  - Logging: on (low)
  - Default incoming: deny
  - Default outgoing: allow
  - Routed: disabled
- Running services were reviewed with systemctl --type=service --state=running.
- Listening sockets were checked with sudo ss -tulnp; no listening TCP/UDP sockets were displayed at the time of the check.
- No running services were disabled during this exercise to avoid disrupting required system and VM functions.
Findings and Recommendations
ID	Finding	Recommendation
F-01	Multiple legacy services are exposed on the lab target.	Reduce the attack surface and restrict access.
F-02	vsftpd 2.3.4 appeared vulnerable during the Metasploit check.	Upgrade/remove the service and verify the fix.
F-03	Hydra and John were verified, but attack/cracking results were not recorded.	Complete only in an authorized lab if required.
F-04	Awareness page is non-collecting.	Use for training; never collect real credentials.
F-05	Only a harmless file and benign process were analyzed.	Use an isolated sandbox and approved training samples if required.
F-06	UFW is active on Kali with incoming traffic denied by default.	Maintain a minimal firewall allow-list and review logs.
Evidence / Screenshots
Add your original screenshots to the screenshots/ folder and update the list below.
- [ ] 01-nmap-scan.png – Nmap scan of Metasploitable2
- [ ] 02-metasploit-module.png – Metasploit module information
- [ ] 03-metasploit-check.png – Metasploit check result
- [ ] 04-phishing-awareness-page.png – Awareness page in browser
- [ ] 05-phishing-awareness-alert.png – Warning alert after demo form submission
- [ ] 06-static-file-analysis.png – MD5, SHA-256, file type, and strings output
- [ ] 07-benign-process-demo.png – Benign process demonstration
- [ ] 08-apt-update.png – Successful package index update
- [ ] 09-ufw-status.png – UFW active status and policies
- [ ] 10-running-services.png – Running services list
- [ ] 11-listening-sockets.png – ss -tulnp output
Current Completion Notes
The recorded practical evidence covers Nmap scanning, Metasploit vulnerability checking, the non-collecting phishing-awareness page, harmless-file inspection, a benign process demonstration, and Kali host firewall/service/socket review.

The following must remain marked incomplete unless additional work and evidence are added:
- Successful exploitation and post-exploitation.
- Hydra login testing and John hash cracking.
- Real malware sample analysis in an isolated sandbox.
References
- Nmap Reference Guide: https://nmap.org/book/man.html
- Metasploit Documentation: https://docs.metasploit.com/
- UFW manual: https://manpages.ubuntu.com/manpages/
