# PopupGuard

A lightweight Manifest V3 browser extension for Chrome and Edge that blocks intrusive ads, redirects, and unsolicited popups across everyday and sketchy websites.

## Features
- **Network-Level Ad Blocking:** Uses Chrome's native `declarativeNetRequest` API (`rules.json`) to block known ad servers, trackers, and popup networks before they load.
- **Unsolicited Popup Prevention:** Intercepts unauthorized `window.open()` calls outside trusted user interaction windows (`content.js`).
- **Click-Hijack Protection:** Automatically detects and removes transparent full-screen overlays used to hijack clicks on streaming and file-hosting sites.
- **Fast & Local:** Runs locally with zero external analytics, background bloat, or data collection.

## Installation (Developer Mode)
1. Clone or download this repository to your local machine.
2. Open Chrome or Edge and navigate to `chrome://extensions` (or `edge://extensions`).
3. Enable **Developer mode** in the top-right corner.
4. Click **Load unpacked** and select the `popup-guard-extension` folder.



🎄 HAPPY CHRISTMAS TO EVERYBODY! 🎅✨

A new update for POPUPGUARD is coming soon — we're working hard behind the scenes to make it even better! 🚀

Thank you so much for your patience and support! ❤️

With love,
The POPUPGUARD Team 💚🛡️
