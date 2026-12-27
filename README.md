# Sogundogoji Desktop Releases

Official compiled desktop installers and SHA-256 verification checksums for **Sogundogoji** — local-first, zero-custody Stacey Burke price-action trading software.

- **Web Portal & Licensing:** https://sogundogoji-web.vercel.app
- **Downloads:** See [Releases](https://github.com/Kulier/sogundogoji-releases/releases)

## Security & Verification

All releases include a SHA256SUMS.txt file so you can verify installer integrity before running:

``powershell
Get-FileHash .\Sogundogoji.Setup.1.0.0.exe -Algorithm SHA256
``

Sogundogoji executes 100% locally on your machine. Broker API keys stay encrypted in your OS Keychain and never leave your computer.