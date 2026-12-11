# Tools and Services

## Observed Active / System Services
Services observed during the system audit were reviewed carefully so tools and virtualisation dependencies were not disrupted blindly:
- **Networking & Resolution:** `NetworkManager`, `systemd-resolved`, `systemd-journald`, `cron`
- **Remote Access & Virtualisation:** `sshd` (listening on TCP port `22`), `Docker`, `containerd`, VMware virtual network interfaces (`vmnet1`, `vmnet8`)
- **Database & Other Services:** `PostgreSQL` (listening on `127.0.0.1:5432` and `[::1]:5432`), `Bluetooth`, Proton VPN service

## Penetration Testing & Lab Tooling
Environment supports network reconnaissance, SMB/AD testing, hash cracking, and packet inspection workflows referenced in training and lab notes (such as `nmap`, Responder, Impacket tools including `ntlmrelayx` / `psexec.py` / `smbexec.py` / `wmiexec.py`, `mitm6`, `hashcat`, and Wireshark/tcpdump), alongside **Obsidian** for Markdown note-taking.