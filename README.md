# SeekQ – One Ping Only (Progressive Web App)

This is the teaser landing page for the SeekQ project — a minimal, offline-ready Progressive Web App (PWA) that emulates a modern sonar-style branding experience.

---

## 🔥 Features

- 🖼️ Animated logo with sonar pulse effect (SVG)
- 🎯 Clean visual teaser with slogan: "ONE PING ONLY."
- 📲 PWA installable on mobile (iOS & Android)
- ⚡ Works offline (via service worker)
- 🚀 Hosted on GitHub Pages

---

## 📱 How to try it out

1. Open the [GitHub Pages site](https://<your-username>.github.io/seekq-pwa/) in **Safari (iOS)** or **Chrome (Android)**.
2. On iOS: tap the **Share** icon → **Add to Home Screen**.
3. On Android: tap the **Install app** banner (or use Chrome menu → Add to Home Screen).

---

## 📁 Structure

| File                | Purpose                             |
|---------------------|-------------------------------------|
| `index.html`        | Main landing page (with inline SVG) |
| `manifest.json`     | PWA config (name, icon, colors)     |
| `service-worker.js` | Offline cache support               |
| `icon-192.png`      | App icon (small)                    |
| `icon-512.png`      | App icon (large)                    |

---

## ⚠️ Notes

- Push notifications are **not supported** on iOS PWA (by Apple).
- You must use **Safari** on iPhone/iPad to install the app.

---

Made with ❤️ for experimentation and sonar-style minimalism.
