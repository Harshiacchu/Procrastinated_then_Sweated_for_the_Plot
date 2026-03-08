# 💪 FitGirl — Personal Workout Tracker

A single-file, zero-dependency workout tracker I built as part of my **vibe coding** series. No frameworks, no build step, no backend, just one HTML file that lives in your browser.

Built it for myself because I couldn't find a workout app that was actually designed around **PCOS**, beginner fitness, and injury modifications all at once. So I made one.

---

## ✨ What it does

- **Weekly workout plan** — tap any day to open that day's full session
- **Exercise GIFs** — every exercise has a live GIF demo + step-by-step form cues in a popup
- **Built-in timer** — stopwatch + countdown presets (30s / 45s / 1min / 2min), auto-sets when you tap an exercise
- **Progress tracking** — check off exercises as you go, live progress bar
- **Streak + stats** — total workouts, minutes moved, weekly completion counter
- **YouTube links** — taps straight to the right search for follow-along videos
- **Nutrition guide** — PCOS-specific meal guidance baked in
- **Reset button** — wipes everything back to zero
- **Fully offline** — works without internet after first load (GIFs need connection)
- **Mobile-first** — designed to be used on your phone during a workout

---

## 🏗️ Built with

- Vanilla HTML / CSS / JS — literally nothing else
- Google Fonts (Fraunces + Instrument Sans + DM Mono)
- GIFs sourced from Giphy
- `localStorage` for persisting progress across sessions

---

## 🗂️ File structure

```
fitgirl/
└── workout-app.html    # the whole app — everything in one file
```

That's it. One file.

---

## 🚀 How to run

```bash
# Option 1 — just open it
open workout-app.html

# Option 2 — serve locally
npx serve .
# then go to localhost:3000
```

Or drag the file into any browser tab. Done.

---

## 📋 The workout plan

4 days a week, zero impact, no equipment needed (2kg dumbbells optional later):

| Day | Session | Duration |
|-----|---------|----------|
| Mon | Strength + Core | 20–25 min |
| Tue | Walk / Rest | — |
| Wed | Yoga + Flexibility | 20 min |
| Thu | Full Rest | — |
| Fri | Strength + Core | 20–25 min |
| Sat | Pilates | 20 min |
| Sun | Rest | — |

Designed around **PCOS** — no HIIT, no jumping, no wrist loading. Exercises modified for previous hand and foot fracture history.

---

## 🧠 Vibe coding notes

This whole thing came out of a conversation where I described exactly what I needed — PCOS-friendly, beginner, home workout, injury mods, timer, GIF refs, YouTube links — and iterated on it in real time. The design direction was dark mode, editorial typography, minimal but dense. Went through a few rounds of:

1. Static HTML plan → interactive with navigation
2. Added timers + exercise checkboxes + progress bar
3. Added GIF thumbnails + popup modal with step-by-step cues
4. Polished UX — bottom nav, streak counter, complete modal, reset button

Total: one `.html` file, no NPM, no config, no deploy needed.

---

## 📄 License

Personal project — feel free to fork and adapt for your own fitness needs.

---

*Made with Claude · Part of my vibe coding experiments* 🤖✨