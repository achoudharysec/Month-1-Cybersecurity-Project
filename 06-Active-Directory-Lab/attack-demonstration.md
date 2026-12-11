# Active Directory Attack Concepts & Lab Notes

> **Status Note:** This section synthesises the attack workflows recorded in my Obsidian notes from TCM Security's *Practical Ethical Hacking* training for educational documentation. Live attack execution was **not** re-run during tonight's sprint.

## 1. Enumeration & Authentication Path Mindset
Active Directory compromises frequently abuse legitimate authentication protocols, permissions, group memberships, and trust relationships (`Users -> Groups -> Computers -> Services -> Permissions`) rather than relying solely on software CVEs.

## 2. LLMNR Poisoning & Offline Cracking (Notes Summary)
- **Concept:** When DNS name resolution fails, hosts may fall back to multicast/broadcast name resolution such as LLMNR or NBT-NS, allowing a rogue responder on the local segment to answer queries and capture Net-NTLMv2 authentication exchanges.
- **Cracking Step in Notes:** Captured Net-NTLMv2 hashes are audited offline using Hashcat mode `5600` (`hashcat -m 5600 <hash-file> <wordlist> --force`).

## 3. SMB Relay Attacks (Notes Summary)
- **Concept:** Instead of cracking captured NTLM authentication, `ntlmrelayx` forwards an incoming NTLM authentication attempt to another target service (such as SMB), succeeding when SMB signing is not required on the target and the relayed account holds sufficient privileges on that target.
- **Workflow in Notes:**
  1. Check SMB signing posture across targets (`nmap --script=smb2-security-mode.nse <subnet>`).
  2. Disable Responder's own SMB and HTTP servers (`SMB = Off`, `HTTP = Off`) so `ntlmrelayx` can relay authentication rather than consuming it.
  3. Run `impacket-ntlmrelayx` (for example with `-tf <targets-file> -smb2support`, optional `-i` for an interactive local SMB session, or `-c` for command execution) and trigger victim authentication in the lab.

## 4. IPv6 MITM & Relay to LDAPS (Notes Summary)
- **Concept:** Even in IPv4-focused networks, Windows clients can participate in IPv6/DHCPv6/WPAD name-resolution behaviors. Notes document combining `mitm6` (`-d <domain>`) with `ntlmrelayx` (`-6 -t ldaps://<target> ...`) to relay authentication toward LDAPS and enumerate domain objects.