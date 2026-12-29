# Phase 2a – `nftables` Baseline Firewall (`v0.2a`)

## Objective
Establish a stateful, default-drop baseline firewall on `sentinel-edge` (`eno1`) to minimize the attack surface, restrict SSH management access strictly to the dedicated management workstation (`<MSI_IP>`), and enable rate-limited kernel logging for dropped packets.

> **Security Note:** This public document intentionally excludes private IP addresses, MAC addresses, credentials, and raw sensitive logs. Placeholders such as `<MSI_IP>` are used throughout.

---

## Baseline Architecture & Interfaces

| Interface | Role |
| :--- | :--- |
| **`lo`** | Virtual loopback interface (`127.0.0.1`) for internal host communication |
| **`eno1`** | Physical NIC (LAN / management access) |

- **Static DHCP Reservations:** Configured on the router for both `sentinel-edge` and the MSI GF63 management workstation (`<MSI_IP>`) so SSH access rules remain reliable without risking lockout from dynamic IP changes.
- **Privilege Baseline:** Installed `nftables` and `sudo` on the minimal Debian setup; added management user `sentinelops` to the `sudo` group.
- **Safety Backup:** Saved the original configuration to `/etc/nftables.conf.bak` prior to making any changes.

---

## Firewall Policy (`table inet filter`)

The `input` and `forward` chains enforce a strict **`policy drop`**, while `output` remains `policy accept` for baseline operations.

### Rule Ordering in `chain input`
Rules are evaluated strictly top to bottom:
1. **`iif "lo" accept`** – Permits internal loopback traffic so local services on `sentinel-edge` continue functioning.
2. **`ct state established,related accept`** – Keeps already-established sessions (including the active SSH connection) alive during rule updates.
3. **`ct state invalid drop`** – Drops malformed or out-of-state packets before they reach service rules.
4. **`iifname "eno1" ip saddr <MSI_IP> tcp dport 22 accept`** – Restricts inbound SSH strictly to the management workstation on `eno1`.
5. **`limit rate 5/minute burst 5 packets log prefix "nftables-drop: " flags all`** – Logs dropped inbound packets with rate limiting to prevent log flooding on the 4 GB RAM edge node.

### Sanitized Ruleset (`/etc/nftables.conf`)

```nft
#!/usr/sbin/nft -f

flush ruleset

table inet filter {
        chain input {
                type filter hook input priority filter; policy drop;

                # Allow internal loopback traffic
                iif "lo" accept

                # Allow established and related connections
                ct state established,related accept

                # Drop invalid packets
                ct state invalid drop

                # Allow SSH only from the management node on eno1
                iifname "eno1" ip saddr <MSI_IP> tcp dport 22 accept

                # Rate-limited logging for dropped packets
                limit rate 5/minute burst 5 packets log prefix "nftables-drop: " flags all
        }
        chain forward {
                type filter hook forward priority filter; policy drop;
        }
        chain output {
                type filter hook output priority filter; policy accept;
        }
}
```

---

## Deployment & Safety Workflow

To prevent accidental SSH lockouts, the ruleset was deployed using a three-step safety net:

1. **Syntax Check (non-destructive):**
   ```bash
   sudo /usr/sbin/nft -c -f /etc/nftables.conf
   ```
2. **Timed Auto-Rollback Test:**
   ```bash
   sudo sh -c '/usr/sbin/nft -f /etc/nftables.conf && sleep 60 && /usr/sbin/nft flush ruleset'
   ```
   Verified in a second terminal that a *new* SSH login succeeded before cancelling the rollback timer.
3. **Persistence & Verification:**
   ```bash
   sudo systemctl enable --now nftables
   sudo systemctl restart nftables
   sudo /usr/sbin/nft list ruleset
   ```

![nftables Active Ruleset](./assets/phase-02a-nftables-ruleset.png)

---

## Verification & Logging Tests

- **Positive Test (MSI GF63):** SSH connections from `<MSI_IP>` on `eno1` succeeded immediately after activating the ruleset.
- **Negative Tests (MacBook):** Unpermitted inbound ICMP (`ping`) and SSH attempts from another LAN host were silently dropped by `policy drop` and recorded in the kernel journal.
- **Live Log Inspection:**
  ```bash
  sudo journalctl -k -f | grep "nftables-drop"
  ```

![nftables Drop Log](./assets/phase-02a-nftables-drop-log.png)

---

## Lessons Learned

- **Minimal Debian defaults:** `sudo` and `nftables` may not be preinstalled; switch via `su -` to install them and add the user to the `sudo` group (re-login required).
- **Typo troubleshooting via logs:** Live kernel drop logs quickly expose mismatched source IPs when troubleshooting blocked management traffic.
- **LAN broadcast/multicast noise:** With `policy drop` and catch-all logging, harmless local broadcasts (e.g., UDP port `20002` discovery packets) appear in the log. Rate limiting (`5/minute`) protects disk and RAM on `sentinel-edge`.
- **Future refinement:** In Phase 3/4, consider silently dropping harmless LAN broadcast/multicast traffic before the log rule to improve signal-to-noise ratio.

---

## Result

Phase 2a (`v0.2a`) is complete. `sentinel-edge` runs a persistent, stateful `default-drop` `nftables` baseline firewall with SSH restricted to `<MSI_IP>` and verified rate-limited drop logging.

Ready for **Phase 2b – WireGuard VPN Setup**.
