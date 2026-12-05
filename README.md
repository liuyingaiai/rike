# 日课 · Rike

A mobile-first daily focus + habit tracker, built end-to-end with **Grok Build** from a single prompt.

![Preview](preview.png)

## What it does

- **Pomodoro timer** — 25/5 default, adjustable focus and break lengths, keeps counting across page reloads
- **Habit cards** — tap to check in, streak counting, add and edit habits
- **Consistency heatmap** — last 12 weeks, GitHub-style grid
- **Local-first** — everything in `localStorage`, no account, no backend, installable as a PWA

## Source

Full source (106 files) is in **[rike-source.zip](rike-source.zip)** — React 19, TanStack Start, Tailwind v4, TypeScript, Vite.

```bash
unzip rike-source.zip && cd rike
npm install
npm run dev
