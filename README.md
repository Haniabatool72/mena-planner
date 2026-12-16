# 🧸 Mena (TeddyMate) – Your Cozy Daily Planner

A cute, lightweight **Progressive Web App** to plan your day, track water and meals, write a journal, and get gentle reminders. Everything is stored on your device, so there is no account and no server.

## ✨ Features
- ✅ **Tasks**: Today and Week views, with important tasks marked
- 💧 **Water tracker** with daily goal
- 🍽️ **Meals** logging
- 😊 **Mood & journal** entries
- 🔥 **Streaks** and weekly goals
- ⏰ **Reminders** with *Done* and *Snooze 10 min* notification actions
- 🌗 **Light/dark themes**
- 💾 **Backup** of your data
- 📲 **Installable** on Android, iOS and desktop, with home-screen shortcuts (*New task*, *Add water*)
- 📴 **Works offline** via a service worker

## 🛠️ Tech Stack
- Vanilla HTML, CSS and JavaScript (single-file app)
- Service Worker + Web App Manifest
- `localStorage` for data
- Google Fonts: Fredoka and Nunito

## 🚀 Run Locally
```bash
git clone https://github.com/<Haniabatool72>/<repo-name>.git
cd <repo-name>
python -m http.server 8000
```
Open `http://localhost:8000`. (A service worker needs `localhost` or HTTPS, so don't open the file directly.)

## 🌍 Deploy
Enable **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root). The app will be live at `https://<your-username>.github.io/<repo-name>/`.

## 📲 Install
Open the live link in your browser, then:
- **Android/Chrome:** menu → *Install app*
- **iPhone/Safari:** Share → *Add to Home Screen*

## 📁 Project Structure
| File | Purpose |
|---|---|
| `TeddyMate.html` | Main app (UI + logic) |
| `index.html` | Redirects to the app |
| `manifest.webmanifest` | PWA metadata, icons, shortcuts |
| `service-worker.js` | Offline caching + reminder notifications |
| `*.png` | App icons and iOS splash screens |

## 🔔 Note on Reminders
Background notifications depend on the browser. Chromium-based installed apps support them best; iOS is more limited.

## 📄 License
