# Call Sheet Builder

Type your shoot day the way you'd text it to the crew. Get a clean, one-page call sheet you can edit line by line, print, or save to PDF — call times, conditions (as weather / sunrise / sunset icons), locations, a time-led schedule, and crew grouped by department.

**[→ Open the tool](https://mv2prod.github.io/call-sheet-builder/)** · Free · No sign-up · Works offline (with one optional online auto-fill).

A free tool from [MV2 Productions](https://mv2prod.co). Built with Claude.

---

## What it does

- **Reads plain text.** Paste your day; it picks up the date, general call, wrap, conditions, locations, schedule and crew.
- **Crew auto-grouped by department** (Production, Camera, G&E, Sound, Art & Wardrobe, Talent, Post) from the role you type.
- **Conditions as icons** — weather + temp, sunrise, sunset.
- **Fully editable** — tap any field to fix it, add or delete rows, add departments.
- **One-page, US-Letter** — prints and exports to PDF cleanly; empty fields print blank.
- **Optional Auto-fill** — one button pulls real **weather + sunrise/sunset** for your date and the **nearest hospital** for your Set location ([Open-Meteo](https://open-meteo.com) + [OpenStreetMap](https://www.openstreetmap.org)). It's opt-in; the manual, offline entry stays the default.
- **Private + offline by default** — everything is stored in your browser (`localStorage`); no account, no server. The only time anything leaves your device is if you tap **Auto-fill**, which sends your date + Set location to those two services.

## How to type it

Top lines (anywhere):

```
Date: Saturday, January 10
General call: 7:00 AM
Wrap: 6:00 PM
Conditions: Sunny, 54°F · Sunrise 7:34a / Sunset 5:28p
```

Then sections, each started with a `#` heading:

```
# Locations
Set: 123 S Tryon St, Charlotte NC
Crew parking: lot on W 4th St
Nearest hospital: Atrium Health Main, 1000 Blythe Blvd

# Schedule
7:00a Crew call / breakfast
8:00a Scene 1 — INT kitchen, wide
12:00p Lunch

# Crew
Director: Maurice Victor, 704-555-1234, maurice@email.co
DP: Jordan Lee, 704-555-2222
Gaffer: Chris Day
Talent: Jane Doe

# Notes
Closed-toe shoes on set. Watch the loading zone.
```

- **Crew** lines are `Role: Name, phone, email` (phone and email are both optional; either or both show).
- **Schedule** lines start with a time.
- **Locations** are `Label: value`.

Anything it reads wrong, just **tap it in the built sheet** to fix.

## Two ways to use it

1. **Ready to use** — open the link above and go.
2. **Remix it** — [`PROMPT.md`](PROMPT.md) is the "brain": hand it to any capable AI to rebuild this tool or spin your own variant (different sections, your own branding, extra fields).

## Part of a free toolkit for filmmakers

- [Gear Packing Checklist](https://mv2prod.github.io/gear-packing-checklist/)
- [Shot List Builder](https://mv2prod.github.io/shot-list-builder/)
- **Call Sheet Builder** (this one)

## License

[MIT](LICENSE) — free to use, modify and share.
