# NiceServer releases

Installers for 服务器小助手 (NiceServer). The source code lives in a separate private repository.

Each release `vX.Y.Z` has three files:

- `NiceServer-X.Y.Z-win-x64.msi`: the per-user Windows installer
- `NiceServer-X.Y.Z.manifest.json`: version, file name, size and SHA-256 of the installer
- `NiceServer-X.Y.Z.manifest.sig`: an Ed25519 signature of the manifest

Installed copies (1.2.0 and later) check this repository for new releases. Before installing anything, they verify the signature against the public key built into the app, then check the installer's size and SHA-256 against the manifest.

Release signing key fingerprint (first 16 hex digits of the SHA-256 of the raw public key): `d27ac9326315048b`

## Installing by hand

Download the `.msi` and double-click it. Copies on 1.0.0 or 1.1.0 need to do this once; after that, updates install automatically when the app closes. To check a download, compare the installer's SHA-256 with the `sha256` value in the manifest:

```powershell
(Get-FileHash .\NiceServer-X.Y.Z-win-x64.msi -Algorithm SHA256).Hash
```
