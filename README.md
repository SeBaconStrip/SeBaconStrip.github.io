# SeBaconStrip.github.io

GitHub Pages user site. Its only real job: host the **Tesla Fleet API** third-party
public key so Tesla can verify domain ownership during partner registration.

- Key served at: `https://sebaconstrip.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem`
- `.nojekyll` disables Jekyll so the dot-folder `.well-known/` is published.
- This is a **public** EC (secp256r1) key — safe to expose. The matching **private**
  key lives only in the TeslaData collector and is never committed.

## Setup

1. Push this repo as `SeBaconStrip.github.io` (public).
2. GitHub repo settings → Pages → deploy from `main` branch, root.
3. Verify: open the key URL above; it must return the PEM as plain text.
