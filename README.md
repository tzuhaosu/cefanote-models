# cefanote-models

Static hosting for the CefaNote signed model manifest endpoint.

- `https://models.cefanote.app/v1/manifest.json` — UTF-8 JSON model catalog (local embedded MLX models and official cloud CLI models).
- `https://models.cefanote.app/v1/manifest.json.sig` — detached Ed25519 signature array, `[{"keyID":"k1","signatureBase64":"..."}]`, computed over `CEFANOTE-MANIFEST-V1\n` concatenated with the raw `manifest.json` bytes.

This repository contains only public data: the manifest, its signatures, and the custom-domain `CNAME`. No private keys or other secrets are stored here. Signing is performed offline by the publisher.
