# Project Sentinel – Project State

* **Last Updated:** 2026-12-29
* **Current Version:** v0.2b (Phase 1 & Phase 2a completed)
* **Active Focus:** Phase 2b – WireGuard VPN & Network Segmentation
* **Repository Visibility Note:** Never commit private IP addresses, credentials, WireGuard keys, SSH keys, or raw sensitive logs.

---

## 1. System Architecture

| Node | Hardware | OS / Runtime | Role |
| :--- | :--- | :--- | :--- |
| **Sentinel Edge Node (`sentinel-edge`)** | Fujitsu FUTRO S940n (4 GB RAM) | Debian (headless, no GUI) | 24/7 network monitoring, firewalling, VPN, IDS, event processing, SQLite storage, alerting |
| **Sentinel AI Node** | MSI GF63 Laptop | Local LLM inference (Ollama, starting with Qwen3 4B) | On-demand AI analysis, incident reporting, threat assessment (does not replace deterministic rules) |

**Target Data Pipeline:**
`Network Traffic -> Suricata (IDS) -> Python Event Processing -> Rule-Based Detection & Correlation -> AI-Assisted Analysis -> Threat Scoring -> Alerting & Incident Reporting`

---

## 2. Milestones & Roadmap

### Phase 1 – Base System (`v0.1`) — COMPLETED
- [x] Select low-power edge hardware (Fujitsu FUTRO S940n)
- [x] Define modular two-node system architecture
- [x] Download Debian installation image and verify SHA-256 checksum
- [x] Verify Gpg4win integrity, Windows Authenticode signature, and certificate fingerprints
- [x] Verify official Debian GPG signing key and OpenPGP signature of checksum file
- [x] Install Debian headless (no GUI) and set hostname `sentinel-edge`
- [x] Initialize English technical documentation (`Sentinel, Documentation.docx`)

### Phase 2 – Network Infrastructure (`v0.2`) — IN PROGRESS
- [x] Configure `nftables` baseline firewall (`default-drop` policy, safe SSH access restricted to `<MSI_IP>` on `eno1`, rate-limited drop logging at `5/minute`)
- [x] Verify firewall behavior and lockout protection (positive test from MSI GF63, negative SSH/ICMP tests from MacBook; see `phase-02a-nftables-baseline.md`)
- [x] Install and configure WireGuard for secure remote access
- [ ] Define network segmentation concept (management, monitoring, lab/OT)
- [ ] Analyze baseline network traffic and routing rules
- [x] Document Phase 2a architecture decisions and sanitized configs

### Phase 3 – Intrusion Detection (`v0.3`)
- [ ] Install and configure Suricata IDS on `sentinel-edge`
- [ ] Configure log output (`eve.json`) and manage rule sets
- [ ] Perform controlled security tests in an isolated lab environment
- [ ] Analyze IDS alerts and inspect attack signatures
- [ ] Document tuning notes and resource usage (4 GB RAM constraint)

### Phase 4 – Event Processing (`v0.4`)
- [ ] Design SQLite database schema for normalized security events
- [ ] Build modular Python parser for Suricata `eve.json` logs
- [ ] Implement event filtering, normalization, and deduplication
- [ ] Automate log ingestion and error handling
- [ ] Add basic unit tests for parsing logic

### Phase 5 – Detection Engineering (`v0.5`)
- [ ] Develop custom detection rules (Suricata & Python-based)
- [ ] Implement multi-event correlation logic
- [ ] Map detections to MITRE ATT&CK techniques
- [ ] Build threat prioritization and scoring logic
- [ ] Reduce false positives through iterative lab testing
- [ ] Implement automated alerting mechanism

### Phase 6 – AI Security Agent (`v1.0`)
- [ ] Set up Ollama on the Sentinel AI Node (MSI GF63)
- [ ] Deploy initial local model (Qwen3 4B)
- [ ] Define structured prompt/input interface from Edge Node to AI Node
- [ ] Implement AI-assisted event interpretation and pattern analysis
- [ ] Automate generation of structured Incident Reports and remediation suggestions
- [ ] Benchmark alternative local models for accuracy and latency

### Phase 7 – AI Security Research
- [ ] Test prompt injection vectors via crafted log entries
- [ ] Evaluate input sanitization and strict data/instruction separation
- [ ] Assess LLM hallucination rates and false threat assessments
- [ ] Review privacy and data minimization for log transfer
- [ ] Harden communication between Edge Node and AI Node

### Phase 8 – Industrial Cybersecurity & OT Security (`v2.0`)
- [ ] Set up isolated OT/ICS lab environment (no production systems)
- [ ] Analyze industrial protocols (Modbus TCP, OPC UA)
- [ ] Define IT/OT network segmentation concept
- [ ] Develop detection rules for anomalous industrial communication
- [ ] Map OT threats to MITRE ATT&CK for ICS
- [ ] Evaluate AI-assisted analysis for industrial incident scenarios

---

## 3. Next Immediate Action
- Start **Phase 2b**: Install and configure **WireGuard VPN** on `sentinel-edge` for encrypted remote management and update `nftables` rules accordingly.

---

## 4. Key Architecture Decisions Log
- **2026-12:** Separated always-on edge node (Debian headless, low power) from on-demand AI node to avoid overloading 4 GB RAM edge hardware.
- **2026-12:** AI layer strictly augments deterministic rule-based detection; security-critical decisions remain rule-based first.
- **2026-12:** All technical documentation and code comments are written in English to prepare for a public GitHub portfolio.
- **2026-12:** Implemented `nftables` with `policy drop` on `input`/`forward` and rate-limited logging (`5/minute`) to prevent log flooding on the edge node while keeping dropped traffic visible.

---

## 5. Open Questions / Blockers
- Confirm exact network segmentation / VLAN layout for future OT/ICS lab integration.
- Decide whether to silently drop noisy LAN broadcast/multicast traffic (e.g., mDNS/SSDP) before the `nftables` log rule in Phase 3/4.
