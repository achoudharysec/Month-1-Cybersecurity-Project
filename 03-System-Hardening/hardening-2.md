# Hardening 2: Targeted Security and Core Package Upgrades

1. **Initial Configuration:** `apt update` reported 819 upgradable packages, including `openssh-server` (`1:10.4p1-4`), `openssl` (`3.6.5-1`), `sudo` (`1.9.17p2-11`), and `ca-certificates` (`20260816+nmu1`). 
2. **Identified Security Concern:** Outdated cryptographic libraries, SSH/privilege-elevation binaries, and CA trust bundles can leave known vulnerabilities unpatched; however, a blind `full-upgrade` of all 819 packages carries higher risk and time cost before a tight deadline. 
3. **Change Implemented:** Applied targeted `--only-upgrade` updates to `openssh-server`, `openssl`, `sudo`, and `ca-certificates` (upgrading 8 related packages across those components while leaving the remaining 811 packages untouched). 
4. **Command / Configuration Used:** 
```bash 
sudo apt install --only-upgrade -y openssh-server openssl sudo ca-certificates dpkg -l openssh-server openssl sudo ca-certificates
```

![](../Screenshots/02-security-packages-updated.png)