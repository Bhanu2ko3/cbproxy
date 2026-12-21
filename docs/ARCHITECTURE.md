# cbproxy — Technical Architecture & Reference Guide

**CodebroAI `cbproxy`** is a rootless, zero-overhead Linux CLI proxy controller and multi-protocol Xray/V2Ray configuration engine. This document details its internal architecture, 3-layer system routing design, supported URL specifications, security boundaries, and troubleshooting procedures.

---

## 1. Design Philosophy

Most Linux proxy clients fall into two extremes:
- **Heavy Desktop GUIs / Web Daemons:** Electron or Qt applications consuming 100–350 MB of background RAM or running privileged system services.
- **Barebone Engine Binaries:** Raw `xray` / `v2ray` binaries that require manual JSON authoring and repetitive `gsettings` / `export http_proxy` / IDE edits on every connect and disconnect.

`cbproxy` bridges this gap with a minimal Bash + Python CLI controller running strictly in **user-space** with zero background GUI bloat.

---

## 2. XDG Directory & Service Layout

During installation (`./setup.sh`), `cbproxy` adheres to standard Linux XDG directories so no root privileges are needed during daily operation:

| Component | Path | Purpose |
| :--- | :--- | :--- |
| **CLI Controller** | `~/.local/bin/cbproxy` | Executable & sourced shell controller |
| **Active Config** | `~/.config/cbproxy/config.json` | Generated Xray/V2Ray client JSON configuration |
| **Source URI Backup** | `~/.config/cbproxy/vless.txt` | Most recently imported URI |
| **Runtime State Flag** | `~/.config/cbproxy/.proxy_active` | Presence marker synced across shell sessions |
| **Systemd Unit** | `~/.config/systemd/user/cbproxy.service` | Rootless user daemon using systemd `%h` specifier |

### Systemd User Unit Template
Using the `%h` specifier ensures portability across any Linux username without hardcoded home paths:

```ini
[Unit]
Description=CodebroAI cbproxy Daemon
After=network.target

[Service]
Type=simple
ExecStart=/path/to/xray-or-v2ray run -c %h/.config/cbproxy/config.json
Restart=on-failure
RestartSec=3

[Install]
WantedBy=default.target
```

---

## 3. Automated 3-Layer System Routing

Running `cbproxy on` or `cbproxy off` atomically coordinates three independent routing layers across your Linux desktop session:

```text
+-------------------------------------------------------------------+
|                        cbproxy on / off                           |
+-------------------------------------------------------------------+
   |                          |                          |
   v                          v                          v
[Layer 1: Desktop]    [Layer 2: Shell Tabs]     [Layer 3: Code IDEs]
GNOME gsettings       ~/.bashrc PROMPT_COMMAND   IDE settings.json
org.gnome.system.proxy http_proxy / HTTPS_PROXY  Antigravity / Code
   |                          |                          |
   +--------------------------+--------------------------+
                              |
                              v
       [ Local Loopback Listeners: 127.0.0.1:10809 / 10808 ]
                              |
                              v
         [ systemd --user cbproxy.service (Xray-core) ]
```

### Layer 1: Desktop & Browsers (`gsettings`)
- Sets `org.gnome.system.proxy mode` to `'manual'` on `cbproxy on` (HTTP/HTTPS routed to `127.0.0.1:10809`) and resets to `'none'` on `cbproxy off`.
- Routes Chromium, Google Chrome, Firefox (when set to system proxy), and GNOME applications automatically.

### Layer 2: Cross-Terminal Environment Sync (`~/.bashrc`)
- `cbproxy` is aliased in `~/.bashrc` as `source $HOME/.local/bin/cbproxy`, enabling immediate environment mutation in the current shell.
- Injects and unsets both lowercase and uppercase variables:
  - `http_proxy`, `https_proxy`, `HTTP_PROXY`, `HTTPS_PROXY` → `http://127.0.0.1:10809`
  - `all_proxy`, `ALL_PROXY` → `socks5://127.0.0.1:10808`
- **Multi-Tab Sync (`_cbproxy_sync_env`):** `setup.sh` installs a `PROMPT_COMMAND` hook in `~/.bashrc` that checks `~/.config/cbproxy/.proxy_active`. When `cbproxy off` is run in one terminal tab, other open tabs automatically drop `127.0.0.1:10809` on their next prompt instead of getting stuck with dead proxy variables.

### Layer 3: Developer IDEs (`settings.json`)
- Dynamically updates user settings JSON for:
  - `~/.config/Antigravity IDE/User/settings.json`
  - `~/.config/Code/User/settings.json`
  - `~/.config/VSCodium/User/settings.json`
- Sets `"http.proxy": "http://127.0.0.1:10809"` and `"http.proxySupport": "on"` when active, and removes both keys cleanly on disconnect (`cbproxy off`), along with `systemctl --user set-environment` / `unset-environment`.

---

## 4. Multi-Protocol & Transport Support

`cbproxy import "<URL>"` embeds a Python URI parser that translates shareable links into Xray-core v26+ JSON configurations:

### Supported Schemes
1. **`vless://`**
   - **Standard TLS (`security=tls`):** Supports custom `sni`, `fp` (uTLS fingerprint, default `chrome`), `alpn`, `vcn` (`verifyPeerCertByName`), and `pcs` (`pinnedPeerCertSha256`).
   - **VLESS REALITY (`security=reality`):** Supports `pbk` (X25519 public key), `sid` (shortId), `spx` (spiderX), `sni`, `fp`, and `flow` (e.g. `xtls-rprx-vision`).
2. **`vmess://`**
   - Decodes Base64 JSON payloads (`add`, `port`, `id`, `aid`, `net`, `tls`, `sni`, `host`, `fp`, `alpn`).
3. **`trojan://`**
   - Password-authenticated TLS/REALITY transport over standard HTTPS ports.

### Supported Transport Networks (`type=`)
- `tcp` (Raw TCP / XTLS-Vision)
- `ws` (WebSocket with `path` and `Host` header)
- `grpc` (gRPC with `serviceName`)

---

## 5. Security Model

- **Loopback-Only Binding:** Inbound `socks` (`10808`) and `http` (`10809`) listeners bind strictly to `127.0.0.1`. External devices on your LAN or Wi-Fi cannot reach your local proxy ports.
- **No Sudo Required Daily:** All lifecycle commands (`on`, `off`, `status`, `import`, `restart`) operate inside user-space (`systemctl --user`).
- **Modern Certificate Validation:** Compatible with Xray-core v26+ (`pinnedPeerCertSha256` / `verifyPeerCertByName` / REALITY X25519 verification), avoiding deprecated `allowInsecure` flags.
- **Secret Exclusion:** `.gitignore` blocks active configurations (`config.json`, `vless.txt`), runtime flags (`.proxy_active`), local SSH keys (`.keys/`, `*.key`, `*.pem`), and private guides (`PRIVATE-GUIDE.md`, `*.local.md`) from version control.

---

## 6. CLI Reference & Diagnostics

```text
USAGE:
    cbproxy [COMMAND] [OPTIONS]

COMMANDS:
    on, start          Start daemon & apply GNOME + Shell + IDE routing
    off, stop          Stop daemon & revert all 3 layers to direct connection
    status             Show systemd daemon status and verified public exit IP
    import <URL>       Parse vless://, vmess://, or trojan:// URL & rebuild config
    restart            Restart active proxy daemon
    update, upgrade    Self-update cbproxy to the latest GitHub release & migrate config
    version, -v        Show installed version
    help, -h, --help   Show command help
```

### Troubleshooting Commands

```bash
# Check user daemon status and recent connection logs
systemctl --user status cbproxy
journalctl --user -u cbproxy -n 50 --no-pager

# Validate generated config.json syntax with the core engine
xray run -test -c ~/.config/cbproxy/config.json

# Verify current shell proxy environment variables
env | grep -i proxy

# Verify direct ISP connectivity bypassing any proxy
curl --noproxy '*' -s https://ipinfo.io/json
```
