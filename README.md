<div align="center">

<img src="assets/still-hero.svg" alt="Still — Calm Single-Page Pomodoro Focus Timer" width="100%" />

<br />
<br />

<p>
  <a href="https://askcoder15.github.io/still-pomodoro/">
    <img src="https://img.shields.io/badge/Launch_Live_App-still--pomodoro-2D6A4F?style=for-the-badge&logo=githubpages&logoColor=white" alt="Launch Live App" />
  </a>
  <img src="https://img.shields.io/badge/Stack-HTML5_·_CSS3_·_Vanilla_JS-18181B?style=for-the-badge" alt="Zero Build Stack" />
  <img src="https://img.shields.io/badge/Audio-Web_Audio_API-52B788?style=for-the-badge" alt="Web Audio API" />
  <img src="https://img.shields.io/badge/Dependencies-Zero-B45309?style=for-the-badge" alt="Zero Dependencies" />
</p>

<p>
  <strong>One crisp page. Zero logins. Zero databases. Zero distractions.</strong><br />
  Built so students can open a tab, press <code>Space</code>, and get straight into deep focus on phone or laptop.
</p>

</div>

---

## Visual Overview

<img src="assets/still-modes.svg" alt="Still Focus Modes and Ambient Audio Engine" width="100%" />

---

## Why I Built This

Most Pomodoro web apps bury a simple 25-minute countdown behind account walls, streak upsells, bloated dashboards, and megabyte-heavy audio streams.

**Still** strips the focus timer back to pure craft: a single self-contained HTML file that loads instantly, stays accurate in background tabs, synthesizes calming study audio offline, and adapts effortlessly between a phone screen and a laptop desk setup.

---

## Core Engineering Highlights

| Feature | How It's Engineered |
| :--- | :--- |
| **Drift-Free Timing** | Anchored to wall-clock `Date.now()` end timestamps instead of naive `setInterval` decrementing, so countdowns never lag when browser tabs sleep. |
| **Zero-File Ambient Soundscape** | Built-in **Warm Brown Noise** (low-pass integrated random walk) and **Soft Rain** (bandpass pink-filtered noise) generated live via the **Web Audio API** with smooth gain ramps. |
| **Gentle Completion Chime** | Synthesized harmonic `C5 → E5 → G5` sine triad bell with zero external MP3 requests and an instant mute toggle. |
| **Daily Cycle & Session Tracking** | 4-dot Pomodoro cycle tracker + daily completed session counter persisted privately in `localStorage` (`still_sessions_YYYY-MM-DD`). |
| **Accessible & Mobile-First** | `tabular-nums` monospace countdown (zero layout jitter), `>= 52px` touch targets, `aria-live="polite"` status announcements, focus-visible rings, and `prefers-reduced-motion` respect. |
| **Dual Minimal Themes** | Warm alabaster paper (`#FAF9F6`) default + quiet obsidian dark mode (`#111214`), respecting `prefers-color-scheme` and persisting preference. |

---

## Keyboard Shortcuts

| Key | Action |
| :---: | :--- |
| <kbd>Space</kbd> | Start / Pause active timer |
| <kbd>R</kbd> | Reset current session |
| <kbd>N</kbd> | Cycle Ambient Noise (`Off` → `Brown` → `Rain`) |
| <kbd>1</kbd> | Switch to **Focus** (`25:00`) |
| <kbd>2</kbd> | Switch to **Short Break** (`05:00`) |
| <kbd>3</kbd> | Switch to **Long Break** (`15:00`) |

---

## Run Locally

No `npm install`, no bundler, no server required — literally one file:

```bash
git clone https://github.com/ASKCODER15/still-pomodoro.git
open still-pomodoro/index.html   # macOS (or double-click index.html on Windows)
```

---

## Project Footprint

```text
still-pomodoro/
├── index.html             # Complete single-page app (HTML + CSS + JS + Web Audio)
├── assets/
│   ├── still-hero.svg     # Calm editorial hero banner
│   └── still-modes.svg    # Modes & ambient audio showcase
├── .nojekyll              # Instant static GitHub Pages serving
└── README.md
```

---

<div align="center">

Designed & engineered by **[Anmol Dubey (`ASKCODER15`)](https://github.com/ASKCODER15)** · Live at **[askcoder15.github.io/still-pomodoro](https://askcoder15.github.io/still-pomodoro/)**

</div>
