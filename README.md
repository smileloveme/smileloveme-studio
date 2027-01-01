<p align="center"><a href="https://smileloveme.net/"><img src="./assets/studio-hero-banner.png?v=6" alt="SmileLoveMe Studio" width="100%" /></a></p>

# SmileLoveMe Studio — Official Windows Release Hub

Official distribution, SHA-256 verification ledger, and documentation hub for **[Nature21](https://smileloveme.net/nature21/)** and **[SaverPlanet](https://smileloveme.net/saverplanet/)** — 100% free, zero-admin Windows 10 & 11 (64-bit) desktop utilities by **[SmileLoveMe Studio](https://smileloveme.net/)**.

## Current Verified Releases (Clean x64)

| Application | Version | Size | Direct Download (Always Latest) | SHA-256 Checksum |
|---|---|---|---|---|
| **Nature21** | `v2.1.3` | `50.28 MB` | [Download Nature21](https://smileloveme.net/get/nature21/) | `25a2424269f3da78f6497d45030691a8a9503b9283b87b6e5dbca9a6c2f2e765` |
| **SaverPlanet** | `v2.2.5` | `50.72 MB` | [Download SaverPlanet](https://smileloveme.net/get/saverplanet/) | `8caab7f289105214a9afed2aa9a8433ed1654631e26bd7d9c5e21bd7b7727d2b` |

Mirrored installers are also attached directly to [GitHub Releases](https://github.com/smileloveme/smileloveme-studio/releases) and indexed in our official Scoop bucket ([`scoop-smileloveme`](https://github.com/smileloveme/scoop-smileloveme)).

## Install via Microsoft WinGet or Scoop

```powershell
# Microsoft WinGet (Official)
winget install SmileLoveMe.Nature21
winget install SmileLoveMe.SaverPlanet

# Official Scoop Bucket
scoop bucket add smileloveme https://github.com/smileloveme/scoop-smileloveme
scoop install nature21 saverplanet
```

## Verify Installer SHA-256 on Windows

```powershell
Get-FileHash .\Nature21-2.1.3-Desktop-Win64-Setup.zip -Algorithm SHA256
Get-FileHash .\SaverPlanet-2.2.5-Desktop-Win64-Setup.zip -Algorithm SHA256
```

Compare the output against the checksums above or the live ledger at [https://smileloveme.net/app-releases/](https://smileloveme.net/app-releases/).

## Key Highlights

### Nature21 `v2.1.3`
- **Zen Podcasts Studio (2M+ Free Shows, Country Filter, Silence Trim, Up Next & OPML):** Stream 2,000,000+ free RSS podcasts with Global + 15-Country Top Charts (Vietnam, US, UK, Japan & more), instant HTTP 206 byte-range seeking (`-15s/+30s`), `0.8x-2.0x` pitch-preserved speed, Web Audio Smart Silence Trim, Up Next queue with Auto-Mark Played, 1-click OPML 2.0 Import/Export (standard podcast app compatible), Crisp Vocal 3-Band EQ & Ambient Rain layering.
- **Instant-Start MSE Live Radio & Headphone Studio:** Low-latency ~1s MediaSource live radio across 30,000+ FM stations with true 3-Band Studio EQ, zero third-party login popups, headphone media controls, and tab-scoped Zen Awake mode.
- **Now Showing 10K 4K Library, Eye Care & 3 Pure Desktop Themes:** Always see active 4K wallpapers per monitor, revisit 20 recent scenes, favorite via `Ctrl+Alt+F`, switch Liquid Glass / Solid Flat UI / Classic cleanly, and sleep at ~9 MB in System Tray.

### SaverPlanet `v2.2.5`
- **Max Survival Mode (Up to 2.5x Unplugged Battery, Zero Admin):** 5 safe OS battery levers (Energy Saver, efficiency-core scheduling, automatic 60 Hz internal panel without touching external monitors, low-power visuals, 2-stage adaptive CPU cap + EcoQoS) with 4-layer Zero-Stuck AC-safe restore and a 24/7 Headless Remote Mini UPS preset triggering immediately on power loss.
- **4-Tier Live Power & Battery Forecast:** Real multi-component wattage (CPU + GPU P-State + Board/RAM/SSD + ACPI battery drain) and unplugged runtime side-by-side vs. Windows default across Max Survival, Eco Mode, Balanced, and Max Performance.
- **Tri-Vendor Non-Admin Thermals & Used-PC Forensics:** Live NVIDIA (`nvidia-smi`), AMD Ryzen/Radeon APU (`atiadlxx.dll`), Intel Iris Xe/Arc/Core Ultra (`ControlLib.dll`), 23 ms Battery IOCTL, SMBIOS RAM slot audit, EDID panel check, NVMe S.M.A.R.T., and offline HTML inspection reports.
- **Safe Non-Admin Cleanup & 3 Pure Desktop Themes:** Reclaims temporary caches, maps large folders visually, manages per-user startup apps, and switches cleanly across Liquid Glass, Solid Flat UI, and Classic.

## Windows 11 Technical Guides

- [How to Check Used PC Hardware & Laptop Battery Health on Windows 11 (Dell, HP & Lenovo)](https://smileloveme.net/check-used-pc-battery-health-windows-11/)
- [Best 4K Dual-Monitor Wallpapers & 20-20-20 Eye-Care Setup for Windows 11](https://smileloveme.net/4k-dual-monitor-wallpapers-eye-care-windows-11/)
- [How to Reduce Desktop PC Power Usage & Heat on Windows 11 Without Losing FPS](https://smileloveme.net/reduce-pc-power-usage-cooling-windows-11/)
- [How to Check CPU & GPU Temperature on Windows 11 Without Admin or BIOS](https://smileloveme.net/check-cpu-gpu-temp-windows-11-without-admin/)
- [How to Check If Laptop RAM Is Soldered or Upgradeable on Windows 11](https://smileloveme.net/check-soldered-ram-slots-windows-11/)
- [Best Free Lightweight 4K Wallpaper Apps for Windows 11 (Low RAM Alternatives)](https://smileloveme.net/best-free-lightweight-wallpaper-apps-windows-11/)
- [How to Check NVMe SSD Health & Test Fake USB Flash Drives on Windows 11](https://smileloveme.net/check-ssd-health-fake-usb-drive-windows-11/)
- [Best Free Internet Radio & Ambient Rain Focus Apps for Windows 11 (Zero Ads)](https://smileloveme.net/best-free-internet-radio-ambient-focus-app-windows-11/)
- [How to Safely Free Up Disk Space & Speed Up Windows 11 Startup Without Bloatware](https://smileloveme.net/safe-windows-11-disk-cleanup-startup-apps/)
- [Best Free Podcast Player for Windows 11 (No Account, Silence Trim & OPML)](https://smileloveme.net/best-free-podcast-player-app-windows-11/)

## Support & Feedback

- **Bug Reports & Feature Requests:** Open an issue in this repository or contact us at [https://smileloveme.net/contact/](https://smileloveme.net/contact/).
- **Privacy Policy:** [https://smileloveme.net/privacy-policy/](https://smileloveme.net/privacy-policy/)
- **Full Changelog & Checksums:** [https://smileloveme.net/app-releases/](https://smileloveme.net/app-releases/)
