# Security Policy — JUSPINDER Browser

Security and user trust are core foundations of **JUSPINDER Browser** by **JUSPINDER AI**.

## Core Security Architecture

- **Hardware-Backed Password Vault:** AES-256-GCM encryption protected by Windows Hello (Desktop) and Android Keystore / Biometrics (Mobile).
- **Live SSL Certificate Inspector:** Inspect full X.509 issuer, validity, and SHA-256 / SHA-1 fingerprints directly from the address bar.
- **Per-Site Controls & Third-Party Cookie Toggle:** Granular control over Camera, Microphone, Location, Notifications, Clipboard, Pop-ups, and Third-Party Cookies.
- **Encrypted DNS-over-HTTPS:** Built-in support for AdGuard DNS and Cloudflare 1.1.1.1.
- **Hardened Official Builds:** Official releases are signed and distributed exclusively via verified JUSPINDER AI channels.

## Reporting a Vulnerability

If you discover a security issue or vulnerability in JUSPINDER Browser or `juspinderbrowser.sbs`, please **do not disclose it publicly in an open GitHub Issue**.

Instead, report it privately via our official Support & Security Desk:
- **Security & Contact Hub:** https://juspinderbrowser.sbs/contact
- **Security Architecture Overview:** https://juspinderbrowser.sbs/security

Please include clear reproduction steps, affected platform (Windows or Android), and build version so our team can investigate and patch promptly.
