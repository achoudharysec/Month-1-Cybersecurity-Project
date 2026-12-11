# Month 1 Cybersecurity Mini-Project: Penetration Testing Lab on Kali Linux

## Project Overview
This repository documents a personal cybersecurity lab configured on **Kali Linux Rolling 2026.3** for **Penetration Testing / Offensive Security** alongside an existing isolated **Active Directory** lab environment built during TCM Security's *Practical Ethical Hacking* training. It covers base system documentation, environment customisation, three implemented system-hardening changes, three configuration validations, a recovery procedure, Active Directory lab architecture and security notes, and a configuration change log.

## Repository Structure
- `01-System-Information/` — OS, hardware, storage, and network configuration (`system-overview.md`, `hardware-configuration.md`, `network-configuration.md`)
- `02-Environment-Customisation/` — Installed tools, running services, and customisation rationale (`tools-and-services.md`, `configuration-details.md`)
- `03-System-Hardening/` — Three implemented hardening improvements with before/after states and verification (`hardening-1.md`, `hardening-2.md`, `hardening-3.md`)
- `04-Validation/` — Three configuration validations with expected vs. observed results (`validation-results.md`)
- `05-Recovery/` — Local configuration backup archive, restoration procedure, and VM snapshot scope (`recovery-procedure.md`)
- `06-Active-Directory-Lab/` — Active Directory lab overview, attack concepts/notes, and defensive mitigations (`lab-architecture.md`, `attack-demonstration.md`, `mitigation-and-validation.md`)
- `07-Change-Log/` — Chronological log of actual changes made (`change-log.md`)

## Scope & Safety Notice
All Active Directory concepts, attack workflows, and defensive controls documented here apply strictly to authorised, isolated lab learning. Sensitive data—including VM disk images (`.vmdk`), VM snapshots, credentials/hashes, private keys, and unredacted personal identifiers—is excluded from this repository.