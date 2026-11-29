# EdutechzVpn - Windows PC 🚀

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(64--bit)-0078D6?logo=windows&logoColor=white)](https://github.com/Edutechz0/EdutechzVpn-PC-Releases/releases/latest)
[![Latest Release](https://img.shields.io/github/v/release/Edutechz0/EdutechzVpn-PC-Releases?color=00C853&label=Latest%20Version)](https://github.com/Edutechz0/EdutechzVpn-PC-Releases/releases/latest)
[![Compose Multiplatform](https://img.shields.io/badge/UI-Compose%20Multiplatform%20Desktop-4285F4?logo=jetpackcompose&logoColor=white)](https://github.com/JetBrains/compose-multiplatform)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.9.22-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Engines](https://img.shields.io/badge/Engines-Xray%20%7C%20SSH%20%7C%20MasterDNS%20%7C%20SlowDNS%20%7C%20Wintun-FF6D00)](https://github.com/Edutechz0/EdutechzVpn-PC-Releases)

A modern, high-performance, enterprise-grade Windows desktop VPN client built with **Jetpack Compose Multiplatform (Kotlin Desktop)**, **Material 3 Neon Glassmorphism**, **Xray Core**, **MasterDNS**, **SlowDNS (DNSTT)**, and a custom **Go SSH HTTP Injector**.

---

## 📥 Downloads (Latest Release v1.2.13)

| Package Format | Description | Download Link |
|---|---|---|
| **Windows Setup (`.exe`)** | **Recommended** — Full graphical installer with desktop & start menu shortcuts | [⬇️ Download `EdutechzVpn-1.2.13.exe`](https://github.com/Edutechz0/EdutechzVpn-PC-Releases/releases/download/v1.2.13/EdutechzVpn-1.2.13.exe) |
| **Windows MSI (`.msi`)** | Enterprise / silent deployment Windows Installer package | [⬇️ Download `EdutechzVpn-1.2.13.msi`](https://github.com/Edutechz0/EdutechzVpn-PC-Releases/releases/download/v1.2.13/EdutechzVpn-1.2.13.msi) |
| **Portable ZIP (`.zip`)** | Zero-installation standalone package (extract & run anywhere) | [⬇️ Download `EdutechzVpn-1.2.13-portable.zip`](https://github.com/Edutechz0/EdutechzVpn-PC-Releases/releases/download/v1.2.13/EdutechzVpn-1.2.13-portable.zip) |

> **Windows SmartScreen Notice:** Because open community releases are not EV code-signed yet, Windows Defender SmartScreen may display *"Windows protected your PC"* on first launch. Click **More info → Run anyway**, and verify the SHA-256 checksum on the GitHub release page if desired.

---

## 📖 About EdutechzVpn

**EdutechzVpn** is designed from the ground up to solve the challenges of restricted, firewalled, or heavily censored network environments on Windows. Unlike traditional VPNs that rely on a single protocol, EdutechzVpn bundles multiple specialized proxy and tunneling engines into a single unified client with full-system kernel packet capture via the **Wintun** driver.

Whether bypassing deep packet inspection (DPI) with **VLESS Reality**, punching through zero-rated ISP firewalls using **SSH HTTP Payload Injection**, tunneling entire connections over DNS with **MasterDNS** or **SlowDNS (DNSTT)**, or multiplexing multiple nodes in a **Multi-Server Load Balancing Cluster**, EdutechzVpn delivers unmatched flexibility, speed, and privacy.

### 🌟 Key Highlights
- **Full-System Kernel TUN (Wintun)**: Seamlessly routes all Windows apps, browsers, games, and background services through the encrypted tunnel with zero IP/DNS leaks.
- **Universal Configuration Vault (`.evpn`)**: Military-grade AES-256-GCM encrypted profiles protected with PBKDF2-HMAC-SHA256 (RFC 2898 standard).
- **Hardware ID (HWID) Lockdown**: Cryptographic hardware binding prevents unauthorized redistribution of private profiles.
- **Expiry & Quotas Engine**: Supports calendar expiration, active tunnel countdowns, launch limits, data quotas, and burn-after-use single-session profiles.
- **ShareNet / Hotspot Tethering**: Built-in HTTP proxy bridge (`0.0.0.0:10809`) with optional Basic auth shares VPN connectivity with phones, consoles, and other PCs on your local Wi-Fi or hotspot.
- **Server Subscriptions & QR Sync**: Encrypted subscription URL manager with auto-sync, plus QR Code export and instant QR scanning from clipboard screenshots, image files, or screen.
- **Split Tunneling & AdBlock**: Direct bypass rules for custom domains/IPs/CIDRs and built-in ad/tracker blocking (`geosite:category-ads-all`).
- **Seamless Desktop Integration**: One-click `.evpn` file and `evpn://` URI associations, Auto-Connect on Startup, and Start Minimized to System Tray.
- **Real-Time Traffic Stream**: Live upload/download gauges, ping latency testing, and live engine log terminal.

---

## 🛡️ Supported Protocols & Engines

EdutechzVpn features comprehensive support for all major modern tunneling protocols:

| Protocol / Engine | Schemes Supported | Capabilities |
|---|---|---|
| **MasterDNS** | `masterdns://`, `masterdnsvpn://` | DNS-based tunneling with auth encryption, custom upload/download MTU, resolver strategies (Fastest, Random, Round-Robin), TCP & SOCKS5 modes, and SSH chaining. |
| **SlowDNS / DNSTT** | `dnstt://`, `slowdns://` | Obfuscated DNS tunnel over UDP, DoH (DNS-over-HTTPS), and DoT (DNS-over-TLS) with Ed25519 public key authentication. |
| **SSH & Custom Payload** | `ssh://` (Direct, Payload, SSL, Proxy, SlowDNS, MasterDNS) | Custom HTTP injection engine supporting `[instant_split]`, `[rotate=...]`, `Back Query`, `Back Inject`, HTTP Proxy chaining, and SSL/TLS SNI bug hosts. |
| **VLESS (Reality / WS / gRPC)** | `vless://` | Next-gen anti-censorship with XTLS Reality (TLS in TLS elimination), WebSocket, TCP, and gRPC transports. |
| **VMess** | `vmess://` | Full Base64 URI import with WebSocket, TCP, HTTP/2 obfuscation, and multiplexing (Mux). |
| **Trojan** | `trojan://` | Unidentifiable HTTPS-mimicking proxy with WebSocket and gRPC support. |
| **Shadowsocks** | `ss://` | Modern AEAD ciphers (`2022-blake3-aes-128-gcm`, `chacha20-poly1305`, `aes-256-gcm`). |
| **Hysteria 2** | `hysteria2://`, `hy2://` | High-performance UDP tunnel based on customized QUIC, built to overcome extreme packet loss. |
| **WireGuard** | `wireguard://`, `wg://` | Fast, state-of-the-art cryptographic tunnel via Xray WireGuard outbound + Wintun adapter. |
| **OpenVPN** | `ovpn://`, `.ovpn` files | Native OpenVPN 2.6.23 client on Windows using Wintun kernel adapter, `--block-outside-dns`, HTTP proxy chaining, and auto-sanitized profiles. |

---

## ⚡ Multi-Server Load Balancing

EdutechzVpn includes an advanced multi-server load balancing engine that bundles multiple disparate servers into a single high-speed virtual outbound:

- **Round-Robin**: Rotates outbound connections evenly across all nodes.
- **Latency-Based (Fastest)**: Automatically probes latency and routes traffic through the fastest responsive node.
- **Random**: Distributes traffic across all healthy nodes.
- **IP-Hash**: Pins connections to consistent nodes based on destination IP.
- **Cross-Engine Support**: Seamlessly mixes Xray, SSH, Hysteria 2, SlowDNS, and MasterDNS nodes in the same load-balancing cluster.

---

## 💻 Tech Stack & Architecture

```
EdutechzVpn-PC/
├── bin/                             # Embedded Windows native binaries
│   ├── go-ssh-proxy.exe            # Go SSH custom payload & injector engine
│   ├── xray.exe                    # Xray-core (v26.3.27)
│   ├── tun2socks.exe               # High-performance Wintun TUN-to-SOCKS5 bridge
│   ├── wintun.dll                  # Official WireGuard Wintun kernel driver
│   ├── masterdns-client.exe        # MasterDNS protocol tunnel client
│   ├── dnstt-client.exe            # DNSTT SlowDNS tunnel client
│   ├── hysteria.exe                # Hysteria 2 QUIC tunnel engine
│   ├── openvpn.exe                 # OpenVPN 2.6.23 engine (+ OpenSSL 3 & Wintun support)
│   ├── geoip.dat                   # GeoIP routing rules database
│   └── geosite.dat                 # GeoSite domain categorization database
├── desktop/
│   ├── build.gradle.kts            # Compose Multiplatform build & packaging script
│   └── src/main/kotlin/com/edufwesh/edutechzvpn/
│       ├── Main.kt                 # Application lifecycle, system tray, window chrome
│       ├── crypto/
│       │   └── ConfigManager.kt    # RFC 2898 AES-256-GCM vault & multi-format URI parsers
│       ├── engine/
│       │   ├── ProcessManager.kt   # Process supervisor, watchdog & bridge coordinator
│       │   └── V2rayConfigGenerator.kt # Dynamic Xray JSON config generator
│       ├── ui/
│       │   ├── screens/            # HomeScreen, ConfigsScreen, ManualConfigScreen, LogsScreen, SettingsScreen
│       │   └── theme/              # Neon Glassmorphism Material 3 theme
│       └── util/
│           ├── SystemHwidHelper.kt # Stable cryptographically hashed Windows HWID
│           └── LatencyTester.kt    # Multi-threaded ping & ICMP/TCP tester
└── go-ssh-proxy/                    # Go source code for the SSH HTTP injector
```

---

## 🛠️ Building From Source

### Prerequisites
1. **Windows 10 or 11 (64-bit)**
2. **JDK 17** (e.g. Eclipse Temurin or OpenJDK 17)
3. **PowerShell 5.1+**

### 1. Clone the Repository
```powershell
git clone https://github.com/Edutechz0/EdutechzVpn-PC.git
cd EdutechzVpn-PC
```

### 2. Run in Development Mode
```powershell
.\gradlew.bat :desktop:run
```

### 3. Build Standalone Portable Folder
```powershell
.\gradlew.bat :desktop:createDistributable
```
*Output: `desktop/build/compose/binaries/main/app/EdutechzVpn/`*

### 4. Build Windows Installers (`.exe` and `.msi`)
```powershell
.\gradlew.bat :desktop:packageMsi :desktop:packageExe
```
*Output: `desktop/build/compose/binaries/main/msi/` and `desktop/build/compose/binaries/main/exe/`*

---

## 🔒 Security & Privacy

- **Zero Logging Policy**: EdutechzVpn does not collect, log, or transmit any user browsing activity or personal data.
- **DNS Leak Protection**: With Wintun TUN mode enabled, system DNS queries are forced through encrypted upstream resolvers, preventing ISP DNS hijacking.
- **Cryptographic Profile Encryption**: Encrypted `.evpn` profiles use standard PBKDF2-HMAC-SHA256 key derivation with 10,000 iterations and 128-bit authentication tags.

---

## 📄 License
This project is released under the **MIT License**. Third-party binaries (`Xray-core`, `wintun`, `dnstt`, `hysteria`) are licensed under their respective open-source licenses.
