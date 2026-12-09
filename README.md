# eJPTv2 Penetration Testing Portfolio

Hands-on penetration testing labs, network enumeration workflows, exploitation walkthroughs, and remediation notes conducted in an isolated VirtualBox lab environment in preparation for the **INE Junior Penetration Tester (eJPTv2)** certification.

## Lab Architecture
- **Host:** Lenovo ThinkPad T14s (Windows 11 Pro)
- **Virtualization:** Oracle VirtualBox (Host-Only Network `192.168.56.0/24`)
- **Attacker Machine:** Kali Linux (`192.168.56.102`)
- **Target Machine:** Metasploitable 2 (`192.168.56.101`)

## Completed Assessments
| # | Target / Lab | Primary Attack Vectors | Status |
| :--- | :--- | :--- | :--- |
| 01 | [Metasploitable 2 Assessment](./01-metasploitable2-assessment/README.md) | Bindshell (1524), vsftpd 2.3.4 Backdoor (CVE-2011-2523), Samba `usermap_script` (CVE-2007-2447), Cleartext Auth Brute-Force (Telnet/FTP) | Completed |
