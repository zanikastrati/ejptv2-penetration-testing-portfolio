# 01 - Metasploitable 2 Full Network & Service Assessment

**Target IP:** `192.168.56.101`  
**Attacker IP:** `192.168.56.102` (Kali Linux)  
**Scope:** Reconnaissance, Service Enumeration, Exploitation, Cleartext Credential Attacks, and Remediation.

---

## 1. Reconnaissance & Service Enumeration
Initial TCP SYN and service version detection scan performed with Nmap (`scans/scan1.nmap`):
- `21/tcp` - `vsftpd 2.3.4`
- `22/tcp` - `OpenSSH 4.7p1 Debian 8ubuntu1`
- `23/tcp` - `Linux telnetd`
- `139/445/tcp` - `Samba smbd 3.0.20-Debian`
- `1524/tcp` - `ingreslock` (Root Bindshell)

## 2. Exploitation & Root Access Vectors
- **Bindshell (Port 1524):** Unauthenticated root shell (`uid=0(root)`).
- **vsftpd 2.3.4 Backdoor (Port 21 / CVE-2011-2523):** Root shell access via `exploit/unix/ftp/vsftpd_234_backdoor`.
- **Samba usermap_script (Ports 139/445 / CVE-2007-2447):** Remote command execution as `root` via `exploit/multi/samba/usermap_script`.

## 3. Cleartext Authentication & Brute-Force Analysis
- **Telnet (Port 23):** Manual login verified with `msfadmin:msfadmin`; observed reverse-DNS latency and ASCII banner parsing behavior in Hydra.
- **SSH (Port 22):** `OpenSSH 4.7p1` rejected modern MAC algorithms (`kex error: no match for method mac algo`).
- **FTP (Port 21):** Hydra brute-force recovered `msfadmin:msfadmin` in 8 seconds.

## 1A. SMB Enumeration (Ports 139/445)
- **Null / Anonymous Session:** Allowed (`Anonymous login successful`), exposing workgroup `WORKGROUP` on `METASPLOITABLE` (`Samba 3.0.20-Debian`).
- **Shares Discovered:** `print$`, `tmp` (`oh noes!`), `opt`, `IPC$`, `ADMIN$`.
- **User Enumeration:** Extracted system and user accounts via `enum4linux` (including `msfadmin`, `user`, `service`, `www-data`, `mysql`, `postgres`, `tomcat55`).

## 1B. NFS & RPC Enumeration (Ports 111 / 2049)
- **NFS Exports:** Root filesystem `/` exported with wildcard `*` (`showmount -e`), alongside RPC services (`portmapper`, `nfs`, `mountd`, `nlockmgr`, `status`).

## 1C. HTTP & Web Enumeration (Port 80)
- **Stack:** `Apache/2.2.8 (Ubuntu) DAV/2` with `PHP/5.2.4-2ubuntu5.10` and `WebDAV/2`.
- **Discovered Paths & Apps:** `/twiki/`, `/phpMyAdmin/`, `/mutillidae/`, `/dvwa/`, `/dav/`, `/test/`, `phpinfo.php` (200), and `cgi-bin/` (403).

## 4. Host Post-Exploitation & Auditing Findings (Root Shell via 1524/tcp)
- **System & Privilege Context:** Direct `uid=0(root)` access on `Linux metasploitable 2.6.24-16-server` (`i686`); interactive login users include `root`, `msfadmin`, `postgres`, `user`, and `service`.
- **NFS Misconfiguration (`/etc/exports`):** Root `/` exported with `*(rw,sync,no_root_squash,no_subtree_check)`.
- **Credential & Artifact Sources:** Extracted `$1$` MD5-crypt shadow hashes for local accounts; identified `/home/msfadmin/.mysql_history`, `/home/msfadmin/.ssh`, `/root/.ssh`, `/root/.vnc`, and `/root/reset_logs.sh`.
- **Running Daemons:** `sshd`, `mysqld`, `postgresql` (8.3), `smbd`, `jsvc` (`tomcat55`), and `apache2` (`www-data`).

## 5. Web Application Assessment & Method Verification (Port 80)
- **WebDAV (`/dav/`):** `OPTIONS` exposed DAV methods (`PROPFIND`, `COPY`, `MOVE`, `LOCK`, `UNLOCK`, `DELETE`, `POST`); `PROPFIND` returned `207 Multi-Status` on `/dav/`.
- **Exposed Web Targets:** Verified `phpinfo.php` (`200`), `/mutillidae/` (`200`), `/phpMyAdmin/` (`200`), `/twiki/` (`200`), and `/dvwa/` (`302` redirect to `login.php`).

## 6. DVWA Web Application Testing (Security Level: Low)
- **Authentication & Session:** Authenticated as `admin` (`POST /dvwa/login.php` -> `302` to `index.php`) and switched session to `security=low`.
- **SQL Injection (`/dvwa/vulnerabilities/sqli/`):** Confirmed `UNION`-based injection in `id` returning database user `root@localhost`.
- **OS Command Injection (`/dvwa/vulnerabilities/exec/`):** Confirmed command chaining (`&& id`) in `ip` executing as `uid=33(www-data)` with `PHPIDS` disabled.
- **Reflected XSS (`/dvwa/vulnerabilities/xss_r/`):** Confirmed unescaped reflection of `<script>alert(1)</script>` via the `name` parameter.
