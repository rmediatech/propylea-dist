# 🏛️ Propylea

<p align="center">
  <a href="https://rmediatech.com"><img src="https://img.shields.io/badge/lineage-4E428019A109578B-00e5ff.svg" alt="Sovereign Lineage: 4E428019A109578B" /></a>
  <img src="https://img.shields.io/badge/Language-Pure%20Rust-orange.svg" alt="Pure Rust" />
  <img src="https://img.shields.io/badge/Crucible%20Tests-85%2F85%20Passed-brightgreen.svg" alt="Crucible Tests" />
  <img src="https://img.shields.io/badge/Memory%20Footprint-%3C%2015%20MB-blue.svg" alt="Memory" />
  <img src="https://img.shields.io/badge/Decoy%20Trap-%3C%2015%20ns-yellow.svg" alt="Decoy Trap" />
  <a href="https://github.com/rmediatech/propylea-dist/releases/tag/v0.9.3"><img src="https://img.shields.io/badge/Release-v0.9.3-green.svg" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-blue.svg" alt="Platform: Linux | Windows" />
  <img src="https://img.shields.io/badge/Arch-x86__64-blueviolet.svg" alt="Arch: x86_64" />
  <img src="https://img.shields.io/badge/License-MIT%20OR%20Apache--2.0-blueviolet.svg" alt="License" />
</p>

<p align="center">
  <img src="assets/propylea_emblem.svg" alt="Propylea Mathematical Emblem" width="190" />
</p>

```text
   ____                               __              
  / __ \_________  ____  __  ______  / /__  ____ _    
 / /_/ / ___/ __ \/ __ \/ / / / / _ \/ / _ \/ __ `/    
/ ____/ /  / /_/ / /_/ / /_/ / /  __/ /  __/ /_/ /     
\/    \/   \____/ .___/\__, /_/\___/_/\___/\__,_/      
               /_/    /____/                           
  Sovereign L7 Reverse Proxy & Perimeter Defense Gate
```

**Propylea** is an ultra-low-memory L7 reverse proxy, multi-domain SNI TLS multiplexer, and active perimeter defense gateway compiled into a single standalone static binary (`< 15 MB` RAM footprint, zero external runtime dependencies, zero mandatory cloud).

---

## ⚡ Key Capabilities

* **Multi-Domain SNI TLS & HTTP/2 Termination:** Terminates TLS 1.2/1.3 (`rustls`) with ALPN (`h2`, `http/1.1`), automatic HTTP $\to$ HTTPS redirection, WebSocket upgrades, and ACME HTTP-01 challenge passthrough.
* **Sub-Microsecond Perimeter Defense:** Evaluates ingress paths, query strings, and headers against SQLi, path traversal (`../`), SSRF metadata probes, SSTI, NoSQL injection, and automated scanner signatures before traffic ever touches upstream backends.
* **TLS `JA4`, HTTP `JA4H` & Passive HTTP/2 `SETTINGS` Fingerprinting:**
  * Computes `x-ja4-fingerprint`, real-version `x-ja4h-fingerprint` (`ge20` for HTTP/2, `ge11` for HTTP/1.1), and passive `x-h2-fingerprint` (`SETTINGS` + `WINDOW_UPDATE`), while scrubbing spoofed ingress headers.
  * Detects browser `User-Agent` spoofing lacking RFC 8701 TLS `GREASE` signatures (`PROPYLEA-TLS-SPOOF`).
  * Enforces explicit `blocked_ja4_fingerprints` and `blocked_ja4h_fingerprints` blocklists in `[security]`.
* **Persistent Subnet Quarantine & IPC:** Autonomous SQLite-backed quarantine persistence with live Unix Domain Socket control (`propylea unban` / status).
* **SIEM & Alerting Integration:** Optional RFC 5424 Syslog/CEF output and webhook alerts (Slack, Discord, SIEM).

---

## 📦 Pre-Built Sovereign Binaries (`v0.9.3`)

Single standalone binaries compiled with zero cloud tracking and zero external dependencies. Dual-signed with OpenPGP detached signatures (`SOVEREIGN-SIGN-01`):

| Operating System | Architecture | Target Triplet | Pre-Built Binary | Detached Signature | SHA-256 Digest |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Linux (Static Musl)** | `x86_64` | `x86_64-unknown-linux-musl` | [**`propylea-0.9.3-x86_64-unknown-linux-musl`**](https://github.com/rmediatech/propylea-dist/releases/download/v0.9.3/propylea-0.9.3-x86_64-unknown-linux-musl) | [`.asc`](https://github.com/rmediatech/propylea-dist/releases/download/v0.9.3/propylea-0.9.3-x86_64-unknown-linux-musl.asc) | [`.sha256`](https://github.com/rmediatech/propylea-dist/releases/download/v0.9.3/propylea-0.9.3-x86_64-unknown-linux-musl.sha256) |
| **Windows** | `x86_64` | `x86_64-pc-windows-gnu` | [**`propylea-0.9.3-x86_64-pc-windows-gnu.exe`**](https://github.com/rmediatech/propylea-dist/releases/download/v0.9.3/propylea-0.9.3-x86_64-pc-windows-gnu.exe) | [`.asc`](https://github.com/rmediatech/propylea-dist/releases/download/v0.9.3/propylea-0.9.3-x86_64-pc-windows-gnu.exe.asc) | [`.sha256`](https://github.com/rmediatech/propylea-dist/releases/download/v0.9.3/propylea-0.9.3-x86_64-pc-windows-gnu.exe.sha256) |

> 🔑 **Cryptographic Provenance Verification (`SOVEREIGN-SIGN-01`)**:  
> All release binaries and [`SHA256SUMS`](https://github.com/rmediatech/propylea-dist/releases/download/v0.9.3/SHA256SUMS) manifests are cryptographically signed using the sovereign release key (`RMediaTech LLC <support@rmediatech.com>`, Key ID: `4E428019A109578B`).  
> Verify provenance:
> ```bash
> curl -sSL https://raw.githubusercontent.com/rmediatech/propylea-dist/main/SOVEREIGN_RELEASE_KEY.asc | gpg --import
> gpg --verify SHA256SUMS.asc SHA256SUMS
> sha256sum -c propylea-0.9.3-x86_64-unknown-linux-musl.sha256
> ```

---

## 🚀 60-Second Quickstart

### 1. Download & Verify Binary
```bash
curl -fsSL -o propylea \
  https://github.com/rmediatech/propylea-dist/releases/download/v0.9.3/propylea-0.9.3-x86_64-unknown-linux-musl
chmod +x propylea
./propylea --version
```

### 2. Generate a Local SAN TLS Certificate (Testing)
```bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem \
  -days 365 -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

### 3. Create `propylea.toml`
```toml
[server]
http_bind = "0.0.0.0:8080"
https_bind = "0.0.0.0:8443"

[security]
enable_defense = true
persist_quarantine = true
trusted_cidrs = ["192.0.2.0/24"]
blocked_ja4_fingerprints = []
blocked_ja4h_fingerprints = []

[[routes]]
domains = ["localhost", "app.example.com"]
upstreams = ["127.0.0.1:3000"]
cert = "./cert.pem"
key = "./key.pem"
```

### 4. Run Propylea
```bash
./propylea serve --config ./propylea.toml
```

---

## 📦 Verified Downloads, Companions & Wire Receipts

* **OS-Auto-Detected Signed Binaries:** Grab dual-signed (`4E428019A109578B`) Linux Musl & Windows `.exe` builds—plus optional `sovereign-telemetry` (`v0.2.1`) and `sovereign-ledger` (`v0.3.0`) CLI companions—at [rmediatech.com/downloads](https://rmediatech.com/downloads).
* **Live `scapy` Wire-Fuzzing Receipts (`v0.9.3`):** Verified against 1-byte TCP split SQLi (`Broken pipe`), malformed/duplicate-GREASE `ClientHello` (TLS fatal alert), HTTP/2 Rapid Reset (`CVE-2023-44487`), and `TE.TE` / `CL.TE` request smuggling (`400`/`301`, `0` smuggled requests reaching upstream) while legitimate TLS traffic continued at `200 OK`.

---

## 📄 Security & Licensing

* See [SECURITY.md](SECURITY.md) for vulnerability disclosure policy.
* Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).
