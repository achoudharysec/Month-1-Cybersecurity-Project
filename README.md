# Month 1 Cybersecurity Mini-Project: Penetration Testing Lab on Kali Linux

## Overview
Personal cybersecurity lab built around **Kali Linux Rolling 2026.3** (physical dual-boot with Windows) for **Penetration Testing / Offensive Security**, paired with an isolated **Active Directory** lab environment from TCM Security's *Practical Ethical Hacking* training[cite: 2, 3, 14, 18]. The repository documents base hardware/network setup, environment customisation, three hardening changes, three validations, a local recovery backup procedure, Active Directory lab notes, and a chronological change log[cite: 3, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27].

## Lab Snapshot
* **Host OS:** Kali GNU/Linux Rolling 2026.3 (`7.2.15+kali-amd64`, XFCE, `x86_64`) on physical hardware
* **Hardware:** Intel Core i7-13700HX, ~16 GB RAM, ~477 GB total storage (~253 GB Kali root, 4 GB swap)
* **Focus Area:** Penetration Testing / Offensive Security
* **Virtualisation & AD Lab:** VMware isolated virtual networking (`vmnet1`, `vmnet8`) and TCM Security AD lab notes (`MARVEL.local`)[cite: 14, 15, 16, 18, 25]

## Repository Structure
| Folder / File | Purpose |
| :--- | :--- |
| `01-System-Information/` | OS, hardware, storage, and network audit (`system-overview.md`, `hardware-configuration.md`, `network-configuration.md`) |
| `02-Environment-Customisation/` | Observed services, lab tooling, and setup rationale (`tools-and-services.md`, `configuration-details.md`) |
| `03-System-Hardening/` | UFW firewall, targeted security package upgrades, and `sshd_config` `0600` permissions (`hardening-1.md` to `hardening-3.md`) |
| `04-Validation/` | Firewall, network/DNS, and `/etc/shadow` privilege boundary checks (`validation-results.md`) |
| `05-Recovery/` | Local `.tar.gz` config backup, restore steps, and VMware snapshot scope (`recovery-procedure.md`) |
| `06-Active-Directory-Lab/` | AD lab architecture, LLMNR/NTLMv2/Hashcat notes, and mitigations (`lab-architecture.md`, `attack-demonstration.md`, `mitigation-and-validation.md`) |
| `07-Change-Log/` | Chronological record of host changes and verification (`change-log.md`) |
| `Screenshots/` | Sanitised supporting screenshots[cite: 4, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27] |

## Highlights Implemented
* **Hardening (3/3):** Enabled `ufw` (`deny incoming`, `allow outgoing`, `deny routed`, `allow 22/tcp`), applied targeted `--only-upgrade` updates to core security packages (`ca-certificates`, `openssh-server`, `openssl`, `sudo`), and locked `/etc/ssh/sshd_config` to `0600`[cite: 19, 20, 21, 27].
* **Validation (3/3):** Verified active `ufw` rules, `wlan0`/`vmnet1`/`vmnet8`/DNS status, and non-root `Permission denied` enforcement on `/etc/shadow`[cite: 22].
* **Recovery:** Created `~/kali-lab-backup/kali-hardening-configs.tar.gz` and documented restoration plus VMware snapshot boundaries[cite: 6, 23].

## Scope & Safety Notice
All Active Directory concepts, attack notes, and defensive controls belong strictly to authorised, isolated lab learning[cite: 25]. Raw hashes, plaintext credentials, private keys, VM disk images (`.vmdk`), VM snapshots, and unredacted personal or home-network identifiers are excluded[cite: 4].
