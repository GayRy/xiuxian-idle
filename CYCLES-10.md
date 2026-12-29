# 修仙掛機 — 10-Cycle Dev / Artist / QA Polish Log

Date: 2026-12-29. Roles per cycle: (1) high-standard game dev, (2) game artist
(pale ink 水墨國風， whitespace, blue-grey peaks, large white-robed cultivator
centred, red seals, calligraphy UI — Gary's reference), (3) QA (bugs + fun?).
Implementation batched into a few artifact rebuilds; critique recorded per cycle.

## Cycle 1 — First-minute hook
- Dev: idle games live/die in first 60s. Add guided first goals （初入山門 checklist:
  吐納×10 → 建洞府 → 突破練氣二層） with small rewards, so new player always has a next tap.
- Artist: goal panel as hanging scroll （掛軸） top-left, brush-stroke progress.
- QA: Fun? Partially — goals help, but clicking 吐納 must feel juicy (cycle 2).

## Cycle 2 — 吐納 game feel
- Dev: click = qi burst particles + floating +N calligraphy numbers, combo meter
  （連擊） rewarding rhythmic tapping, crit 頓悟 chance ×10 with golden flash.
- Artist: ink-splash ring on click, gold 頓悟 seal stamp animation.
- QA: Fun? Yes for active play; watch particle perf on low-end (cap particles).

## Cycle 3 — Pacing curve
- Dev: smooth realm costs (no walls > ~10 min idle at current tier), show
  "預計突破時間" ETA, breakthrough success guaranteed but 渡劫 mini-choice
  (穩紮穩打 safe vs 逆天而行 risky bonus) for agency.
- Artist: ETA as small vertical calligraphy beside realm seal.
- QA: Fun? Risk choice adds tension. Ensure risky never loses progress (only bonus).

## Cycle 4 — Offline & return
- Dev: offline gains summary scroll on return （閉關歸來）: time away, qi gained,
  events happened, one-tap claim ×2 by watching... no ads — claim ×2 once/day free
  （師門恩賜） to reward returning.
- Artist: summary as unfurling scroll with red seal stamp.
- QA: Fun? Return moment is the idle-game heartbeat. Cap offline 12h, show cap.

## Cycle 5 — Events variety
- Dev: expand 奇遇 pool (≥12 events), rare golden events, chain events remembering
  past choices, event log 圖鑑 entry per seen event.
- Artist: each event small ink vignette icon, golden border for rare.
- QA: Fun? Variety prevents repetition fatigue. Choices must have real trade-offs.

## Cycle 6 — 洞府 depth
- Dev: facilities gain synergy （聚靈陣 boosts 藥園 etc.), milestone perks at
  lv10/25/50, buy ×1/×10/max toggle, clear ROI tooltip （回本時間）.
- Artist: buildings gain visual tiers (roof lanterns, banners) as they level.
- QA: Fun? Number-go-up satisfaction. Toggle prevents click fatigue.

## Cycle 7 — Companions & life
- Dev: 靈狐/弟子 give passive buffs + occasional gifts, nameable fox, disciple
  grows with realm; ambient visitors （雲遊商人） timed shop.
- Artist: fox tail wag + ear twitch idle anims, merchant cloud arrival.
- QA: Fun? Charm = retention in wallpaper games. Gifts must not break economy.

## Cycle 8 — UI clarity & narrow screens
- Dev: fix narrow-screen cropping (scale scene, stack panels), bottom-strip mode
  toggle （橫帶模式） shrinking to strip like Rusty's Retirement, tooltips everywhere,
  number formatting （萬/億）.
- Artist: strip mode keeps cultivator + peaks composition, UI collapses to seals.
- QA: Fun? Usability is fun. Test 360px width, no cropped buildings, no overlap.

## Cycle 9 — Save safety & performance
- Dev: autosave indicator, export/import save code, corruption fallback to backup
  slot, particle/FPS auto-quality, pause when tab hidden (still accrue offline).
- Artist: tiny ink-dot save indicator pulsing like breathing.
- QA: Bugs? Save migration from v1/v2 must be preserved. No console errors.

## Cycle 10 — Endgame & prestige
- Dev: 轉世重修 prestige at 大乘 with permanent 天賦 tree (3 branches), achievement
  seals collection （成就印章）, daily 修行任務 3/day, stats page.
- Artist: prestige = ink wash reset animation, golden seal wall for achievements.
- QA: Fun? Long-term goals complete the loop. Prestige must feel like power, not loss.

## Final QA verdict (2026-12-29, v3)
- Implemented in 2 rebuild passes (dev+artist, then QA fix). Audit pass,
  zero console errors, mobile zero horizontal overflow; desktop/mobile
  screenshots verified; panels probed open/close; old v2 save migration
  node-tested (realm/本命之道/facilities/圖鑑 preserved).
- QA loop caught one fail (narrow-screen pavilion hidden behind sect mark)
  → sent back → fixed and re-verified at 390×758.
- Fun? Yes by design checks: juicy 吐納 combos/頓悟， return-scroll reward,
  event trade-offs without AFK punishment, prestige endgame. Honest limit:
  strip-height composition verified geometrically, not screenshot; long-term
  feel awaits Gary's playtest. Economy simulated, not human-playtested.
