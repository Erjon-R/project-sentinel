# Phase 2a – `nftables` Baseline Firewall (`v0.2a`)

## Objective
Implement a persistent, stateful, `default-drop` baseline firewall on **`sentinel-edge`** (Fujitsu FUTRO S940n, Debian headless) to minimize the attack surface, restrict SSH access strictly to the management workstation (`<MSI_IP>`), and enable rate-limited drop logging for visibility without risking log flooding.

> **Security Note:** All private IP addresses, MAC addresses, and sensitive host identifiers have been replaced with placeholders (e.g., `<MSI_IP>`).

---

## Architecture Decisions
- **Default-Drop Policy:** Both `input` and `forward` chains default to `policy drop` so only explicitly permitted traffic is accepted.
- **Loopback (`lo`) Allowed:** Explicitly permitted to keep internal system communication functional under a `default-drop` policy.
- **Stateful Filtering (`ct state`):**
  - `established,related` allowed early to keep active SSH sessions stable.
  - `invalid` packets dropped before service `accept` rules.
- **Restricted Management Access:** SSH (TCP port 22) is restricted to `<MSI_IP>` on interface `eno1` (backed by static DHCP reservations on the router).
- **Rate-Limited Drop Logging:** Unmatched incoming packets are logged with `limit rate 5/minute` and the prefix `"nftables-drop: "` to provide security visibility while preventing LAN broadcast/multicast noise from flooding the logs.

---

## Sanitized Ruleset (`/etc/nftables.conf`)

```nft
#!/usr/sbin/nft -f

flush ruleset

table inet filter {
    chain input {
        type filter hook input priority filter; policy drop;

        # Allow loopback traffic
        iif lo accept

        # Allow established and related connections
        ct state established,related accept

        # Drop invalid packets
        ct state invalid drop

        # Allow SSH strictly from management workstation
        iifname "eno1" ip saddr <MSI_IP> tcp dport 22 accept

        # Rate-limited logging for all other dropped packets
        limit rate 5/minute log prefix "nftables-drop: " flags all
    }

    chain forward {
        type filter hook forward priority filter; policy drop;
    }

    chain output {
        type filter hook output priority filter; policy accept;
    }
}
