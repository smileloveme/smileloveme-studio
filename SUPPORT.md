# Support & Frequently Asked Questions

Need help with **Nature21 (`v2.0.16`)** or **SaverPlanet (`v2.1.10`)**?

## Quick Troubleshooting

- **How do I verify an installer before running it?**
  Run `Get-FileHash <zip-file> -Algorithm SHA256` in PowerShell and compare against [https://smileloveme.net/app-releases/](https://smileloveme.net/app-releases/) or `SECURITY.md`.
- **Does Nature21 or SaverPlanet require Administrator (UAC) rights?**
  No. Both apps install strictly per-user and run 100% in Windows user mode with zero kernel drivers.
- **Why does Windows SmartScreen show an unrecognized publisher notice on newly released versions?**
  SmartScreen builds reputation per installer binary hash over time. Always verify the exact SHA-256 hash matches [https://smileloveme.net/app-releases/](https://smileloveme.net/app-releases/) or install via Scoop / Microsoft WinGet.
- **Can I report a laptop model whose temperature or RAM sensor reads N/A?**
  Yes! Open an [Issue](https://github.com/trungdungalpha/smileloveme-studio/issues) with your laptop brand/model and CPU/GPU name (no personal data needed) and we will inspect adding native user-mode support.

## Official Links

- **Official Website:** [https://smileloveme.net/](https://smileloveme.net/)
- **Contact Form:** [https://smileloveme.net/contact/](https://smileloveme.net/contact/)
- **Direct Always-Latest Downloads:** [Nature21](https://smileloveme.net/get/nature21/) &middot; [SaverPlanet](https://smileloveme.net/get/saverplanet/)
- **Windows 11 Guides:** [https://smileloveme.net/4k-dual-monitor-wallpapers-eye-care-windows-11/](https://smileloveme.net/4k-dual-monitor-wallpapers-eye-care-windows-11/) &middot; [https://smileloveme.net/check-used-pc-battery-health-windows-11/](https://smileloveme.net/check-used-pc-battery-health-windows-11/)
