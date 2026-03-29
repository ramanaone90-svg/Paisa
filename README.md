# Paisa Register — Setup Guide

## What you have
- `index.html` — The full app (3 screens: Register, Stats, AI Advisor)
- `manifest.json` — Makes it installable on Android
- `sw.js` — Makes it work offline
- `icon-192.png` / `icon-512.png` — App icons (add your own)

---

## How to run it on your Android phone

### Option 1: Free hosting via GitHub Pages (recommended)
1. Create a free account at github.com
2. Create a new repository called `paisa`
3. Upload all 3 files (index.html, manifest.json, sw.js)
4. Go to Settings → Pages → set Source to "main" branch
5. Your app URL will be: `https://yourusername.github.io/paisa`
6. Open this URL on your Android Chrome browser
7. Chrome will show "Add to Home Screen" banner → tap Install
8. Done — it's now on your home screen like a real app!

### Option 2: Netlify Drop (even easier, no account needed)
1. Go to netlify.com/drop
2. Drag and drop your folder onto the page
3. You get a free URL instantly
4. Open on Android Chrome → install

### Option 3: Run locally with Android Studio
1. Install Android Studio
2. Install Node.js from nodejs.org
3. In terminal: `npx serve /path/to/cashregister`
4. Open `http://localhost:3000` on your phone (same WiFi)

---

## App features
- Register tab: Add entries, browse by day, delete entries
- Stats tab: Category breakdown, zero-spend days, avg daily spend
- AI tab: Ask questions about your spending (Hindi/English both work)
- Saves all data on your phone (localStorage — no internet needed for data)
- AI advisor needs internet only when you ask it a question

---

## Customising your budget
Open index.html and find line:
`const BUDGET = 1000;`
Change 1000 to whatever your monthly budget is.

`const DAILY_LIMIT = 28;`
Change 28 to your daily limit.
