# Hack The Box - Connected (Writeup)

## 🎯 Overview
- **Machine:** Connected
- **Operating System:** Sangoma Linux (CentOS 7 based)
- **Difficulty:** Easy/Medium
- **Vulnerability:** CVE-2025-57819 (Unauthenticated SQL Injection in FreePBX)
- **Result:** Full Root Access (User & Root flags captured)

## 🔍 1. Reconnaissance
First, the target IP (`10.129.232.175`) was scanned using Nmap:
```bash
nmap -sCV 10.129.232.175
```
Results:

   Port 22 (SSH): OpenSSH 7.4

   Port 80/443 (HTTP/HTTPS): Apache httpd 2.4.6 (CentOS) with PHP 7.4.16

   The web server redirected to connected.htb. This was added to the /etc/hosts file.

Analyzing the web application revealed that it was a FreePBX instance. The server was running a vulnerable version susceptible to a known SQL Injection.


💥 2. Exploitation

The machine was vulnerable to CVE-2025-57819, an unauthenticated SQL Injection in the checkPasswordReminder endpoint (/admin/ajax.php?module=userman&command=checkPasswordReminder).

Instead of exploiting the SQL injection manually, a public Proof-of-Concept (PoC) was used to automate the full attack chain:

   SQL Injection: Inserts a malicious payload into the database.

   Cronjob: Creates a scheduled task that drops a PHP webshell into the web directory.

   Webshell: Executes commands as the asterisk user.

   Privilege Escalation: Leverages incron (a file system monitoring service) to execute a script as root.


🛠️ Exploit Preparation

Since the system blocked system-wide pip installations (PEP 668), a Python virtual environment was created:
```bash
python3 -m venv venv
source venv/bin/activate
pip install requests urllib3
```
Simultaneously, a Netcat listener was started to catch the reverse shell:
```bash
nc -lvnp 4444
```

The exploit successfully performed the SQL Injection, placed the webshell, and triggered the incron job. Within seconds, a root shell connected back to the listener.
🏁 3. Flags

After obtaining the root shell, the flags were retrieved:

   User Flag: 9edbce19b54df5e6b5cbc88765ccadaa

   Root Flag: 4e5a680e68c239b5198a1fa5826c0328


🧹 4. Cleanup

The webshell (shell.php) created during the attack was manually removed to clean up traces.


📝 Conclusion

The "Connected" machine demonstrates the danger of unpatched web applications (FreePBX) and the chaining of vulnerabilities (SQLi -> RCE -> Root). The use of incron for privilege escalation is a classic scenario in Linux environments that utilize file monitoring systems.

Tools Used: Nmap, Git, Python (venv), Netcat (nc), Curl.



***

### 🚀 Next Steps for GitHub:
1. Go to your new repository.
2. Click the **pencil icon** to edit `README.md`.
3. Paste the entire English text above into the editor.
4. Scroll down, add a commit message like `Added full English writeup`, and click **Commit changes**.

Your repository is now ready to be shared on LinkedIn!
















