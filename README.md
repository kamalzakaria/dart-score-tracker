# Oche — Dart Score Tracker

A single-file dart scorer for 101 / 301 / 501 and friends. No names, no accounts, no build step — open it and throw.

## Deploying to GitHub Pages

Everything lives in `index.html` (no dependencies, no external requests), so Pages needs nothing but the file:

```bash
git init
git add index.html README.md
git commit -m "Add dart score tracker"
git branch -M main
git remote add origin git@github.com:<you>/dart-tracker.git
git push -u origin main
```

Then in the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`. It goes live at `https://<you>.github.io/dart-tracker/` within a minute or so.

To try it first, just open `index.html` in a browser — it works straight off the filesystem.

## Entering scores

**You never do any arithmetic.** Tap the multiplier (Single / Double / Treble), then the number the dart landed in. The app adds it up, subtracts it, and hands the darts to the next player after the third one.

- The multiplier resets to Single after every dart, so a plain 20 is one tap.
- `Miss`, `25` (outer bull) and `Bull` (50) are along the bottom.
- `⌫` takes back the dart you just entered.
- Each dart is judged the moment it lands: it can win the leg on dart one, or bust you on dart two, in which case the rest of the visit is never thrown.

If you'd rather call the score the old way, **Score entry → Turn total** in setup gives you a plain number pad where you type one total per turn.

Keyboard, for desktop: `S` / `D` / `T` set the multiplier, `Backspace` takes back a dart, `U` undoes the last visit, `?` opens the scoring guide.

## What it does

- **1–6 players**, numbered rather than named.
- **Games:** 101, 170, 301, 501, 701 — counting **down** to zero (classic) or **up** to the target.
- **Match length:** first to 1, 2, 3, 5 or 7 legs, tracked with pips on each player card.
- **Round limit:** unlimited, or 10/15/20/30 — if nobody checks out in time, the closest score takes the leg.
- **Double out** (on by default), properly enforced: because the app knows each dart, landing on zero with anything but a double is a bust, and so is leaving exactly 1.
- **Bust** gets a suitably loud full-screen animation and tells you which dart did it. The score reverts to where the visit started.
- **Checkout hints** that respect how many darts you have left: 170 with three darts shows `T20 T20 BULL`; 41 with two shows `1 D20`.
- **Live scores** that tick down dart by dart, **true 3-dart averages**, undo, and a tappable dartboard guide explaining what every ring is worth.
