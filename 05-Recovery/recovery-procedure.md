# Recovery and Restoration Procedure

## Backup Method
A local configuration backup archive was created in `~/kali-lab-backup/kali-hardening-configs.tar.gz` (`7.1K`, created Dec 11 18:38) covering `/etc/ssh/sshd_config`, `/etc/ufw/`, and `/etc/resolv.conf`. No passwords, hashes, private keys, or VM disk images are stored in this archive.

For the **Active Directory lab**, VMware snapshots are used on the virtual machines prior to testing changes. Because **Kali Linux is installed directly on physical laptop hardware** in a dual-boot setup, VMware snapshots do **not** apply to the physical Kali OS; configuration backups and package/file state checks are used instead. (Snapshots also do not replace independent configuration backups.)

## Restoration Steps (Kali Config Archive)
1. Inspect archive contents to confirm the target path before extracting:
   ```bash
   tar -tzf ~/kali-lab-backup/kali-hardening-configs.tar.gz
   ```

2. Restore archived configuration files to root (`/`) if a configuration change needs to be rolled back:
 ```Bash
 sudo tar -xzf ~/kali-lab-backup/kali-hardening-configs.tar.gz -C /
 ```
3. Re-verify service/firewall state after restoration (for example, `sudo ufw status verbose` or `ls -la /etc/ssh/sshd_config`).

