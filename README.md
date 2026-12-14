# 🧩 Accessible Thai Sudoku (ซูโดกุภาษาไทยสำหรับทุกคน)

A Thai-language Sudoku web game inspired by Sudoku.com, engineered from the ground up for **100% accessibility for blind and visually impaired players** alongside standard mouse/touch play.

---

## ✨ Key Features
- **2 Game Modes:**
  - **4×4 Grid (2×2 blocks):** Fast-paced mode ideal for beginners and practicing screen-reader navigation.
  - **9×9 Classic Grid (3×3 blocks):** 4 difficulty levels (Easy, Medium, Hard, Expert).
- **Complete Gameplay:** Pencil notes with auto-cleanup, 3-mistake limit, Smart Hints with Thai step-by-step reasoning, unlimited Undo, Timer/Pause, and remaining-digit counters.
- **Accessibility-First Engineering:**
  - **100% Keyboard Navigation:** Arrow keys / `WASD` on a W3C ARIA Grid (`role="grid"`, `role="gridcell"`, `aria-rowindex`, `aria-colindex`).
  - **Thai Voice Narration (Web Speech API):** Announces cell coordinates, block number, values, notes, and errors.
  - **Spatial Web Audio Synthesizer:** Pitch varies by row/column coordinates, with distinct tones for given cells, user entries, borders, and block transitions.
  - **Audio Quick-Scan Shortcuts:** Press `R` (Row), `C` (Column), `B` (Block), or `Space`/`Enter` (Current Cell).
  - **High-Contrast Dark Mode:** Designed for low-vision readability.

---

## 🛠️ Tech Stack
- **Core:** HTML5, CSS3, Vanilla JavaScript
- **Web APIs:** WAI-ARIA, Web Speech API (`speechSynthesis`), Web Audio API

---

## 🚀 Run Locally
Open `index.html` directly in a modern browser, or run `npm start` / `python -m http.server 3000`.
