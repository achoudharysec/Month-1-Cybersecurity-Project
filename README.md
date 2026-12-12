# Month 1 Cybersecurity Mini-Project: Penetration Testing Lab on Kali Linux

## Overview
Personal cybersecurity lab built around **Kali Linux Rolling 2026.3** (physical dual-boot with Windows) for **Penetration Testing / Offensive Security**, paired with an isolated **Active Directory** lab environment from TCM Security's *Practical Ethical Hacking* training. The repository documents base hardware/network setup, environment customisation, three hardening changes, three validations, a local recovery backup procedure, Active Directory lab architecture and attack/mitigation notes, and a chronological change log.

## Lab Snapshot
* **Host OS:** Kali GNU/Linux Rolling 2026.3 (`7.2.15+kali-amd64`, XFCE, `x86_64`) on physical hardware
* **Hardware:** Intel Core i7-13700HX, ~16 GB RAM, ~477 GB total storage (~253 GB Kali root, 4 GB swap)
* **Focus Area:** Penetration Testing / Offensive Security
* **Virtualisation & AD Lab:** VMware isolated virtual networking (`vmnet1`, `vmnet8`) and TCM Security AD lab notes (`MARVEL.local`)

## Repository Structure
| Folder / File | Purpose |
| :--- | :--- |
| `01-System-Information/` | OS, hardware, storage, and network audit (`system-overview.md`, `hardware-configuration.md`, `network-configuration.md`) |
| `02-Environment-Customisation/` | Observed services, lab tooling, and setup rationale (`tools-and-services.md`, `configuration-details.md`) |
| `03-System-Hardening/` | UFW firewall, targeted security package upgrades, and `sshd_config` `0600` permissions (`hardening-1.md` to `hardening-3.md`) |
| `04-Validation/` | Firewall, network/DNS, and `/etc/shadow` privilege boundary checks (`validation-results.md`) |
| `05-Recovery/` | Local `.tar.gz` config backup, restore steps, and VMware snapshot scope (`recovery-procedure.md`) |
| `06-Active-Directory-Lab/` | AD lab architecture, LLMNR/Net-NTLMv2/Hashcat notes, and mitigations (`lab-architecture.md`, `attack demonstration.md`, `mitigation-and-validation.md`) |
| `07-Change-Log/` | Chronological record of host changes and verification (`change-log.md`) |
| `Screenshots/` | Supporting screenshots for hardening, validation, recovery, and lab notes |

## Highlights Implemented
* **Hardening (3/3):** Enabled `ufw` (`deny incoming`, `allow outgoing`, `deny routed`, `allow 22/tcp`), applied targeted `--only-upgrade` updates to core security packages (`ca-certificates`, `openssh-server`, `openssl`, `sudo`), and locked `/etc/ssh/sshd_config` to `0600`.
* **Validation (3/3):** Verified active `ufw` rules, `wlan0`/`vmnet1`/`vmnet8`/DNS status, and non-root `Permission denied` enforcement on `/etc/shadow`.
* **Recovery:** Created `~/kali-lab-backup/kali-hardening-configs.tar.gz` and documented restoration plus VMware snapshot boundaries.
* **Active Directory Lab Notes:** Documented isolated lab architecture (`MARVEL.local`), LLMNR poisoning, Responder Net-NTLMv2 capture, Hashcat mode `5600` workflow, and defensive mitigations.

## Scope & Safety Notice
All Active Directory concepts, attack notes, and defensive controls belong strictly to authorised, isolated lab learning. VM disk images (`.vmdk`), VM snapshots, private keys, and unredacted sensitive credentials or identifiers are excluded.
