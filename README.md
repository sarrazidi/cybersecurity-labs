# 🛡️ Cybersecurity Labs : Write-ups

Hands-on cyber security write-ups .
Each folder documents a full attack chain — from reconnaissance to privilege
escalation — with my own screenshots and remediation notes.

> I solve each box myself and write up the methodology in my own words,
> referencing public resources where noted. Flags are redacted where appropriate.

**TryHackMe:** [tryhackme.com/p/sarrazidi](https://tryhackme.com) ·
**LinkedIn:** [sarra-zidi](https://www.linkedin.com/in/sarra-zidi-694a31377)

---

## 📂 Write-ups

| Box | Platform | OS | Difficulty | Key skills |
|-----|----------|----|-----------|------------|
| [Daily Bugle](./daily-bugle) | TryHackMe | Linux | Hard | SQL injection, hash cracking, web shell, sudo `yum` privesc |
| [Relevant](./relevant) | TryHackMe | Windows | Medium | SMB enum, ASPX web shell, SeImpersonate / PrintSpoofer |
| [HackPark](./hackpark) | TryHackMe | Windows | Medium | Hydra brute-force, BlogEngine RCE, scheduled-task privesc |
| [Attacktive Directory](./attacktive-directory) | TryHackMe | Windows | Medium | Active Directory, AS-REP roasting, Kerberoasting, Evil-WinRM |

*(More coming — one box at a time.)*

---

## 🧰 Skills covered

- **Web exploitation:** SQL injection, file upload, directory traversal, CMS CVEs
- **Active Directory:** AS-REP roasting, Kerberoasting, enumeration
- **Privilege escalation:** Linux (sudo misconfig, SUID), Windows (token
  impersonation, scheduled tasks)
- **Tools:** Nmap, Burp Suite, sqlmap, Hydra, John, BloodHound, Impacket,
  Evil-WinRM, Metasploit, PrintSpoofer

---

## 🗂️ Structure

Each box lives in its own folder:

```
box-name/
├── README.md        # the write-up
└── screenshots/     # supporting screenshots
```

---

*For educational purposes only. All machines were attacked in authorized lab
environments (TryHackMe).*
