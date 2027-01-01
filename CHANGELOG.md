# 📋 Propylea Public Distribution Changelog

All notable public releases and security capabilities for **Propylea** (`propylea`) are documented here.

## [Unreleased] - 2027-01-01

* **`propylea check` TLS SNI/SAN Parity**: `check` now runs the same `rustls` SNI/SAN validation (`ResolvesServerCertUsingSni`) as `serve`, rejecting CN-only certificates lacking `subjectAltName` before deployment (`85/85` tests passing, verified in an isolated clean-room testbed).

## [0.9.3] - 2026-12-23

* **Non-root `quarantine_db` / `control_socket` fallback**: Previously, `resolved_quarantine_db()` and `resolved_control_socket()` only checked `Path::is_dir()`. If `/var/lib/propylea` or `/run/propylea` existed on a box as `root`-owned and you ran `propylea` as a regular user without setting `quarantine_db`, SQLite opened read-only and failed every ban write (`attempt to write a readonly database`). Both now probe actual directory writability and fall back to `$HOME/.local/share/propylea/` / `$XDG_RUNTIME_DIR`.
* **JSON/form body inspection fix (`phylax` 0.7.3)**: Large JSON fields (like base64 payloads) no longer trip the 8 KB query-string URI length guard while keeping full SQLi/XSS/SSRF checks intact.
* **What we threw at it**: `84/84` unit/crucible tests + `clippy -D warnings` clean; hit a live Ubuntu VM running `propylea` from Kali with `nikto`, 100 concurrent `slowhttptest` slowloris connections, and `scapy` malformed TLS `ClientHello` packets while legitimate `180 KB` POSTs continued returning `200 OK`.
* **Live 5G cellular relay catch & fix (sanitized)**: Running a mobile client over real 5G cellular (`NET_CELLULAR -> TRY_WAN_HTTPS_GATEWAY` to `edge.example.com`) surfaced a `404` on a newly added `/api/v1/interrupt` barge-in endpoint because the upstream relay router hadn't mounted it alongside `/api/v1/interact`. Fixed the route parity, re-verified `401` on bad tokens and `200 OK` on valid tokens (`192 ms` sensor poll, `~5.9s` end-to-end reverse-tunnel roundtrip). Dual-signed Musl/Windows binaries (`4E428019A109578B`) plus optional `sovereign-telemetry` (`v0.2.1`) and `sovereign-ledger` (`v0.3.0`) companions are published at `https://rmediatech.com/downloads`.

## [0.9.2] - 2026-12-19 (HTTP/2 SETTINGS Fingerprinting, Real-Version JA4H & JA4/JA4H Blocklists)

* **Passive HTTP/2 `SETTINGS` & `WINDOW_UPDATE` Fingerprinting:** Added lossless inspection of decrypted `h2` prefaces and initial `SETTINGS` + `WINDOW_UPDATE` frames, emitting canonical `x-h2-fingerprint` upstream while scrubbing spoofed client headers.
* **Real-Version `JA4H` Fingerprinting:** Propagates true negotiated HTTP version (`HTTP/2.0`, `HTTP/1.1`, `HTTP/1.0`, `HTTP/3.0`) into `x-ja4h-fingerprint` (`ge20` vs `ge11`).
* **Explicit `JA4` & `JA4H` Blocklist Enforcement:** Added `blocked_ja4_fingerprints` and `blocked_ja4h_fingerprints` in `[security]`, with automatic subnet quarantine and stealth `404` deflection.
* **Verification:** `80/80` Crucible tests, `clippy -D warnings`, and cross-OS wire verification across Linux (`Alpine musl`, `Arch`, `Ubuntu`, `Kali`) and Windows.

## [0.9.1] - 2026-12-13 (L7 Body Inspection)

* Added bounded L7 request body inspection for `POST`/`PUT`/`PATCH` payloads before upstream forwarding.

## [0.9.0] - 2026-12-04 (Perimeter Defense Hardening & Multi-OS Binaries)

* Hardened L7 payload inspection, TLS `ClientHello` `GREASE` verification, and dual-signed standalone Linux/Windows binaries (`4E428019A109578B`).
