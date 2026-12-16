# GoalXP — Gamify your goals

**A free, private productivity game. Train in 30-minute sprints, earn XP, climb from Rookie to Legendary.**

No account. No server. No tracking. One HTML file that runs in your browser and keeps your progress on your own device.

| | |
|---|---|
| **GoalXP** (game style) | Dark, rank badges, a "your next step" button, a ring timer, rank-up celebrations. |
| **GoalXP (Minimalist)** | The same system in a clean, quiet, no-frills layout. |

Both versions run the **exact same scoring engine**. Pick the look you like.

---

## Table of contents

1. [Introduction](#introduction)
2. [Get it: use online or download](#get-it-use-online-or-download)
3. [Quick start, step by step](#quick-start-step-by-step)
4. [How the system works](#how-the-system-works)
5. [The numbers: every formula](#the-numbers-every-formula)
6. [Campaigns and how they scale](#campaigns-and-how-they-scale)
7. [Seasons, carry-over, MVP and Sets](#seasons-carry-over-mvp-and-sets)
8. [Music](#music)
9. [Backup, privacy and your data](#backup-privacy-and-your-data)
10. [Repository layout](#repository-layout)
11. [Technical notes](#technical-notes)
12. [FAQ](#faq)
13. [Credits and licence](#credits-and-licence)

---

## Introduction

I did not write this to sell you something. I built it for myself.

I notice that I focus harder when I play modern shooter games than I ever do when I study. Those games run on a reward system that is engineered to keep you coming back: a visible rank, seasons that reset, streaks, daily rewards, and real losses when you slack. You show up "one more match" at a time, and you do not want to quit.

So I asked: **what if my real goals worked the same way?**

GoalXP is that idea. It takes the mechanics that make games habit-forming (ranks, XP, seasons, streaks, penalties, a rank shield that protects you from a bad day) and points them at something useful: showing up every day for the work that matters. Study. Learn a skill. Train. Anything you can do in focused 30-minute blocks.

Yes, it is designed to be addictive. The point is that the thing you get addicted to is your own progress.

**How it was made.** I designed the system: the ranks, the point values, the penalties, the shield, the weekly bonuses, the season rules. I did not write the code myself; I described what I wanted and built it together with [Claude](https://claude.ai) (an AI assistant made by Anthropic), checking and changing the rules until they felt fair. The design is mine; the code was written by Claude from my specification.

**The one rule.** The game only works if the numbers are true. Only log time you really focused. Nobody is checking except you.

---

## Get it: use online or download

> Replace `YOUR-USERNAME` with your GitHub username and `goalxp` with your repository name if different.

### Option 1: use it online (GitHub Pages)

| Version | Link |
|---|---|
| GoalXP (game style) | `https://YOUR-USERNAME.github.io/goalxp/` |
| GoalXP (Minimalist) | `https://YOUR-USERNAME.github.io/goalxp/minimalist/` |

Open it on your phone or computer. On a phone you can add it to your home screen from the browser menu ("Add to Home Screen") so it opens like an app.

### Option 2: download a single file

Each version is one self-contained `.html` file. Download it, double-click it, and it opens in your browser. It works offline.

| Version | Direct download |
|---|---|
| GoalXP (game style) | `https://github.com/YOUR-USERNAME/goalxp/releases/latest/download/goalxp.html` |
| GoalXP (Minimalist) | `https://github.com/YOUR-USERNAME/goalxp/releases/latest/download/goalxp-minimalist.html` |

Or go to the [Releases page](../../releases/latest) and download from there.

**Good to know**

- Your progress is saved **in the browser and on the device where you open the file**. The online version and a downloaded file do **not** share progress. Use **Export progress / Import progress** (Settings, or the Backup card) to move your progress between them.
- If you open the downloaded file from a different folder or a different browser, it counts as a different place and starts fresh. Export first, import after.
- Clearing your browser's site data erases your progress. Export a backup now and then.

---

## Quick start, step by step

**First visit.** A short guided tour pops up once. You can replay it any time with **How to use**.

**1. Choose your campaign.** Before every season you pick one (it stays locked until the season ends):

- **Academic Campaign**: 12 sessions a day (6 hours). For studies, exams, coursework.
- **Skill Campaign**: 7 sessions a day (3.5 hours). For self-study and building a skill.
- **Custom Campaign**: your own name and your own daily goal, from **1 to 14 hours** a day in half-hour steps (that is 2 to 28 sessions).

**2. Train in sprints.** One sprint is one 30-minute session. Keep distractions away, work on one task, and start the timer. The timer keeps counting if you switch tabs and beeps when the time is up. When it ends, the app asks what kind of session it was and logs it for you:

| Session type | XP |
|---|---|
| Deep focus | +25 |
| Productive | +15 |
| Light learning / revision | +10 |

Be honest with yourself about which kind it was.

**3. Log your day.** In the log you enter:

1. **Sessions**: how many of each kind you did.
2. **Tasks and milestones** (optional): finished tasks and one milestone per season.
3. **Penalties** (only if something went wrong): wasted half-hours and skipped planned tasks.

You see a live score for the day as you go.

**4. Lock in the day.** Press **Lock in the day** to bank your XP. You can reopen and fix any earlier day at any time, and every total updates as if the history had been recalculated from scratch.

**5. Rank up.** Your XP decides your rank. Hit your daily target to earn a bonus and build a streak. Skip days and you lose XP, but from Veteran upward a **rank shield** protects you from dropping a rank on a single bad day.

**6. Win the season.** A season lasts 30 days. At the end, press **End season**. Your final rank earns a bonus, 15% of your XP carries over as a head start, and you pick your next campaign. Past seasons stay in **Seasons Summary**.

---

## How the system works

**The loop:** sprint, log, lock the day, rank up, repeat for 30 days, end the season, start again a little stronger.

**Ranks** (seven of them): Rookie, Veteran, Elite, Pro, Master, Grandmaster, Legendary.

**Days.** A season has 30 days, counted from the day it starts. Days you never log count as zero-session days and are penalised automatically (today is not penalised until you lock it).

**Daily score.** Each locked day produces a score called the **gain**. The grade shown for the day (S, A, B, C, D, F) comes from it.

**The shield.** From Veteran upward you hold a shield. It protects your *rank*, not your XP: a bad day cannot push you below your current rank's threshold unless the shield is empty. More on that below.

**Light and dark mode.** The sun/moon button at the top switches between light and dark. It follows your system setting until you press it, then remembers your choice.

**Weeks.** Days 1–7, 8–14, 15–21 and 22–28 each end with a weekly check that can pay bonuses. Days 29–30 have no weekly bonus.

**Everything scales.** The three campaigns are the same game at different sizes. All thresholds, bonuses and penalties are derived from the Academic numbers by a simple ratio (see [Campaigns](#campaigns-and-how-they-scale)). Session XP (25 / 15 / 10) and the daily task limits never change.

---

## The numbers: every formula

All values below are for the **Academic Campaign** (12 sessions a day). Other campaigns scale them; the tables in the next section show Skill, and the formulas let you compute any custom size.

Notation: `T` = sessions you logged that day. `target` = the daily target (12 for Academic). `pass` = the pass threshold (6 for Academic). `mult` = your rank multiplier.

### Ranks, thresholds, multipliers, shield, season-end bonus

| Rank | From XP | Penalty multiplier | Shield size | Season-end bonus |
|---|---|---|---|---|
| Rookie | 0 | × 0.5 | none | carry cancelled |
| Veteran | 1,000 | × 0.75 | 60 | +5 |
| Elite | 2,200 | × 1.0 | 80 | +30 |
| Pro | 3,500 | × 1.0 | 80 | +50 |
| Master | 4,800 | × 1.25 | 100 | +75 |
| Grandmaster | 6,000 | × 1.5 | 120 | +150 |
| Legendary | 7,000 | × 1.5 | 120 | +300 |

Shield size = `round(80 × mult)`. The multiplier applies to penalties, so the higher you climb, the more a bad day costs. It also scales the weekly KD bonus.

### What you earn in a day

```
session XP   = 25 × deepFocus + 15 × productive + 10 × lightLearning
task XP      = 8 × small + 12 × medium + 24 × difficult        (after the limits below)
First Blood  = +5   if T ≥ 2 and at least one session is deep focus
target bonus = +30  if T ≥ target
streak bonus = 5 × min(streakDay − 1, 5)   (only on days you hit the target)
comeback     = +25  once, see below
milestone    = +25 (small) or +50 (major), once per season
```

**Task limits:** at most 3 small, 2 medium and 1 difficult task a day, and **no more than 3 tasks in total**. If you enter more, the extras are ignored, difficult first, then medium, then small. Only **one milestone per season** counts, small or major (a major one wins if you enter both).

**Streak.** The streak counts consecutive days on which you hit the target. The bonus is `5 × (streakDay − 1)` capped at `+25`: +0, +5, +10, +15, +20, then +25 every day from day 6. Miss the target and the streak resets to 0.

**Comeback.** After 3 or more zero-session days in a row (logged or unlogged), the comeback arms. The first day you reach `pass` sessions afterwards pays **+25**, once.

### What you lose in a day

```
procrastination = 15 per wasted half-hour
skipped task    = 25 per skipped planned task
under-target tier (only one applies):
    T = 0           → 75
    T < pass  (6)   → 45
    T < 9           → 20
    otherwise       → 0

penalty = min( 90 × mult ,  (procrastination + skipped tasks + tier) × mult )
```

Each amount is multiplied by the rank multiplier of the rank you held that day, and each is rounded. The total is capped at 90 × mult.

### The day's gain

```
gain = session XP + task XP + First Blood + target bonus + streak bonus + comeback − penalty
```

**Daily grade:**

| Grade | Gain |
|---|---|
| S | 300 or more |
| A | 250 or more |
| B | 200 or more |
| C | 120 or more |
| D | 0 or more |
| F | below 0 |

### Worked example: a strong day

Elite, 2,500 XP, on a 2-day streak. You log 6 deep focus, 4 productive, 2 light, plus one difficult, one medium and one small task.

```
sessions    = 6×25 + 4×15 + 2×10      = 230
tasks       = 24 + 12 + 8             =  44
First Blood                           =   5
target bonus (12 ≥ 12)                =  30
streak bonus (day 3: 5 × 2)           =  10
gain                                  = 319   → grade S
```

### Worked example: a bad day

Same player. You log 1 deep, 2 productive, 2 light (5 sessions) and report 2 wasted half-hours.

```
sessions    = 25 + 30 + 20            =  75
First Blood                           =   5
penalty     = (2×15 + 45) × 1.0       =  75      (5 < 6, so the 45 tier applies)
gain        = 75 + 5 − 75             =   5      → grade D
```

The streak is also reset because you missed the target.

### The rank shield, exactly

Every day's gain is first netted into **one number**, then applied to your XP and shield:

- **Positive:** the shield refills first, up to its size for your rank. Only what is left raises your XP.
- **Negative:** XP drops only as far as your current rank's threshold. After that the loss drains the shield. If the shield is empty, the rest comes off your XP, and you drop a rank, starting the new rank with a full shield.
- XP never goes below 0.
- When you rank up, the shield is set to the new rank's full size.

Example: shield 60, a net −25 day at your threshold leaves shield 35. You must refill those 25 with new XP before real XP rises again.

### Weekly bonuses (end of days 7, 14, 21 and 28)

Look at the last 7 days. `p` = days with `T ≥ pass`, `f = 7 − p`.

```
KD bonus     = round( p ÷ max(1, f) × 12 × mult )
Perfect Week = +30  if T ≥ target on all 7 days
```

Example: 6 pass days, 1 fail day, Elite (× 1.0): `6 ÷ 1 × 12 = 72`. If you passed all 7 days, `7 ÷ 1 × 12 = 84`.

Season XP never drops below 0. Carry-over and bonuses are added on top at season end (below).

---

## Campaigns and how they scale

Every number in a campaign is the Academic number multiplied by `q ÷ 12`, where `q` is the daily target in sessions (30-minute blocks):

```
q       = round(hours per day × 2)         (hours: 1 to 14 in half-hour steps, so q = 2 to 28)
scale   = q ÷ 12
pass    = ceil(q ÷ 2)
under-target middle tier = max(pass + 1, round(0.75 × q))

rank thresholds   = round to nearest 50 of (Academic threshold × scale)
bonuses, penalties, shield size, task and milestone XP = round(Academic value × scale)
grade cut-offs    = round to nearest 5 of (Academic cut-off × scale)
MVP hours         = round(q × 117 ÷ 7)
MVP bonus         = round to nearest 50 of (1000 × scale)
```

Session XP (25 / 15 / 10) and the daily task limits (3 / 2 / 1, max 3) do **not** scale.

### Academic and Skill side by side

| | Academic (q = 12) | Skill (q = 7) |
|---|---|---|
| Daily target | 12 sessions (6 h) | 7 sessions (3.5 h) |
| Pass threshold | 6 | 4 |
| Middle penalty tier | under 9 | under 5 |
| Veteran / Elite / Pro | 1,000 / 2,200 / 3,500 | 600 / 1,300 / 2,050 |
| Master / Grandmaster / Legendary | 4,800 / 6,000 / 7,000 | 2,800 / 3,500 / 4,100 |
| Season-end bonuses (Vet → Leg) | 5 / 30 / 50 / 75 / 150 / 300 | 3 / 18 / 29 / 44 / 88 / 175 |
| Target bonus | +30 | +18 |
| Streak step | 5 | 3 |
| First Blood | +5 | +3 |
| Comeback | +25 | +15 |
| Perfect Week | +30 | +18 |
| KD base | 12 | 7 |
| Procrastination / skipped task | −15 / −25 | −9 / −15 |
| Under-target tiers (middle / low / zero) | −20 / −45 / −75 | −12 / −26 / −44 |
| Daily penalty cap | −90 | −53 |
| Shield base | 80 | 47 |
| Task XP (small / medium / difficult) | 8 / 12 / 24 | 5 / 7 / 14 |
| Milestone XP (small / major) | 25 / 50 | 15 / 29 |
| Grade cut-offs (S / A / B / C) | 300 / 250 / 200 / 120 | 175 / 145 / 115 / 70 |
| MVP | 201 h and +1,000 XP | 117 h and +600 XP |

A custom campaign works the same way: enter your hours (1 to 14 a day), and the app shows the exact numbers before you start. For example, a 1-hour goal (q = 2) has Legendary at 1,150 XP and MVP at 33 h; a 14-hour goal (q = 28) has Legendary at 16,350 XP and MVP at 468 h.

> Because every number scales by the same ratio, putting in the same *fraction* of your target gets you roughly the same rank in any campaign. A 6-hour student and a 3.5-hour skill-builder are playing equally hard games.

---

## Seasons, carry-over, MVP and Sets

**Season.** 30 days. You can end it early with **End season early**; it is recorded as an early finish.

**Season-end rank bonus.** The bonus from the rank table is added to your final XP.

**Carry-over.** Your next season starts with a head start:

```
carry     = round( 15% × final XP )
next start = carry + rank bonus        (Rookie: carry is cancelled, you start on 0)
```

If your next campaign is a different one, the carry is rescaled by the ratio of the two campaigns' Legendary thresholds, both up and down:

```
rescaled carry = round( carry × newLegendaryThreshold ÷ oldLegendaryThreshold )
```

**MVP bonus.** A badge of honour above Legendary. You need to reach Legendary **and** log the MVP hours in the season (201 focused hours for Academic, about 6.7 hours a day). The bonus (+1,000 for Academic) is added right before the season ends, so it counts toward your final XP, your rank bonus and your 15% carry.

**Season messages.** Each final rank shows its own message when you end a season, from "Don't give up, you can still return to the battle" (Rookie) to "Mission complete. Legendary status secured. The battlefield remembers your name." (Legendary).

**Seasons Summary.** Every finished season gets a card: final rank, score, consistency, end date, how many days it ran, and the campaign you played. Cards are grouped by Set.

**Sets.** Seasons are grouped into **Sets**. **Set Reset** (at the bottom of the page) starts the next Set: season numbering restarts at Season 1, and XP, logged days, shield and streak go back to 0, with nothing carried over. Your past season cards are kept, each with its end date including the year, so two "Season 1"s can always be told apart. Set Reset asks you to confirm because it erases the current season.

---

## Music

Three tracks by Shaaz4U are built in:

| Track | Removable? |
|---|---|
| Shaaz4U – Numero Uno Full Version | No (the default) |
| Shaaz4U – Supersonic | Yes |
| Shaaz4U – EDM Club | Yes |

- **Mute** button at the top, next to the light/dark switch.
- **Next song** cycles through your list. The song also advances each time a season ends.
- **Add song** lets you add your own audio files (up to 25 MB each). They are stored in your browser only.
- **Remove** (tap twice to confirm) removes a song you added or one of the two removable built-in tracks. After removing built-in tracks, **Restore removed songs** brings them back.
- Browsers block autoplay until you interact, so music starts after your first tap or key press.

---

## Backup, privacy and your data

- **No account, no server, no analytics, no external requests.** The page makes no network calls. Fonts are your device's own.
- Progress is stored in your browser's `localStorage` (key `academic-campaign-v1`). Added songs are stored in `IndexedDB` (database `campaign-tracker-songs`).
- **Export progress** saves a `.json` file you can keep. **Import progress** reads one back, shows a preview, and asks before replacing what you have. Added songs are not part of the backup.
- Your light/dark choice is saved on the device too (the first time, the app follows your system setting).
- Both versions use the same storage keys, so when they are served from the same website (for example both on GitHub Pages), they share your progress and you can switch between the two looks freely.
- Clearing your browser data erases your progress. Export a backup now and then.

---

## Repository layout

```
goalxp/
├── README.md                  ← this file
├── LICENSE                    ← MIT
├── index.html                 ← GoalXP (game style)  → https://YOUR-USERNAME.github.io/goalxp/
└── minimalist/
    └── index.html             ← GoalXP (Minimalist)  → https://YOUR-USERNAME.github.io/goalxp/minimalist/
```

Release assets (attached on the Releases page, not stored in the repo):

```
goalxp.html                    ← same file as index.html
goalxp-minimalist.html         ← same file as minimalist/index.html
```

### Publishing steps (GitHub website, no command line needed)

1. Create a new public repository named `goalxp`.
2. **Add file → Upload files.** Upload `README.md`, `LICENSE` and `index.html` (the game-style file, renamed from `goalxp.html`). Commit.
3. Upload the `minimalist` folder too: on the same **Upload files** page, drag the whole `minimalist` folder (containing `index.html`, the renamed `goalxp-minimalist.html`) into the drop area. Chrome, Edge and Firefox accept folders. The ready-made folder structure is in `goalxp-repo.zip`; unzip it and drag its contents in.
4. **Settings → Pages**: under *Build and deployment* choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save. After a minute your links above go live.
5. **Releases → Draft a new release**: tag `v1.0.0`, title `GoalXP v1.0.0`. Drag in `goalxp.html` and `goalxp-minimalist.html` as release assets. Publish. The `releases/latest/download/...` links in this README now work.
6. Replace `YOUR-USERNAME` in this README with your username and commit.

---

## Technical notes

- Each version is a **single self-contained HTML file** with no dependencies, no build step and no libraries. The songs are embedded inside it as base64, which is why each file is a few megabytes.
- The scoring engine is plain JavaScript between the markers `/*ENGINE-START*/` and `/*ENGINE-END*/`. It is a pure function: `replay()` recomputes the whole season from the raw daily entries, which is why editing an old day always leaves every total consistent.
- The two versions differ only in layout, colours and the "next step" guidance. The engine, rules and saved data format are identical.
- Works in current Chrome, Edge, Firefox and Safari, on desktop and phone. The sprint timer uses a timestamp, so it stays accurate while the tab is in the background; it asks the browser to keep the screen awake where supported.
- Want to change a number? Rank thresholds, bonuses and penalties are in the `mk()` function inside the engine. Edit, save, reopen.

---

## FAQ

**Is this an app I can install?** It runs in the browser. On a phone, use "Add to Home Screen" for an app-like icon. A store app would need a separate wrapper.

**Can I cheat?** Yes, easily. It is a mirror, not a judge. The rule is in the tour for a reason: be honest with yourself.

**Why do I lose XP on days I do nothing?** That is the point. In the games this is modelled on, ranks are earned *and* defended.

**Can I use it for something other than studying?** Yes. Pick Skill or Custom and name it anything: fitness, writing, coding, music practice.

**I lost my progress.** Progress is stored per browser and per device. If you exported a backup, use **Import progress**. If not, it cannot be recovered.

**Can I change the point values?** Yes, see the technical notes. The in-app **Rules** section always reflects the numbers of your running campaign.

---

## Credits and licence

- **Design and idea:** the author of this repository.
- **Code:** written by [Claude](https://claude.ai) (Anthropic) from the author's specification.
- **Music:** the built-in tracks are by **Shaaz4U** and are **not** covered by the MIT licence. They are included so the app has a soundtrack. If you reuse or fork the code, please replace them with music you have the right to use.
- **Code licence:** [MIT](LICENSE). Use it, change it and share it.
- GoalXP is an independent project. It is not affiliated with, endorsed by or connected to any game publisher.

*Rookie today. Legendary in 30 days?*
