# ⌨️ Typing Speed — Animated Web Test

## 🌐 Live Demo
**Try it here:** https://typingspeedweb1.oneapp.dev/

A lightweight, single‑page typing test with real‑time WPM, accuracy, animated caret, progress bar, and celebratory confetti. Designed for clean UX, responsive layout, and zero build tools — just open `index.html`.

## ✨ Features
- **Live metrics**: Words‑per‑minute, accuracy %, elapsed time, and local **best WPM** (saved in `localStorage`).
- **Modes**: **Free** typing or **Timed (60s)** countdown. Progress bar adapts to the selected mode.
- **History**: The last 20 runs (date, mode, WPM, accuracy) are persisted and listed in the sidebar.
- **Theme toggle**: Instant **Light/Dark** themes, saved across sessions.
- **Animated UI**: Soft neon background, blinking caret that tracks characters, progress bar, and confetti pulses/new‑record celebration.
- **Prompt sizes**: Switch between **Short / Medium / Long** built‑in prompts.
- **Keyboard shortcuts**: `Ctrl/Cmd + N` (New prompt), `Ctrl/Cmd + R` (Reset).
- **Mobile‑friendly**: Fluid layout, large tap targets, no external dependencies.
- **Privacy‑friendly**: No network calls; data stays in the browser.

## 🧰 Tech Stack
<p>
  <img alt="HTML5" title="HTML5" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" width="26" />
  <img alt="CSS3" title="CSS3" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" width="26" />
  <img alt="JavaScript" title="JavaScript" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="26" />
</p>

- **HTML**: semantic structure and ARIA basics
- **CSS**: responsive layout, gradients, glass cards, animations
- **Vanilla JS**: prompt generation, caret positioning, live stats, confetti

## 🚀 Quick Start
1. **Download** this repo or clone it.
2. Open `index.html` in any modern browser.
3. Start typing in the input field — the timer and stats start automatically.

## 📦 File Structure
```
typing-speed-web-test/
├── index.html                # App (HTML + CSS + JS in one file)
├── README.md                 # This document
├── LICENSE                   # MIT
├── .gitignore
└── .github/
    └── workflows/
        └── pages.yml         # Optional: GitHub Pages auto-deploy
```

## 🧪 How It Works
- **Prompts** are simple arrays (`SHORT`, `MEDIUM`, `LONG`). The selected pool picks a random string.
- Every character is rendered as a `<span>`. As you type:
  - Matching chars get `.ok`, mismatches get `.bad` (visual feedback).
  - A **caret** absolutely positions next to the current char using offsets from `getBoundingClientRect()`.
- **WPM** ≈ `(typedChars / 5) / minutes`. **Accuracy** = `correctChars / typedChars`.
- When you finish:
  - If `wpm > best`, the app stores it to `localStorage` and fires a **confetti celebration**.
  - Otherwise, a subtle confetti **pulse** plays.

## ♿ Accessibility Notes
- High‑contrast text on dark background.
- Clear focusable controls, large click targets.
- Status numbers (WPM, Accuracy, Time) are visible UI; for full screen reader support, you can add `aria-live` regions around stats.

## ⚙️ Customization
- **Colors / theming**: tweak CSS variables in `:root`.
- **Prompt content**: replace arrays with your own text or wire to a backend API.
- **Timer logic**: currently self‑starting on first keystroke; adapt to fixed durations if you prefer.

## 🌐 Deploy to GitHub Pages (optional)
This repo includes a minimal workflow for auto‑deploy.

1. Commit & push to a GitHub repo with default branch **`main`**.
2. In **Settings → Pages**, set:
   - Source: **GitHub Actions**
3. The included workflow (`.github/workflows/pages.yml`) will build and publish.
4. Your site will be available at `https://<your-username>.github.io/<repo-name>/`.

## 🧹 Development Tips
- Use VS Code Live Server (or any static server) for hot reload.
- Test mobile behavior via DevTools device emulation.
- Keep prompts short to minimize reading overhead during tests.

## 🪪 License
MIT — do whatever makes sense; attribution appreciated but not required.
