# 修仙掛機 (Xiuxian Idle)

A pale-ink 水墨國風 cultivation idle game designed by Gary Hung, built with AI
assistance (Muse). Inspired by screen-edge idle games like Rusty's
Retirement: shrink the window to a strip at the bottom of your screen and
cultivate while you work or play other games.

## Concept / creation

- Art direction from Gary's reference: pale ink, lots of whitespace,
  blue-grey peaks, a large white-robed cultivator meditating at the centre,
  red seals, calligraphy UI （吐納 / 功法 / 丹藥 / 渡劫）.
- Day/night follows your real clock; four-season weather; 靈氣 spirals into
  the body; flying sword after 築基， golden light after 金丹， 渡劫 lightning
  with calligraphy realm seals; disciples, a spirit fox, optional guqin-style
  ambient audio (off by default).
- v3 (2026-12-29) went through 10 documented dev/artist/QA polish cycles —
  see `CYCLES-10.md`.

## How to play

Open `index.html` in a browser (or the GitHub Pages link once enabled).
No install, no account; progress saves locally in your browser.

- 吐納： click for 靈氣， build combos, trigger 頓悟 crits.
- 突破 / 渡劫： raise your realm 練氣 → 大乘 (7 realms × 4 stages), ETA shown.
- 洞府： upgrade facilities with synergy and milestone perks (buy ×1/×10/max).
- 功法 / 本命之道： techniques, and at 築基 choose 劍 / 丹 / 體 / 符.
- 丹藥： pill boosts （靈氣潮汐 ×2) and selling.
- 奇遇： two-choice events with real trade-offs — safe to ignore, AFK-friendly.
- 修行日課： 3 daily tasks; 成就印章 achievements; 圖鑑 collectibles.
- 閉關歸來： offline gains summary on return, one free ×2 claim per day.
- 飛升轉世： prestige at 大乘圓滿， keeping 圖鑑 / 本命之道 / achievements,
  permanent ×1.35 per life.
- Save export/import code in settings; autosave with backup slot.

## Honest limits

- This repo is the web version (single HTML file). The desktop exe is NOT
  compiled yet: a Tauri v2 project + GitHub Actions workflow exists locally
  (transparent bottom strip, always-on-top, click-through, tray, autostart)
  and still needs its first Actions run to produce an exe.
- Code-drawn ink art is simpler than the reference painting.
- Balance simulated (optimal play ~9.5h to 大乘； casual AFK a few days) but
  not yet long-term playtested by Gary.
