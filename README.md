# FocusFlow PWA 🎯

A beautiful, fully offline-capable **Pomodoro Focus Timer** Progressive Web App built with a purple modern aesthetic. Works on any device — phone, tablet, or desktop — and installs to your home screen like a native app.

---

## ✨ Features

| Feature | Description |
|---|---|
| ⏱ Pomodoro Timer | 25-min focus, 5-min short break, 15-min long break, custom duration |
| 🔄 Auto-cycle | Automatically switches between focus and break modes |
| ✅ Task Manager | Add, complete, and delete tasks per session |
| 📊 Stats | Tracks sessions, total minutes focused, and tasks completed |
| 🔥 Streak | Daily streak counter to keep you motivated |
| 📳 Vibration | Haptic feedback on session completion (mobile) |
| 🔔 Notifications | Desktop/push notifications when a session ends |
| 📲 Installable | Full PWA — installs on phone & desktop |
| 🔌 Offline | Works 100% offline via Service Worker cache |

---

## 📁 File Structure

```
focusflow/
├── index.html      ← Main app (single-file PWA shell)
├── manifest.json   ← Web App Manifest (name, icons, theme)
├── sw.js           ← Service Worker (caching + offline)
├── icon-192.png    ← App icon (home screen, 192×192)
├── icon-512.png    ← App icon (splash screen, 512×512)
└── README.md       ← This file
```

---

## 🚀 How to Run & Install

### Option 1 — Local Server (Recommended)

PWAs require HTTPS **or** `localhost`. Use any static server:

```bash
# Python (built-in)
python3 -m http.server 8080
# then open → http://localhost:8080

# Node.js (npx)
npx serve .
# then open → http://localhost:3000

# VS Code → install "Live Server" extension → click "Go Live"
```

### Option 2 — Deploy to HTTPS

Upload all files to any static host:

| Host | How |
|---|---|
| **Netlify** | Drag & drop the folder at netlify.com/drop |
| **Vercel** | `npx vercel` in the folder |
| **GitHub Pages** | Push to a repo, enable Pages in Settings |
| **Firebase Hosting** | `firebase deploy` |

---

## 📲 Installing on Your Phone

### Android (Chrome)
1. Open the app URL in Chrome
2. A banner **"Add FocusFlow to Home Screen"** will appear after ~3 seconds
3. Tap **Install App** → tap **Add**
4. The app icon appears on your home screen — opens full-screen with no browser UI

### iOS (Safari)
1. Open the app URL in **Safari** (must be Safari, not Chrome)
2. Tap the **Share** button (square with arrow) at the bottom
3. Scroll down and tap **"Add to Home Screen"**
4. Tap **Add** — the app appears on your home screen

### Desktop (Chrome / Edge)
1. Open the URL in Chrome or Edge
2. Look for the **install icon** (⊕) in the address bar
3. Click it → **Install**

---

## ⚙️ Customization

### Change Timer Durations
In `index.html`, find the `MODES` object:
```js
const MODES = {
  focus:  { label: 'FOCUS TIME',  mins: 25 },
  short:  { label: 'SHORT BREAK', mins: 5  },
  long:   { label: 'LONG BREAK',  mins: 15 },
  custom: { label: 'CUSTOM',      mins: 0  }  // user-set at runtime
};
```

### Change Colors
In `index.html`, update the CSS variables in `:root`:
```css
--purple:    #8B3DFF;   /* primary accent */
--accent:    #E040FB;   /* secondary accent */
--bg:        #0D0720;   /* app background */
```

### Change App Name
Update both `manifest.json` (name/short_name) and the `<title>` + `.logo` in `index.html`.

---

## 🔧 PWA Checklist

- [x] `manifest.json` linked in `<head>`
- [x] `theme-color` meta tag
- [x] `apple-mobile-web-app-capable` meta tag
- [x] `apple-touch-icon` linked
- [x] Service Worker registered
- [x] Cache-first strategy for shell assets
- [x] `beforeinstallprompt` handled
- [x] 192×192 and 512×512 maskable icons
- [x] `start_url` set
- [x] `display: standalone`
- [x] Works offline
- [x] Responsive design (mobile-first)
- [x] Safe area insets (notch support)

---

## 🏗 Technical Notes

- **No frameworks** — vanilla HTML/CSS/JS, zero dependencies
- **Fonts** loaded from Google Fonts (cached by SW after first load)
- **Storage** — `localStorage` for stats and tasks (persists across sessions)
- **Service Worker** uses a **cache-first** strategy; shell assets are pre-cached on install
- **Notifications** — requests permission after 8 seconds, non-intrusively

---

## 📜 License

MIT — free to use, modify, and distribute.
