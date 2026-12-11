## Active Directory Defenses & Mitigations (Notes Summary)

> **Status Note:** Documented from lab/course defense notes for conceptual completeness. These target-side/AD controls were not re-applied or re-tested live on the Windows lab VMs during tonight's sprint.

## LLMNR & NBT-NS Mitigations
- **Disable LLMNR:** Enable *Turn Off Multicast Name Resolution* via Group Policy (`Computer Configuration -> Administrative Templates -> Network -> DNS Client`).
- **Disable NBT-NS:** Disable NetBIOS over TCP/IP in the IPv4 adapter advanced WINS settings where legacy name resolution is unneeded.
- **Compensating Controls:** Enforce strong passwords, limit unnecessary NTLM usage in favour of Kerberos, and apply network access controls.

## SMB Relay & Lateral Movement Mitigations
- **Require SMB Signing:** Enforce (not merely support) SMB signing across systems so relayed SMB authentication is rejected.
- **Reduce NTLM & Tier Accounts:** Prefer Kerberos over NTLM where possible, separate standard user / tier admin / Domain Admin accounts, and restrict local administrator reuse across machines.

## IPv6, WPAD, LDAPS & Privileged Account Controls
- **Filter Unwanted IPv6 Traffic:** Use Windows Firewall / Group Policy rules to block unneeded inbound/outbound DHCPv6 and inbound ICMPv6 router advertisements when IPv6 is not required internally.
- **Disable WPAD:** Disable WPAD via Group Policy and stop/disable `WinHttpAutoProxySvc` if unused.
- **Protect LDAPS & Privileged Accounts:** Enable LDAP signing and LDAP channel binding, place sensitive admins in the **Protected Users** group, and set *Account is sensitive and cannot be delegated* on high-privilege accounts.