# Phase 1 – Base System & OS Installation (`v0.1`)

## Objective
Establish a verified, minimal, headless Linux foundation on low-power edge hardware (`sentinel-edge`) to serve as the dedicated 24/7 security monitoring node.

---

## Hardware & Role
- **Device:** Fujitsu FUTRO S940n (4 GB RAM)
- **Hostname:** `sentinel-edge`
- **Operating System:** Debian (minimal, headless, no GUI)
- **Role:** Always-on firewalling (`nftables`), VPN (WireGuard), IDS (Suricata), event processing, SQLite storage, and alerting (separated from on-demand AI inference on the MSI GF63 management node).

---

## Supply-Chain & Integrity Verification
Before installation, all downloads and verification tools were cryptographically validated to ensure authenticity and prevent tampering:
1. **Debian ISO Image:** Downloaded the official installation image and verified its **SHA-256 checksum**.
2. **Gpg4win Tooling:** Verified the installer's **SHA-256 checksum**, **Windows Authenticode signature**, and **certificate fingerprints** prior to use.
3. **OpenPGP Signature Check:** Verified the checksum file against the **official Debian GPG signing key** to confirm authenticity before creating the installation medium.

---

## Installation & Baseline Setup
- Installed Debian in **headless mode** (no graphical desktop environment) to minimize the attack surface and conserve the 4 GB RAM budget.
- Configured the system hostname as `sentinel-edge`.
- Initialized English technical documentation (`Sentinel, Documentation.docx`) to prepare for a public GitHub portfolio.

---

## Verification & Outcomes
- System boots cleanly into a minimal headless Debian environment.
- Confirmed ready for **Phase 2a** (`nftables` default-drop baseline firewall) and **Phase 2b** (WireGuard VPN).
