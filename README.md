# about-this-mac-app

Installer hosting for the credential-free MacExperience About This Mac shell (MDM deploy).

This repository contains **no source code** — only published release assets. The app is
built from the private `alleychris/about-this-mac` repo via `./publish.sh`, which uploads:

- `about-this-mac.zip` — universal (Intel + Apple Silicon) app bundle
- `app-version.json` — version manifest read by the Mosyle Custom Command

The published app contains no credentials. The Shopify Storefront token is supplied at
install time via MDM configuration profile or the Mosyle Custom Command, and read from a
root-owned preference domain at launch.
