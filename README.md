# 修仙掛機 (Xiuxian Idle)

A pale-ink 水墨國風 cultivation idle game designed by Gary Hung, built with AI
assistance (Muse). Inspired by screen-edge idle games like Rusty's
Retirement: shrink the window to a strip at the bottom of your screen and
cultivate while you work or play other games.

## Concept / creation

- Art direction: pale ink, lots of whitespace, blue-grey peaks, red seals,
  calligraphy UI （吐納 / 功法 / 丹藥 / 渡劫） — and, since v6, Japanese
  anime-style cultivation **cats** in tiny fitted hanfu at the centre.
- Day/night follows your real clock; four-season weather; 靈氣 spirals into
  the body; flying sword after 築基， golden light after 金丹， 渡劫 lightning
  with calligraphy realm seals; disciple kittens, a spirit kitten, optional
  guqin-style ambient audio (off by default).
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

## v4 (2026-12-29) — Gary's playtest redesign

- Front-facing character with designed face + portrait icon; outfit changes
  per realm; secret 緣分任務 companions join beside you as you progress
  (who arrives, and when, is never previewed), each clickable for help.
- Breakthrough is no longer 100%: attempt anytime, success % shown with full
  breakdown (base + cultivation progress + pills + companion guard + extra
  training, capped 95%). Different pills: 聚氣丹 / 境界丹 （築基丹・結金丹…) /
  護脈丹 (softens failure) / 療傷丹 (cures injury). Failure loses part of
  current-stage cultivation + temporary 經脈受損 debuff; never loses a realm.
  Simulated: ~86% at full cultivation early → ~35% late realms before bonuses.
- 奇遇 sudden quests: ~80% good / 20% harmful outcomes, risk hints shown,
  can decline safely.
- 秘境歷練 raid: entry tokens; auto-battle ink beasts stage by
  stage, advance/retreat choices; permanent artifacts boost training speed
  and breakthrough chance forever; loot scales with realm tier.
- Path-dependent everything （劍/丹/體/符）: 體修 = click speed + click bonus
  focus; 劍修 = crit/頓悟 + raid damage; 丹修 =
  pill potency + breakthrough; 符修 = offline gains + event luck. Outfit
  accent, raid loot and companion help all follow path.
- v3 saves migrate automatically (same save key); offline, backup slot and
  export/import preserved. QA: audit pass, no console errors, mobile 390px
  no overflow; breakthrough/raid balance simulated, Gary playtest pending.

## v5 (2026-12-29) — character creation & outfit overhaul

Gary supplied reference images (purple veil gown, blue-white hanfu, teal
saintess, dark queen, white/teal swordsman, rough starter outfit, ornate
ice-blue figures) and asked for proper character creation. Original
illustrated SVG art inspired by that level of layering — not photoreal CG,
and no reference art copied.

- Choose your character at start (existing saves prompted once, progress
  kept); switch free anytime in settings.
- Outfit = realm tier × path theme （劍 white/teal+sword,
  丹 teal/green+pill gourd, 體 crimson/bronze+bracers, 符 purple/gold+talismans).
- Effects unlock by realm: aura → rotating 法陣 magic circle （金丹） →
  蓮台 lotus seat + floating path items （元嬰） → 靈寵 pet + double circle
  （化神） → halo + cloud sea （大乘）.
- 圖鑑 shows full outfit progression preview. All v4 systems preserved;
  save migrates.

## v6 (2026-12-29) — Japanese anime cats + secret companions

Gary called the v5 characters ugly and ordered a complete art pivot: every
character is now a Japanese anime-style cat. 喵.

- Main character: choose 男貓 / 女貓 (switch free in settings, saves keep
  progress). Big sparkling eyes, ears, fluffy striped tail, paws with pink
  pads, whiskers, blush, bells and bows, chibi proportions.
- Every NPC is a cat too, each with its own fur, outfit and accessories
  fitted to a round cat body: tiny hanfu robes, hats, glasses, scarves,
  baskets, staffs. Disciple kittens and the wandering spirit kitten included.
- Outfits still follow realm tier （粗布貓袍 → 飛升仙衣） × path
  （劍 sword / 丹 gourd / 體 headband + wrist guards / 符 talisman), with
  magic circle, lotus seat, floating items, spirit-kitten pet and halo
  effects sized for the cat.
- **Companions are secret.** The game never shows who will arrive, their
  role, or the condition — no silhouettes, names or previews anywhere.
  Instead there is a mystery 緣分任務 (？？？ · 緣分未到）; arrivals are a
  surprise reveal.
- All v4/v5 systems preserved: breakthrough %, 80/20 events, raid, path
  buffs, offline gains, backup/export. Save migrates to v6 automatically.
