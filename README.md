<p align="center"><a href="https://smileloveme.net/"><img src="./assets/studio-hero-banner.png" alt="SmileLoveMe Studio" width="100%" /></a></p>

# SmileLoveMe Studio — Official Windows Release Hub

Official distribution, SHA-256 verification ledger, and documentation hub for **[Nature21](https://smileloveme.net/nature21/)** and **[SaverPlanet](https://smileloveme.net/saverplanet/)** — 100% free, zero-admin Windows 10 & 11 (64-bit) desktop utilities by **[SmileLoveMe Studio](https://smileloveme.net/)**.

## Current Verified Releases (Clean x64)

| Application | Version | Size | Direct Download (Always Latest) | SHA-256 Checksum |
|---|---|---|---|---|
| **Nature21** | `v2.0.17` | `50.09 MB` | [Download Nature21](https://smileloveme.net/get/nature21/) | `cbe836d80e9d0648e1af91c9b3ced26a294573500b11973c5e59b61272580055` |
| **SaverPlanet** | `v2.1.11` | `50.55 MB` | [Download SaverPlanet](https://smileloveme.net/get/saverplanet/) | `b0967873da017677ba8a0bedf52af8ffd069d28a03384f5a67831d36d0fd896b` |

Mirrored installers are also attached directly to [GitHub Releases](https://github.com/smileloveme/smileloveme-studio/releases) and indexed in our official Scoop bucket ([`scoop-smileloveme`](https://github.com/smileloveme/scoop-smileloveme)).

## Install via Scoop

```powershell
scoop bucket add smileloveme https://github.com/smileloveme/scoop-smileloveme
scoop install nature21 saverplanet
```

## Verify Installer SHA-256 on Windows

```powershell
Get-FileHash .\Nature21-2.0.17-Desktop-Win64-Setup.zip -Algorithm SHA256
Get-FileHash .\SaverPlanet-2.1.11-Desktop-Win64-Setup.zip -Algorithm SHA256
```

Compare the output against the checksums above or the live ledger at [https://smileloveme.net/app-releases/](https://smileloveme.net/app-releases/).

## Key Highlights

### Nature21 `v2.0.17`
- **4K UHD Multi-Monitor Wallpapers:** Curated nature, dark OLED, NASA Space, fine art, and personal folder collections with per-monitor assignment and per-tab auto-shuffle schedules.
- **Adaptive Windows 11 Accent Tint:** Harmonizes desktop accents with each active wallpaper automatically.
- **30,000+ Global FM Radio & Ambient Mixer:** Stream worldwide FM stations with 4 EQ presets and layer local rain, ocean, or forest focus audio.
- **20-20-20 Eye-Care & Pomodoro Focus:** Gentle non-intrusive floating Live Bar reminders, 4-7-8 breathing timer, and ~9 MB Deep Tray Hibernate.

### SaverPlanet `v2.1.11`
- **24/7 Eco Power Autopilot & Smart Game Guard:** Automatically reduces idle desktop wattage by 15-30 W while instantly restoring full clocks during fullscreen games and heavy renders.
- **Tri-Vendor Non-Admin Thermals:** Live NVIDIA (`nvidia-smi`), AMD Ryzen/Radeon APU (`atiadlxx.dll`), Intel Iris Xe/Arc/Core Ultra (`ControlLib.dll`), ACPI/PDH, and NVMe S.M.A.R.T. sensors with zero UAC prompts.
- **Used-PC Buyer Forensics Studio:** 23 ms Win32 Battery IOCTL wear/cycle count, SMBIOS Type 16/17 soldered vs. socketed RAM slot detection, EDID display panel audit, dead-pixel & 68-key keyboard tests, and offline HTML inspection reports.
- **Safe Non-Admin Cleanup:** Reclaims temporary caches and manages per-user startup apps without touching protected system files or triggering admin prompts.

## Windows 11 Technical Guides

- [How to Check Used PC Hardware & Laptop Battery Health on Windows 11 (Dell, HP & Lenovo)](https://smileloveme.net/check-used-pc-battery-health-windows-11/)
- [Best 4K Dual-Monitor Wallpapers & 20-20-20 Eye-Care Setup for Windows 11](https://smileloveme.net/4k-dual-monitor-wallpapers-eye-care-windows-11/)
- [How to Reduce Desktop PC Power Usage & Heat on Windows 11 Without Losing FPS](https://smileloveme.net/reduce-pc-power-usage-cooling-windows-11/)
- [How to Check CPU & GPU Temperature on Windows 11 Without Admin or BIOS](https://smileloveme.net/check-cpu-gpu-temp-windows-11-without-admin/)
- [How to Check If Laptop RAM Is Soldered or Upgradeable on Windows 11](https://smileloveme.net/check-soldered-ram-slots-windows-11/)
- [Best Free Lightweight 4K Wallpaper Apps for Windows 11 (Low RAM Alternatives)](https://smileloveme.net/best-free-lightweight-wallpaper-apps-windows-11/)
- [How to Check NVMe SSD Health & Test Fake USB Flash Drives on Windows 11](https://smileloveme.net/check-ssd-health-fake-usb-drive-windows-11/)
- [Best Free Global FM Radio & Ambient Rain Focus Apps for Windows 11](https://smileloveme.net/best-free-internet-radio-ambient-focus-app-windows-11/)

## Support & Feedback

- **Bug Reports & Feature Requests:** Open an issue in this repository or contact us at [https://smileloveme.net/contact/](https://smileloveme.net/contact/).
- **Privacy Policy:** [https://smileloveme.net/privacy-policy/](https://smileloveme.net/privacy-policy/)
- **Full Changelog & Checksums:** [https://smileloveme.net/app-releases/](https://smileloveme.net/app-releases/)
