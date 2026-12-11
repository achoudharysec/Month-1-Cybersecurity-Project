# Environment Customisation Details

Rather than building a new base system from scratch, this project documents the existing dual-boot Kali + Windows laptop setup and isolated VMware/Active Directory lab environment.

- **Dual-Boot & Virtualisation Layout:** Kali Linux Rolling 2026.3 runs natively on physical hardware alongside Windows, using VMware host-only (`vmnet1`) and NAT (`vmnet8`) networks for isolated lab traffic while keeping vulnerable lab targets off the home network and public internet.
- **Service Preservation:** Database (`postgres` on loopback), container (`containerd` on loopback), logging (`systemd-journald`), and network services were preserved intentionally where needed for tooling and system operation.
- **Note-Taking Workflow:** Obsidian Markdown notes were used to organise Active Directory concepts, attack chains, and defensive controls before consolidating sanitised documentation into GitHub.