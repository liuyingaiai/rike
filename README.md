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
```

## The prompt that built it

> 做一个移动端优先的「每日专注 + 习惯打卡」小应用：首页把今天的习惯列成可点的卡片，点一下即打卡并累计连续天数；顶部是番茄钟，刷新页面后继续计时；下方是最近 12 周的坚持热力图。数据全部存 localStorage，可离线使用、可安装为 PWA。深色主题，按钮适合拇指点击，不需要登录和后端，界面用中文。

Generated in one Grok Build session (~13 min), then exported.
