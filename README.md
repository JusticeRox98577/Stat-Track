# Stat-Track

A single-file live stats tracker for **USA 🇺🇸 vs Belgium 🇧🇪** — World Cup Round of 16.

## Use it

Open `index.html` in any browser (double-click it, or host it anywhere). No build, no install.

## What it does

- **Live scoreboard** — score + match minute, with a pulsing live indicator.
- **Match stats** — possession, shots, shots on target, corners, fouls, shown as side-by-side comparison bars.
- **Knockout aware** — tracks the penalty shootout and shows an "advances to the Quarter-finals" banner once the tie is settled (extra time / pens).
- **Key events** — a timeline of goals/cards you can add as they happen.
- **Auto-refresh** — polls [TheSportsDB](https://www.thesportsdb.com) free feed every 20s for the score and match state when the match is listed.
- **Manual mode** — if the feed has no live data, click **✎ Manual mode** and enter what you see on the broadcast. Everything saves to your browser, so a refresh won't lose it.

## Notes

- "Live" data depends on TheSportsDB carrying the match; national-team friendlies aren't always covered in real time. Manual mode is the reliable fallback.
- Informational only — not a betting tool. Bet responsibly.
