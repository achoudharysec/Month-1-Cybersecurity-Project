# Hardening 3: Restricting `/etc/ssh/sshd_config` File Permissions 

1. **Initial Configuration:** `/etc/ssh/sshd_config` had permissions `-rw-r--r--` (`0644`), owned by `root:root`. 
2. **Identified Security Concern:** World-readable daemon configuration files expose SSH server settings unnecessarily to local non-root accounts. 
3. **Change Implemented:** Restricted `/etc/ssh/sshd_config` permissions to `0600` (`-rw-------`), keeping ownership as `root:root` without altering authentication directives that could risk lockout. 
4. **Command / Configuration Used:** 
```bash 
ls -la /etc/ssh/sshd_config 
sudo chmod 0600 /etc/ssh/sshd_config 
ls -la /etc/ssh/sshd_config
```

![](../Screenshots/03-hardening-3-evidence.png)