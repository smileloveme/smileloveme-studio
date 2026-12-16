# Security & Verification Policy — SmileLoveMe Studio

## Supported Versions

| Application | Current Supported Version | Status |
|---|---|---|
| **Nature21** | `v2.0.16` | Supported (Windows 10 & 11 x64) |
| **SaverPlanet** | `v2.1.10` | Supported (Windows 10 & 11 x64) |

## Zero-Admin & Zero-Kernel-Driver Architecture

Both **Nature21** and **SaverPlanet** are engineered strictly in Windows user mode:
- **Zero UAC / Administrator Elevation Required:** Installers run per-user under `%LOCALAPPDATA%\Programs\` without requesting elevated system privileges.
- **Zero Ring-0 Kernel Drivers:** Hardware diagnostics (Battery IOCTL, NVMe S.M.A.R.T., SMBIOS Type 16/17, and vendor user-mode APIs such as NVIDIA `nvidia-smi`, AMD `atiadlxx.dll`, and Intel `ControlLib.dll`) operate strictly through official read-only Windows and vendor user-mode interfaces.
- **Reproducible SHA-256 Checksums:** Every official release publishes verifiable SHA-256 hashes at [https://smileloveme.net/app-releases/](https://smileloveme.net/app-releases/).

## Verifying Official Downloads

```powershell
Get-FileHash .\Nature21-2.0.16-Desktop-Win64-Setup.zip -Algorithm SHA256
# Expected: b0a0d92baa5aa1e498fc962bbde0111d83c53c445cbf507ab6c4677cbf908563

Get-FileHash .\SaverPlanet-2.1.10-Desktop-Win64-Setup.zip -Algorithm SHA256
# Expected: ab25b7e406cff9ab56019a34ec354c9dd90be94bd0720389d3180c07f159cf32
```

## Reporting a Security Concern

If you discover a security issue or suspect a tampered installer hosted outside `https://smileloveme.net` or `github.com/trungdungalpha/smileloveme-studio`, please report it privately via [https://smileloveme.net/contact/](https://smileloveme.net/contact/) or email `admin@smileloveme.net`. We respond promptly and publish fixes transparently in our release changelog.
