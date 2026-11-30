# hcaptcha-configs

A single plain-text list, `hcaptchaCONFIGS.txt`, containing eight Trojan-over-WebSocket share links (`trojan://...@www.hcaptcha.com:443`, `path=/assignment`, `security=tls`). Each line carries a label such as FLOKI, PEOPLE, XFINITY, PARI, YAS, LION or PANDA with `@TheVPNMethod` tags; the `host`/`sni` query parameters point at other domains. One label (PARI) is duplicated.

## Use

Copy a line into a Trojan-capable client that supports WebSocket + TLS. There is no code, package manifest or build step in the repo — it only stores the link list.

## Status

Static list with no validator, updater or provenance notes; entries may be stale or invalid. MIT licensed — the license covers the repository text, not any third-party endpoint the links reference.
