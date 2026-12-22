# Security & Verification Policy — SmileLoveMe Studio

## Supported Versions

| Application | Current Supported Version | Status |
|---|---|---|
| **Nature21** | `v2.0.18` | Supported (Windows 10 & 11 x64) |
| **SaverPlanet** | `v2.2.0` | Supported (Windows 10 & 11 x64) |

## Zero-Admin & Zero-Kernel-Driver Architecture

Both **Nature21** and **SaverPlanet** are engineered strictly in Windows user mode:
- **Zero UAC / Administrator Elevation Required:** Installers run per-user under `%LOCALAPPDATA%\Programs\` without requesting elevated system privileges.
- **Zero Ring-0 Kernel Drivers:** Hardware diagnostics (Battery IOCTL, NVMe S.M.A.R.T., SMBIOS Type 16/17, and vendor user-mode APIs such as NVIDIA `nvidia-smi`, AMD `atiadlxx.dll`, and Intel `ControlLib.dll`) operate strictly through official read-only Windows and vendor user-mode interfaces.
- **Reproducible SHA-256 Checksums:** Every official release publishes verifiable SHA-256 hashes at [https://smileloveme.net/app-releases/](https://smileloveme.net/app-releases/).

## Verifying Official Downloads

```powershell
Get-FileHash .\Nature21-2.0.18-Desktop-Win64-Setup.zip -Algorithm SHA256
# Expected: 0a7cf4da2d859f4892c3a6c11e93957fe77a3a289bc9b0718a30f81b5f3f5477

Get-FileHash .\SaverPlanet-2.2.0-Desktop-Win64-Setup.zip -Algorithm SHA256
# Expected: 4e901902d2542c22d3e530ff62329059049096245bbb2925386681719395d864
```

## Reporting a Security Concern

If you discover a security issue or suspect a tampered installer hosted outside `https://smileloveme.net` or `github.com/smileloveme/smileloveme-studio`, please report it privately via [https://smileloveme.net/contact/](https://smileloveme.net/contact/) or email `admin@smileloveme.net`. We respond promptly and publish fixes transparently in our release changelog.
