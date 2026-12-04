# Amalin's Smart Display

Official installer downloads. Application source is maintained separately in a private repository.

[Download the latest release](https://github.com/AmalinRaja/amalin-smart-display-releases/releases/latest)

- **New computer:** download the Full Package ZIP and extract it. Open `START HERE.txt` for installation instructions. Offline .NET Framework 4.8 and WebView2 installers are included.
- **Standard edition update:** use `Amalin-Smart-Display-Setup.exe`.
- **Live WhatsApp Alerts edition update:** use `Amalin-Smart-Display-Live-Alerts.msix`. On a new computer, the included publisher certificate must be trusted first; follow the package instructions. Live notifications require WhatsApp Desktop and Windows notification access.

Windows 10 (2004+) or Windows 11, x64. Install the same edition to keep its saved notes and settings. Surface hardware installation has not been verified here.

Starting with 1.0.25, **Settings > About > Check for updates** checks the latest public release, downloads the correct edition and verifies the GitHub SHA-256 checksum. You choose when to start installation. Install 1.0.25 once to enable this feature on an older installation.

MSIX packages currently use a personal signing certificate, not Microsoft Store signing. The certificate expires in February 2027. This repository contains public installers and the public certificate only; it does not contain private signing keys or personal app data.