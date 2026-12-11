# Configuration Validation Results

This section documents the validation tests performed after implementing the system-hardening configurations. Each test verifies whether the security settings are functioning as expected and provides supporting screenshot evidence.

---

## 1. Host Firewall (`ufw`) Active State & Rules

### What Is Being Tested

Whether the Uncomplicated Firewall (`ufw`) is active and enforcing the expected default policies and SSH port `22/tcp` rule.

### Why It Matters

This validation confirms that the firewall is actively running and enforcing network access rules rather than simply being installed or configured on the system.

### Command Used

```
sudo ufw status
```

### Expected Result

- Firewall status should display `Status: active`.
    
- Port `22/tcp` should be allowed for IPv4.
    
- Port `22/tcp` should also be allowed for IPv6.
    

### Actual Result

The actual output matched the expected result. The firewall displayed `Status: active`, with the following rules:

- `22/tcp ALLOW Anywhere`
    
- `22/tcp (v6) ALLOW Anywhere (v6)`
    

This confirms that UFW is active and SSH access is permitted through the configured firewall rules.

### Evidence

![](../Screenshots/04-validation-firewall.png)

---
## 2. Network Interfaces, Routes, and DNS Resolution

### What Is Being Tested

The active network interfaces, IPv4 routing table, and DNS/LLMNR configuration managed by `systemd-resolved`.

### Why It Matters

This validation helps verify network connectivity and the configuration of physical and virtual network interfaces. It also provides information about DNS resolution settings, which are important for understanding network communication and potential security risks.

### Command Used

```
ip -br a && ip r && resolvectl status | head -n 25
```

### Expected Result

- `wlan0` should be UP and connected to the default gateway.
    
- Virtual interfaces such as `vmnet1` and `vmnet8` should have their respective subnets configured.
    
- The `systemd-resolved` DNS configuration should be displayed.
    
- The routing table should contain the expected default route.
    

### Actual Result

The actual output matched the expected result:

- `wlan0` was UP and had a default route through gateway `192.168.1.1` with metric `600`.
    
- `eth0` and `docker0` were DOWN.
    
- `vmnet1` was configured with IP address `192.168.219.1/24`.
    
- `vmnet8` was configured with IP address `172.16.119.1/24`.
    
- DNS servers included `1.1.1.1`, `8.8.8.8`, and a link-local IPv6 address.
    
- LLMNR was enabled in the displayed DNS configuration.
    

These results confirm that the primary wireless interface and virtual networking configurations were present and that DNS resolution settings were available.

### Evidence

![](../Screenshots/05-validation-network-dns%201.png)

---

## 3. Standard User Privilege Boundary (`/etc/shadow`)

### What Is Being Tested

Whether the standard user account `shadow` (UID 1000) is prevented from directly reading the sensitive `/etc/shadow` file without elevated privileges.

### Why It Matters

The `/etc/shadow` file stores password hashes and other password-related information. Restricting access to this file helps protect sensitive authentication data from unauthorized access by unprivileged local users.

### Commands Used

```
id shadow
cat /etc/shadow
```

### Expected Result

- The `id shadow` command should display the user's UID, GID, and group memberships.
    
- The UID should be `1000`.
    
- A normal, non-root attempt to read `/etc/shadow` should return a permission-denied error.
    

### Actual Result

The actual output matched the expected result:

The `id shadow` command returned:

```
uid=1000(shadow) gid=1000(shadowgrp)
```

The user was also a member of groups including `sudo`.

When attempting to read `/etc/shadow` without elevated privileges, the system returned:

```
cat: /etc/shadow: Permission denied
```

This confirms that the standard user cannot directly access the protected shadow password file without appropriate privileges.

### Evidence

![](../Screenshots/06-validation-logging-or-perms.png)

---

## Validation Summary

The three validation tests were completed successfully. The results demonstrate that:

1. The host firewall is active and has the expected SSH access rules.
    
2. Network interfaces, routing, and DNS configurations are present and functioning as configured.
    
3. Sensitive authentication files are protected against direct access by an unprivileged user.
    

Overall, these checks provide practical evidence that the implemented system-hardening configurations are present and that the tested security controls are behaving as expected.