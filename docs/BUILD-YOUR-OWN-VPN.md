# Complete Blueprint: Deploying Your Own Private VLESS Cloud Proxy Server

A comprehensive engineering guide to deploying, hardening, and maintaining your own high-speed, private VLESS (REALITY or TLS) proxy gateway on Linux cloud infrastructure, integrated with **cbproxy**.

---

## Table of Contents
1. [Architecture Overview](#1-architecture-overview)
2. [Prerequisites & VPS Options](#2-prerequisites--vps-options)
3. [Step 1: Provisioning the Cloud VPS](#step-1-provisioning-the-cloud-vps)
4. [Step 2: Server Security, Firewall & Kernel Tuning (BBR)](#step-2-server-security-firewall--kernel-tuning-bbr)
5. [Step 3: Installing 3X-UI (Xray Management Panel)](#step-3-installing-3x-ui-xray-management-panel)
6. [Step 4: Configuring the VLESS Inbound (REALITY or TLS)](#step-4-configuring-the-vless-inbound-reality-or-tls)
7. [Step 5: Connecting Your cbproxy Client](#step-5-connecting-your-cbproxy-client)
8. [Step 6: Mobile Client Setup (Android & iOS)](#step-6-mobile-client-setup-android--ios)
9. [Step 7: High-Availability & Security Best Practices](#step-7-high-availability--security-best-practices)

---

## 1. Architecture Overview

```text
+-------------------------------------------------------------+
|                     Client Device (Linux)                   |
|  [Chrome / Terminal / Antigravity / VS Code]                |
|             |                                               |
|             v (Local Inbound: HTTP 10809 / SOCKS5 10808)    |
|       Local cbproxy / Xray-Core Engine                      |
|  (Encrypts into VLESS REALITY/TLS, Chrome uTLS fingerprint) |
+-------------------------------------------------------------+
                              |
                              v (Encrypted TLS 1.3 over Port 443)
+-------------------------------------------------------------+
|              Intermediate Network / Gateway                 |
|  - Destination Port: 443 (Standard HTTPS)                   |
|  - TLS Handshake   : Valid TLS 1.3 ClientHello              |
+-------------------------------------------------------------+
                              |
                              v
+-------------------------------------------------------------+
|                Your Private Cloud VPS                       |
|  3X-UI / Xray-Core Daemon (Port 443)                        |
|  - Authenticates Client UUID & X25519 Key                   |
|  - Unwraps outer TLS transport                              |
|  - Forwards traffic to destination (GitHub, Google, etc.)   |
+-------------------------------------------------------------+
                              |
                              v
+-------------------------------------------------------------+
|                     Target Web Endpoints                    |
+-------------------------------------------------------------+
```

---

## 2. Prerequisites & VPS Options

| Provider | Typical Free / Entry Tier | Specs | Notes |
| :--- | :--- | :--- | :--- |
| **Oracle Cloud (OCI)** | Always Free (`E2.1.Micro` / `A1.Flex`) | 1–4 vCPU, 1–24 GB RAM, **10 TB/mo Egress** | `$0/month` forever within Always Free limits |
| **Hetzner Cloud** | Entry Cloud (`CX23` / `CAX11`) | 2 vCPU, 4 GB RAM, **20 TB Traffic** (EU) | Excellent IP reputation and network stability |
| **RackNerd / KVM Promo** | Annual Budget VPS (US) | 1 vCPU, 1 GB RAM, 1–2 TB Traffic | Low-cost annual promotional plans |
| **Operating System** | Ubuntu `20.04` / `22.04` / `24.04` LTS | 64-bit x86 or ARM | Clean minimal image recommended |

---

## Step 1: Provisioning the Cloud VPS

1. Create a Linux instance (Ubuntu LTS) in a region close to you or supported by your target services.
2. Assign a **Public IPv4 address** (leave IPv6 disabled if your cloud subnet does not support clean IPv6 routing).
3. Download and store your SSH private key securely (`chmod 600 your-key.key`).
4. In your cloud provider's firewall (**Security List** / Cloud Firewall), open:
   - **TCP `22`**: SSH administration
   - **TCP `443`**: VLESS REALITY/TLS proxy traffic
   - *(Optional)* **TCP `80`**: Only needed if issuing Let's Encrypt domain certificates for standard TLS.
   - *(Recommended)* Keep admin panel port **`2053` closed** to the public internet and access it exclusively via an encrypted **SSH tunnel**.

---

## Step 2: Server Security, Firewall & Kernel Tuning (BBR)

Log in to your server:
```bash
ssh -i /path/to/your-key.key ubuntu@YOUR_SERVER_IP
```

### 1. Enable 1 GB Swap & TCP BBR Congestion Control
Enabling **BBR** significantly improves throughput and latency over wireless/mobile connections:

```bash
# Add 1 GB swapfile (recommended on 1 GB RAM instances)
sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo "/swapfile none swap sw 0 0" | sudo tee -a /etc/fstab

# Enable BBR congestion control
echo "net.core.default_qdisc=fq" | sudo tee -a /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

### 2. Configure OS Firewall
- **Standard Ubuntu (`ufw`):**
  ```bash
  sudo apt update && sudo apt install -y curl socat ufw
  sudo ufw default deny incoming
  sudo ufw default allow outgoing
  sudo ufw allow 22/tcp
  sudo ufw allow 443/tcp
  sudo ufw --force enable
  ```
- **Oracle Cloud (OCI) Ubuntu Images (`iptables` note):**
  OCI Ubuntu images include a default `REJECT` rule in `iptables` ahead of `ufw`. Insert Port `443` before the `REJECT` rule and persist it:
  ```bash
  sudo iptables -L INPUT -n --line-numbers
  sudo iptables -I INPUT 5 -m state --state NEW -p tcp --dport 443 -j ACCEPT
  sudo netfilter-persistent save
  ```

---

## Step 3: Installing 3X-UI (Xray Management Panel)

[3X-UI](https://github.com/MHSanaei/3x-ui) is an actively maintained open-source panel for managing Xray-core inbounds, clients, and traffic telemetry.

Run the official installer:
```bash
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
```

*(Note: On IPv4-only VMs where `curl` stalls resolving `raw.githubusercontent.com` over IPv6, add `ipv4` to `~/.curlrc` and `/root/.curlrc` before running the installer.)*

Save the generated credentials (`Username`, `Password`, `Port`, `WebBasePath`).

### Securely Access the Panel via SSH Tunnel
From your local machine, forward port `2053` over SSH (no need to expose `2053` publicly):
```bash
ssh -N -L 2053:127.0.0.1:2053 -i /path/to/your-key.key ubuntu@YOUR_SERVER_IP
```
Open `http://127.0.0.1:2053/<YOUR_WEB_BASE_PATH>` in your local browser.

---

## Step 4: Configuring the VLESS Inbound (REALITY or TLS)

### Option A: VLESS + REALITY (Recommended — No Domain Required)
REALITY uses X25519 key verification and negotiates genuine TLS 1.3 handshakes with a target site, eliminating the need for your own domain or SSL certificate renewals.

1. Inside 3X-UI → **Inbounds** → **Add Inbound**:
   | Field | Value | Notes |
   | :--- | :--- | :--- |
   | **Remark** | `Codebro-Private` | Custom tunnel label |
   | **Protocol** | `vless` | High-performance stateless transport |
   | **Port** | `443` | Standard HTTPS port |
   | **Client Flow** | `xtls-rprx-vision` | Eliminates TLS-in-TLS signatures |
   | **Network** | `tcp` | Raw TCP transport |
   | **Security** | `reality` | Modern TLS 1.3 stealth transport |
   | **Dest (Target)** | `example.com:443` | Target TLS 1.3 + H2 capable site |
   | **Server Names (SNI)** | `example.com` | Must match Dest domain |
   | **uTLS** | `chrome` | Browser fingerprint |
2. Click **Get New Cert** (generates X25519 `privateKey` and `publicKey`), add a random `shortId`, and save.
3. Click **`⋮` → Export All URLs** (ensure **External Proxy** or **Public IPv4 Override** is set to `YOUR_SERVER_IP` if accessing the panel via `127.0.0.1` SSH tunnel).

### Option B: VLESS + Standard TLS (Custom Domain)
If using your own domain (`vpn.yourdomain.com`) with an A record (`DNS Only` / Proxy OFF):
1. Open Port `80` temporarily to issue a Let's Encrypt certificate via `x-ui` or `acme.sh`.
2. Set **Security** to `tls`, attach your certificate, and export the `vless://` link.

---

## Step 5: Connecting Your cbproxy Client

On your Linux workstation:

```bash
# Import the exported vless:// link (supports both REALITY and TLS)
cbproxy import "YOUR_EXPORTED_VLESS_LINK"

# Start the daemon and configure GNOME, Shell, and IDEs
cbproxy on

# Verify active status and external IP
cbproxy status
```

Expected output:
```text
:: CONNECTION STATUS ::
   [Daemon]     : Active (Running: cbproxy)
   [Public IP]  : <YOUR_SERVER_IP> (Routed via Proxy Tunnel)
```

---

## Step 6: Mobile Client Setup (Android & iOS)

- **Android:** Install **v2rayNG** or **NekoBox** → tap `+` → **Import config from Clipboard** → tap Connect.
- **iOS:** Install **V2Box** or **Streisand** → tap **+** → **Import from Clipboard** → toggle Connect.

---

## Step 7: High-Availability & Security Best Practices

1. **Private Access Only:** Restrict client UUIDs to yourself and trusted individuals with per-client traffic limits in 3X-UI.
2. **Keep Admin Ports Private:** Never leave `2053` open to `0.0.0.0/0` without HTTPS; use the SSH tunnel (`ssh -N -L 2053:127.0.0.1:2053 ...`).
3. **Avoid Public Torrents:** Never route public P2P/torrent traffic through cloud VPS providers to avoid DMCA/abuse suspension.
4. **Separate Personal/Business Domains:** Prefer VLESS REALITY (no domain) or a dedicated domain rather than exposing production SaaS or portfolio domains in public Certificate Transparency logs.

---
*Maintained by CodebroAI Software Studio — Technical Documentation.*
