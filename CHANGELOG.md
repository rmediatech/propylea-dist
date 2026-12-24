# 📋 Propylea Public Distribution Changelog

All notable public releases and security capabilities for **Propylea** (`propylea`) are documented here.

## [0.9.3] - 2026-12-23 (Writable-Path Quarantine Fallback, Phylax v0.7.3 Body-Field Guard & Crucible Hardening)

* **Non-Root Quarantine DB & Control Socket Fallback (`SOVEREIGN-PREFLIGHT-PPF-01`):** `resolved_quarantine_db()` and `resolved_control_socket()` now probe actual directory writability instead of checking `Path::is_dir()` alone. When `/var/lib/propylea` or `/run/propylea` exists as root-owned on a host running `propylea` unprivileged, it falls back cleanly to `$HOME/.local/share/propylea/` / `$XDG_RUNTIME_DIR` instead of opening SQLite read-only.
* **Body-Field Inspection Separation (`phylax v0.7.3`):** Upgraded embedded WAF engine to `phylax v0.7.3` so JSON/form body fields inspect without false-positive query-string syntax collisions.
* **Unified `sovereign-telemetry` v0.2.1 (Schema v3):** Full-field SHA-256 forensic hash sealing and wire/direction metadata (`INBOUND`, `OUTBOUND`, `IPC`).
* **Empirical Verification:** `84/84` unit/crucible tests + `clippy -D warnings` clean; live VM crucible against `nikto`, `slowhttptest` (100 concurrent slowloris conns), and `scapy` malformed TLS `ClientHello` passed with `200 OK` on legitimate `180 KB` POSTs.

## [0.9.2] - 2026-12-19 (HTTP/2 SETTINGS Fingerprinting, Real-Version JA4H & JA4/JA4H Blocklists)

* **Passive HTTP/2 `SETTINGS` & `WINDOW_UPDATE` Fingerprinting:** Added lossless inspection of decrypted `h2` prefaces and initial `SETTINGS` + `WINDOW_UPDATE` frames, emitting canonical `x-h2-fingerprint` upstream while scrubbing spoofed client headers.
* **Real-Version `JA4H` Fingerprinting:** Propagates true negotiated HTTP version (`HTTP/2.0`, `HTTP/1.1`, `HTTP/1.0`, `HTTP/3.0`) into `x-ja4h-fingerprint` (`ge20` vs `ge11`).
* **Explicit `JA4` & `JA4H` Blocklist Enforcement:** Added `blocked_ja4_fingerprints` and `blocked_ja4h_fingerprints` in `[security]`, with automatic subnet quarantine and stealth `404` deflection.
* **Verification:** `80/80` Crucible tests, `clippy -D warnings`, and cross-OS wire verification across Linux (`Alpine musl`, `Arch`, `Ubuntu`, `Kali`) and Windows.

## [0.9.1] - 2026-12-13 (L7 Body Inspection)

* Added bounded L7 request body inspection for `POST`/`PUT`/`PATCH` payloads before upstream forwarding.

## [0.9.0] - 2026-12-04 (Perimeter Defense Hardening & Multi-OS Binaries)

* Hardened L7 payload inspection, TLS `ClientHello` `GREASE` verification, and dual-signed standalone Linux/Windows binaries (`4E428019A109578B`).
