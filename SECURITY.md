# Security

## Report a problem

Please don't describe security problems in a public issue. Use **Security › Report a vulnerability** on this repository. If that isn't available to you, open an issue that only asks for a private contact, with no details.

Only the latest release receives security fixes.

## How updates are protected

- Installers and update files are published only on this repository's Releases page.
- Every release includes `latest.yml.sig.json`, an Ed25519 signature of the version, file names, sizes and SHA-512 hashes. The app verifies it with a public key built into the app before downloading. The signing key never leaves the publisher's computer.
- The downloaded installer must then match the signed SHA-512 before it can install.
- The app never installs an older version over a newer one.

This signature protects updates. It is not Windows Authenticode code signing, so SmartScreen may still warn about a first download.

## Check a download

```powershell
Get-FileHash .\Loop-Studio-Setup-<version>.exe -Algorithm SHA256
```

Compare the result with the SHA-256 in that release's notes.
