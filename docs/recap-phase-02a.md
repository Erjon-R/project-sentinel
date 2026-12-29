# Project Sentinel – Recap & Lessons Learned (Status: Phase 2a)

This document serves as a concise reference summarizing the architecture, concepts, and steps completed on **`sentinel-edge`**.

> **Security Note:** This file intentionally contains **no** real private IP addresses, passwords, MAC addresses, or cryptographic keys. The placeholder `<MSI_IP>` is used for the management workstation.

---

## 1. Core Concepts & Architecture

### What Is an Edge Node?
An **Edge Node** operates directly at the edge of the network—close to the data being monitored.
- **Advantages:** Low latency, independent of cloud/internet connectivity, and sensitive raw telemetry stays within the local network.
- **In Project Sentinel:**
  - **Sentinel Edge Node (`sentinel-edge`):** Fujitsu FUTRO S940n (4 GB RAM, headless Debian). Runs **24/7** for firewalling (`nftables`), VPN (WireGuard), IDS (Suricata), event processing, and SQLite storage.
  - **Sentinel AI Node:** MSI GF63 laptop. Runs **on demand** for local LLM inference (Ollama / Qwen3 4B) to avoid overloading the edge node's 4 GB RAM budget.

### The 3 Chains in `nftables`
Every network packet traverses one of three hooks in Linux firewalling:
1. **`input`** – Packets destined for `sentinel-edge` *itself* (e.g., SSH login attempts).
2. **`output`** – Packets generated *by* `sentinel-edge` leaving the host (e.g., `apt` updates, SSH replies, potential data exfiltration).
3. **`forward`** – Packets *routed through* `sentinel-edge` (relevant once the node acts as a VPN gateway or router between network segments).

### Loopback Interface (`lo` / `127.0.0.1`)
- A **purely virtual network interface** with no physical cable.
- Used by local processes on the same host to communicate internally.
- **Important:** When applying a `default drop` policy in `nftables`, `lo` **must** be explicitly allowed (`iif lo accept` / `oif lo accept`), otherwise internal system communication breaks.

### Stateful Firewalling (`ct state`)
`nftables` tracks connection states (*Connection Tracking*):
- **`established,related`:** Active, already-permitted connections and their associated packets. Placing this rule early keeps an *active* SSH session alive while modifying rules for *new* connections.
- **`invalid`:** Malformed packets or packets not belonging to a valid connection state (often signs of errors or port scans). Dropped **before** service `accept` rules.
- **Note:** `ct state` does *not* detect brute-force login attempts—that is handled by rate limiting, IDS (Suricata), and Python event correlation.

---

## 2. Hardware & Interfaces (`sentinel-edge`)

| Interface | Description |
| :--- | :--- |
| **`lo`** | Virtual loopback interface (`127.0.0.1`) for internal communication |
| **`eno1`** | Physical NIC (current LAN / management access) |

- **DHCP Reservations (TP-Link Router):** Both `sentinel-edge` and the MSI GF63 have **static DHCP reservations** configured on the router. This allows restricting SSH strictly to `<MSI_IP>` without risking a lockout due to IP changes.

---

## 3. Useful Reference Commands

### Network & System
- `ip -br a` – Compact overview of all network interfaces (`lo`, `eno1`, link state `UP`).
- `su -` – Switch to the `root` shell (prompt changes from `$` to `#`).
- `exit` (or `Ctrl + D`) – Exit `root` shell or SSH session.
- `groups` – Show group memberships for the current user (e.g., `sudo`).

### Users & Privileges (`sudo`)
- `apt update && apt install -y nftables sudo` – Install `nftables` and `sudo` on a minimal Debian setup (as `root`).
- `usermod -aG sudo sentinelops` – Add user `sentinelops` to the `sudo` group *(requires logging out and back in to take effect)*.

### Inspecting & Backing Up `nftables`
- `sudo systemctl status nftables` – Check firewall service status (`active (exited)` and `enabled` after setup).
- `sudo /usr/sbin/nft list ruleset` – Display the currently active ruleset.
- `sudo cp /etc/nftables.conf /etc/nftables.conf.bak` – Create a backup of the original configuration in `/etc/`.
- `ls -l /etc/nftables*` – Verify both original and backup files side by side.
- `sudo cat /etc/nftables.conf` – Print the contents of the configuration file.

### Live Firewall Drop Monitoring
- `sudo journalctl -k -f | grep "nftables-drop"` – Stream live kernel log entries for dropped packets.
- `sudo journalctl -k -f -n 0 | grep "nftables-drop"` – Stream *only new* drop events, ignoring historical logs.

---

## 4. Lessons Learned

1. **Minimal Debian omits `sudo` by default:** If `which sudo nft` returns nothing, switch to `root` via `su -`, install the packages, and add the user to the `sudo` group.
2. **Group changes require a fresh login:** `usermod -aG sudo sentinelops` does not apply to the *current* SSH session—run `exit` and reconnect.
3. **Defense in Depth on `eno1`:** Even though the router blocks inbound internet traffic on port 22, SSH on `sentinel-edge` is additionally restricted to `<MSI_IP>` (and will later be moved behind WireGuard).
4. **Rule ordering matters:** Rules are evaluated top to bottom. `policy drop;` catches everything not explicitly permitted by an earlier rule.
5. **Never activate a firewall without a safety net:** Before permanently enabling a new ruleset, always:
   - Create a backup (`/etc/nftables.conf.bak`),
   - Validate syntax (`nft -c -f /etc/nftables.conf`),
   - Plan a timed auto-rollback until a *new* SSH login succeeds.
6. **LAN broadcast/multicast noise:** With a `default drop` policy and catch-all logging, normal local network broadcasts/multicasts appear in the logs. Rate limiting (`limit rate 5/minute`) prevents log flooding on the edge node.

---

## 5. Completed Baseline & Next Step
- **Completed (Phase 2a):** Persistent `nftables` `input`-chain baseline active and verified (`policy drop`, `iif lo accept`, `ct state established,related accept`, `ct state invalid drop`, SSH restricted to `<MSI_IP>` on `eno1`, rate-limited drop logging at `5/minute`). Positive test (MSI GF63) and negative tests (MacBook SSH & ICMP) passed.
- **Next Step (Phase 2b):** Install and configure **WireGuard VPN** for encrypted remote management and adapt the `nftables` ruleset accordingly.
