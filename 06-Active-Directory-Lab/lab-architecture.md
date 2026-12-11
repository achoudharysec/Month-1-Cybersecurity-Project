# Active Directory Lab Architecture & Current Status

## Environment Context

An isolated Active Directory lab was previously built using TCM Security's _Practical Ethical Hacking_ course and is reused here for authorised learning and documentation—without rebuilding VMs or exposing targets to the public internet or home network.

- **Domain Referenced in Lab Notes:** `MARVEL.local`
    
- **Virtual Network Context:** VMware virtual network interfaces (`vmnet8` / `172.16.119.0/24` and `vmnet1` / `192.168.219.0/24` observed on the Kali host)
    
- **Specific VM Inventory & Roles:** Built prior to this session; lab-scoped examples in notes are sanitised before public sharing.
    

## Current Status Breakdown (Honest Tracking)

- **Existing / Configured in Lab:** Pre-existing TCM Security Active Directory lab environment on isolated virtual networking.
    
- **Documented in Obsidian Notes:** AD physical/logical components (`Domain Controller`, `ntds.dit`, schema, domains, forests, OUs, trusts, objects), Kerberos/LDAP/RADIUS concepts, LLMNR poisoning & Hashcat (`-m 5600`), SMB relay (`smb2-security-mode.nse`, Responder with SMB/HTTP off, `impacket-ntlmrelayx`, `-i` interactive SMB shell, `psexec.py`/`smbexec.py`/`wmiexec.py`), IPv6 MITM (`mitm6` + `ntlmrelayx -6` to `ldaps://`), and corresponding defenses.
    
- **Not Re-Executed / Marked as Noted Only in This Session:** No live attack runs were re-executed during tonight's hardening/validation sprint so core mandatory deliverables could be completed on time (Section 4 practical demonstration is optional in the assignment guide).

