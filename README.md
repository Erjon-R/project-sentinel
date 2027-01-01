
# Project Sentinel

**AI-assisted Network & OT Security Monitoring** built on a modular two-node architecture.
---
> Documentation structure and English proofreading assisted by AI; all configurations, commands, and troubleshooting reflect my own hands-on implementation.

> **Security Note:** This public repository intentionally excludes private IP addresses, credentials, cryptographic keys, and raw sensitive logs. Placeholders such as `<MSI_IP>` are used in sanitized configurations and documentation.

---

## Architecture Overview

| Node | Hardware | OS / Runtime | Role |
| :--- | :--- | :--- | :--- |
| **Sentinel Edge Node (`sentinel-edge`)** | Fujitsu FUTRO S940n (4 GB RAM) | Debian (headless) | 24/7 firewalling (`nftables`), VPN (WireGuard), IDS (Suricata), event processing, SQLite storage, alerting |
| **Sentinel AI Node** | MSI GF63 | Ollama (Qwen3 4B) | On-demand AI-assisted analysis, threat assessment, and incident reporting |

**Data Pipeline:**
`Network Traffic -> Suricata (IDS) -> Python Event Processing -> Rule-Based Detection & Correlation -> AI-Assisted Analysis -> Threat Scoring -> Alerting & Incident Reporting`

---

## Documentation
* **[PROJECT_STATE.md](./PROJECT_STATE.md)** – Current status, full roadmap, and architecture decisions.
* **[Phase 1 – Base System (`v0.1`)](./docs/phase-01-base-system.md)** – Hardware selection, cryptographic ISO/GPG verification, and headless Debian installation.
* **[Phase 2a – `nftables` Baseline (`v0.2a`)](./docs/phase-02a-nftables-baseline.md)** – Stateful `default-drop` firewall, rate-limited logging, and verification tests.
* **[Recap & Lessons Learned (Phase 2a)](./docs/recap-phase-02a.md)** – Core concepts, reference commands, and key takeaways.
* **[Phase 2b - WireGuard VPN Setup (`v0.2b`)](./docs/phase-02b-wireguard.md)** - Encrypted kernel-space VPN tunnel (`wg0`) with 256-bit post-quantum PSK, `nftables` integration, and SSH-over-VPN access.

---

## Current Status
* **Completed:** Phase 1 (`v0.1`), Phase 2a (`v0.2a` - `nftables` baseline firewall & logging), Phase 2b (`v0.2b` - WireGuard VPN setup)
* **Next:** Phase 3 (`v0.3` - Suricata IDS setup & traffic capture)




