# HTTPS & TLS, Explained

**Live page:** https://realcyberjay-crypto.github.io/HTTPS_TLS_Explained/

An animated, Apple-style visual explainer of how your browser keeps a conversation private with HTTPS. It starts from the basics of symmetric and asymmetric keys and goes down to every message in the TLS 1.2 and TLS 1.3 handshakes. Updated for TLS 1.3, current certificate-lifetime rules and post-quantum key exchange (December 2026).

Part of the **CyberJay Field Notes** series.

---

## What's inside

**The story**
- **Symmetric encryption:** one shared key, animated between a laptop and a server.
- **Asymmetric encryption:** public and private keys, the classic RSA method, why it was retired, and today's ECDHE.
- **The catch:** an animated man-in-the-middle swapping in a fake public key.
- **Digital certificates:** certificate authorities, root vs intermediate certificates, how to inspect a certificate in Chrome, and why a padlock is not a safety rating.
- **Signatures:** how the browser verifies a certificate chain up to a trusted root.
- **The handshake in seven steps:** a playable TLS 1.3 handshake.

**The deep dive**
- **Every handshake message (interactive):** toggle TLS 1.3 / TLS 1.2, press play to watch the message diagram, and tap any message to see its fields: random values, session IDs, cipher suites, `supported_versions`, `supported_groups`, `key_share`, `signature_algorithms`, SNI, ALPN, CertificateVerify, Finished, NewSessionTicket and more.
- **Cipher suites:** `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` vs `TLS_AES_128_GCM_SHA256` broken into parts, all five TLS 1.3 suites, OpenSSL naming, and what to disable.
- **Who picks what, 1.2 vs 1.3:** how the version, cipher, key exchange, server authentication, tamper check, ALPN and resumption are negotiated, plus both key-derivation schedules.
- **What TLS 1.3 changed:** 1-RTT and 0-RTT, the encrypted certificate, SNI and ECH, HelloRetryRequest, downgrade protection, and the hybrid post-quantum group `X25519MLKEM768`.
- **See it yourself:** `openssl s_client` commands and Wireshark filters.

## Using it

- Open the live link, or download `index.html` and open it in any modern browser. It is a single file.
- Works on desktop and mobile, in light and dark mode, and respects reduced-motion settings.
- Loads the Inter font from Google Fonts when online, and falls back to system fonts offline.

## Accuracy

The content follows the TLS 1.2 and TLS 1.3 specifications, CA/Browser Forum certificate-validity rules (200 days maximum for certificates issued since 15 March 2026), and RFC 10024 for hybrid post-quantum key exchange. Browser and server behaviour varies by version, so check your own environment with the commands on the page.

## Deployment

Hosted on GitHub Pages. The workflow in `.github/workflows/static.yml` deploys on every push to `main`.

---

**Author:** CyberJay · [@Real_CyberJay](https://x.com/Real_CyberJay)
