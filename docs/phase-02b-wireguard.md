# Phase 2b - WireGuard VPN Setup (`v0.2b`)

## Objective
Install and configure an encrypted WireGuard VPN tunnel (`wg0`) on `sentinel` so remote SSH administration runs through a key-authenticated tunnel instead of directly over the LAN.

> **Security Note:** All private IP addresses, WireGuard keys, and Preshared Keys are intentionally excluded or replaced with placeholders.

## Why WireGuard?
Because of its headless architecture and our limited RAM (4 GB), I chose WireGuard instead of heavier alternatives like OpenVPN. It runs directly in the Linux kernel, needs almost no resources, and uses modern cryptography (`Curve25519`, `ChaCha20-Poly1305`, `BLAKE2s`). To add an extra symmetric layer on top of `Curve25519`, I also generated a 256-bit Preshared Key (PSK) for post-quantum resistance.

## 1. Installation on `sentinel`
First I installed WireGuard and verified the installed version:

```bash
sudo apt update && sudo apt install -y wireguard
wg --version
```

## 2. Key Directory and Key Generation
Created the WireGuard directory and restricted permissions to `root` only (`700` for the directory, `600` for secret keys/configs, `644` for the public key):

```bash
sudo mkdir -p /etc/wireguard
sudo chmod 700 /etc/wireguard
```

Generated the server keypair and an additional 256-bit Preshared Key (using `umask 077` so secret keys are never briefly world-readable):

```bash
# Private key (stays strictly on sentinel-edge)
sudo sh -c 'umask 077 && wg genkey > /etc/wireguard/server_private.key'

# Public key (derived from private key, safe to share)
sudo sh -c 'wg pubkey < /etc/wireguard/server_private.key > /etc/wireguard/server_public.key'
sudo chmod 644 /etc/wireguard/server_public.key

# Preshared key (256-bit post-quantum protection)
sudo sh -c 'umask 077 && wg genpsk > /etc/wireguard/preshared.key'
```

## 3. Client Setup (MSI)
Installed the official WireGuard client on the MSI GF63 and created an empty tunnel (which automatically generates the client keypair):

```ini
[Interface]
PrivateKey = <CLIENT_PRIVATE_KEY>
Address = 10.x.x.x/32

[Peer]
PublicKey = <SERVER_PUBLIC_KEY>
PresharedKey = <PRESHARED_KEY>
Endpoint = <IP_OF_sentinel>:51820
AllowedIPs = 10.x.x.x/24
```

## 4. Server Configuration (`/etc/wireguard/wg0.conf`)
Configured a dedicated private tunnel subnet (`10.x.x.x/24`) on UDP port `51820`. I deliberately chose this range so it does not collide with the local LAN (`192.168.x.x`) .

```bash
sudo nano /etc/wireguard/wg0.conf
```

```ini
[Interface]
Address = 10.x.x.x/24
ListenPort = 51820
PrivateKey = <SERVER_PRIVATE_KEY>

# Client-Peer (MSI)
[Peer]
PublicKey = <CLIENT_PUBLIC_KEY>
PresharedKey = <PRESHARED_KEY>
AllowedIPs = 10.x.x.x/32
```

Restricted permissions on the config file:

```bash
sudo chmod 600 /etc/wireguard/wg0.conf
```

## 5. Adapting `nftables`
Since `chain input` uses `policy drop`, I added two rules above the rate-limited logging rule in `/etc/nftables.conf`:

```nft
# Allow encrypted WireGuard tunnel traffic on eno1
udp dport 51820 accept

# Allow SSH only after traffic is decrypted and arrives on wg0
iifname "wg0" tcp dport 22 accept
```

On `eno1`, `nftables` only sees the outer encrypted UDP packet (`51820`). Once WireGuard decrypts it, the inner SSH packet enters the firewall a second time via `wg0` with the tunnel source IP (`10.x.x.x`).

Validated syntax and reloaded the firewall:

```bash
sudo /usr/sbin/nft -c -f /etc/nftables.conf && sudo systemctl restart nftables
```

## 6. Activation & Verification
Enabled and started `wg0` on `sentinel-edge`:

```bash
sudo systemctl enable --now wg-quick@wg0
sudo wg show
```

After activating the tunnel on the MSI:
- `sudo wg show` confirmed an active peer and a recent `latest handshake`.
- SSH login through the encrypted tunnel succeeded:

```powershell
ssh XXXXXX@10.x.x.x
```


![WireGuard Active Handshake](./assets/phase-02b-wireguard-status.png)


## Troubleshooting & Lessons Learned
- **`Line unrecognized: 'Ini,TOML'`:** When copying the configuration into `/etc/wireguard/wg0.conf`, a stray header line ended up above `[Interface]`. Removing it immediately resolved the `wg-quick@wg0` startup error.
- **`wg genkey` `umask` warning:** Generating keys without `umask 077` creates files with default permissions before `chmod` runs. Setting `umask 077` inside `sh -c` prevents this.
- **`sudo -c` typo:** Remember to use `sudo sh -c '...'` when shell redirections (`>`, `<`) require root privileges.

## Result
Phase 2b (`v0.2b`) is complete. `sentinel-edge` now accepts SSH administration over an encrypted, PSK-protected WireGuard tunnel (`10.x.x.x`). The existing LAN SSH rule on `eno1` remains enabled as a temporary backup trade-off (availability vs. minimal attack surface) and will be deprecated once VPN-only SSH stability is verified.
