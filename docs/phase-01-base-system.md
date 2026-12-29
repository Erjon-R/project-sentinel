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

## Installation Image Verification

### Integrity Check
Before creating the installation media, I verified the integrity of the Debian ISO downloaded from `https://www.debian.org/distrib/`.

After the download, I calculated the SHA-256 hash using PowerShell:

```powershell
Get-FileHash .\debian-13.7.0-amd64-netinst.iso -Algorithm SHA256
```

The calculated SHA-256 hash was:

```text
A7EF94AC2FB9A7FEC454552ABD629B7CC9D5155C886165A45649F5CE6167E355
```

![Debian ISO SHA-256 Hash Check](./assets/phase-01-iso-sha256.png)

Comparing this value with the official `SHA256SUMS` file published by Debian confirmed that the hashes matched and the file was not altered during download.

However, a matching checksum alone does not prove authenticity. An attacker able to replace both the ISO and the checksum file could still make the values match. To verify authenticity as well, the next step was to verify the cryptographic signature of the checksum file.

---

## Preparing GnuPG

Since I am working on Windows, I installed **Gpg4win** (`https://www.gpg4win.org/`) to verify the OpenPGP signature. Before installing Gpg4win, I also verified the installer itself.

### Integrity Check of Gpg4win
I calculated the SHA-256 hash of the downloaded installer using PowerShell and compared it with the value published by Gpg4win. The hashes matched.

### Authenticity Check of Gpg4win
I verified the Windows Authenticode signature of the installer:

- **Subject:** `g10 Code GmbH`
- **Issuer:** `GlobalSign GCC R45 CodeSigning CA 2020`
- **Validity:** 05 June 2025 – 05 June 2028

Windows displays the SHA-1 fingerprint in the certificate dialog. I additionally calculated the SHA-256 fingerprint of the signing certificate locally via PowerShell:

```powershell
$file = ".\gpg4win-5.1.1.exe"
$sig = Get-AuthenticodeSignature $file
$cert = $sig.SignerCertificate
$sha256 = [System.Security.Cryptography.SHA256]::Create()
($sha256.ComputeHash($cert.RawData) | ForEach-Object { $_.ToString("X2") }) -join ":"
```

Calculated SHA-256 certificate fingerprint:

```text
CD:56:16:B8:EE:4C:F0:EB:90:45:7E:14:E9:89:2A:6E:BC:26:B5:D3:66:59:03:EE:13:CF:1E:CE:79:70:0E:2A
```

![Gpg4win Certificate SHA-256 Fingerprint](./assets/phase-01-gpg4win-cert.jpg)

The calculated fingerprint matched the value published by Gpg4win. All checks passed:
- SHA-256 hash of the installer matched
- Authenticode signature was valid
- Certificate subject and issuer matched expected values
- Locally calculated SHA-256 certificate fingerprint matched

---

## Authenticity Check of the Debian Checksum

Debian provides a detached OpenPGP signature (`SHA256SUMS.sign`) for the `SHA256SUMS` file.

First verification attempt:

```powershell
gpg --verify .\SHA256SUMS.sign .\SHA256SUMS
```

GnuPG reported that the signature was created with key ID `DF9B9C49EAA9298432589D76DA87E80D6294BE9B`, which was not yet available locally.

I downloaded the Debian CD signing public key from Debian's official verification page and inspected its fingerprint **before** importing it:

```powershell
gpg --show-keys --fingerprint .\key-DA87E80D6294BE9B.txt
```

Fingerprint:

```text
DF9B 9C49 EAA9 2984 3258 9D76 DA87 E80D 6294 BE9B
```

After confirming the fingerprint matched the value published by Debian, I imported the public key and repeated the verification:

```powershell
gpg --import .\key-DA87E80D6294BE9B.txt
gpg --verify .\SHA256SUMS.sign .\SHA256SUMS
```

![Debian GPG Signature Verification](./assets/phase-01-gpg-verify.png)

GnuPG reported a valid signature from `Debian CD signing key <debian-cd@lists.debian.org>`.

> **Note:** GnuPG warns that the key is not locally marked as trusted. This refers to GnuPG's local web-of-trust model, not an invalid signature—the key's identity was independently verified via its fingerprint against Debian's official website.

### Verification Chain

```text
Debian CD signing key
        |
        | fingerprint checked against Debian
        v
SHA256SUMS.sign
        |
        | valid OpenPGP signature
        v
SHA256SUMS
        |
        | SHA-256 comparison
        v
Debian ISO
```

---

## First Boot and Network Verification

After installing Debian in headless mode (no GUI) and booting from the internal SSD, I verified the local user, hostname (`sentinel-edge`), and network configuration.

The server received an IPv4 address (`192.168.x.x`) via DHCP and uses `192.168.x.x` as its default gateway.

I verified network connectivity in three steps:

1. **Local network (gateway):**
   ```bash
   ping -c 3 <default-gateway>
   ```
2. **Internet routing (without DNS):**
   ```bash
   ping -c 3 1.1.1.1
   ```
3. **DNS resolution:**
   ```bash
   ping -c 3 debian.org
   ```

All three tests completed successfully with 0% packet loss, confirming local connectivity, Internet routing, and DNS resolution.

---

## SSH Access

During installation, OpenSSH server was installed so `sentinel-edge` can be administered headless.

From the Windows management PC, I initiated the first SSH connection:

```powershell
ssh <admin-user>@<server-ip>
```

Before accepting the unknown ED25519 host key, I verified the fingerprint locally on `sentinel-edge`:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub -E sha256
```

The fingerprint matched the one shown by the SSH client, so I accepted it and stored it in `known_hosts`.

I also confirmed the SSH service status and listening socket:

```bash
systemctl status ssh
# -> active (running)

ss -tln | grep ':22'
# -> listening on TCP port 22 (IPv4 and IPv6)
```

For additional verification, I checked the handshake using verbose mode (`ssh -vvv <admin-user>@<server-ip>`).

---

## Result

Phase 1 (`v0.1`) is complete. `sentinel-edge`:
- Boots verified, minimal headless Debian from the internal SSD
- Has working Ethernet connectivity, routing, and DNS resolution
- Runs OpenSSH with a verified ED25519 host key
- Can be administered remotely without a monitor or keyboard

Ready for **Phase 2a** (`nftables` default-drop baseline firewall) and **Phase 2b** (WireGuard VPN).
