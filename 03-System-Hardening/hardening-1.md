# Hardening 1: Host Firewall Configuration (`ufw`)

1. **Initial Configuration:** `ufw` was not installed (`sudo: ufw: command not found`), leaving no UFW host firewall rules or default policies active.
2. **Identified Security Concern:** Unmanaged inbound network exposure on a multi-interface host (`wlan0`, `vmnet1`, `vmnet8`) running `sshd` on port `22`.
3. **Change Implemented:** Installed `ufw` (`0.36.2-10`), set default policies to deny incoming, allow outgoing, and deny routed traffic, explicitly allowed TCP port `22` (`22/tcp` and `22/tcp (v6)`), and enabled `ufw` at boot.
4. **Command / Configuration Used:**
   ```bash
   sudo apt install -y ufw
   sudo ufw allow 22/tcp
   sudo ufw default deny incoming
   sudo ufw default allow outgoing
   sudo ufw --force enable
   sudo ufw status verbose
   ```

![](../Screenshots/01-ufw-firewall-status.png)