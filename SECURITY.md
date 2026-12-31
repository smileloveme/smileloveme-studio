# Security & Verification Policy — SmileLoveMe Studio

## Supported Versions

| Application | Current Supported Version | Status |
|---|---|---|
| **Nature21** | `v2.1.3` | Supported (Windows 10 & 11 x64) |
| **SaverPlanet** | `v2.2.5` | Supported (Windows 10 & 11 x64) |

## Zero-Admin & Zero-Kernel-Driver Architecture

Both **Nature21** and **SaverPlanet** are engineered strictly in Windows user mode:
- **Zero UAC / Administrator Elevation Required:** Installers run per-user under `%LOCALAPPDATA%\Programs\` without requesting elevated system privileges.
- **Zero Ring-0 Kernel Drivers:** Hardware diagnostics (Battery IOCTL, NVMe S.M.A.R.T., SMBIOS Type 16/17, and vendor user-mode APIs such as NVIDIA `nvidia-smi`, AMD `atiadlxx.dll`, and Intel `ControlLib.dll`) operate strictly through official read-only Windows and vendor user-mode interfaces.
- **Reproducible SHA-256 Checksums:** Every official release publishes verifiable SHA-256 hashes at [https://smileloveme.net/app-releases/](https://smileloveme.net/app-releases/).

## Verifying Official Downloads

```powershell
Get-FileHash .\Nature21-2.1.3-Desktop-Win64-Setup.zip -Algorithm SHA256
# Expected: 25a2424269f3da78f6497d45030691a8a9503b9283b87b6e5dbca9a6c2f2e765

Get-FileHash .\SaverPlanet-2.2.5-Desktop-Win64-Setup.zip -Algorithm SHA256
# Expected: 8caab7f289105214a9afed2aa9a8433ed1654631e26bd7d9c5e21bd7b7727d2b
```

## Reporting a Security Concern

If you discover a security issue or suspect a tampered installer hosted outside `https://smileloveme.net` or `github.com/smileloveme/smileloveme-studio`, please report it privately via [https://smileloveme.net/contact/](https://smileloveme.net/contact/) or email `admin@smileloveme.net`. We respond promptly and publish fixes transparently in our release changelog.
