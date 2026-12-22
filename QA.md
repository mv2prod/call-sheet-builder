# Call Sheet Builder — QA / flaw-hunt script

You are reviewing a free, offline, single-file web tool before launch. Open the live tool, work through every case below, and report what's broken. **Goal: find flaws** — parsing mistakes, lost edits, layout breaks, anything that would embarrass a filmmaker who relies on it.

- **Live tool:** https://mv2prod.github.io/call-sheet-builder/
- **Source:** https://github.com/mv2prod/call-sheet-builder/blob/main/index.html

For each issue give: **Input** (exact text / steps) → **Expected** → **Actual**, plus the source line(s) if you can. Rank most-severe first and say clearly whether to **hold launch**. It's a browser tool — test in a real browser, not by reading code alone. Note any console errors.

## How it's meant to work
Type the shoot day in the textarea (a project-name field is separate). Top lines: `Date:`, `General call:`, `Wrap:`, `Conditions:`. Sections start with `#` (`# Locations`, `# Schedule`, `# Crew`, `# Notes`). Crew lines are `Role: Name, phone, email`. It builds a one-page, US-Letter, fully editable call sheet (tap any field), stored in `localStorage`, that prints/saves to PDF.

## 1 · Parsing
Build the example (click "Load an example"), then also try:
- Times: `7a`, `7:00 AM`, `7:00a`, `12p`, `12:00 PM`, `7:30-8` on schedule lines — all should read as the time, with the rest as the description.
- Crew role → department: `Director:` must land in **Production** (not Camera), `DP:`/`1st AC:` in **Camera**, `Gaffer:`/`Key Grip:` in **G&E**, `Sound:` in **Sound**, `HMU:`/`Wardrobe:` in **Art & Wardrobe**, `Talent:`/`Actor:` in **Talent**. An unknown role (e.g. `Craft Services:`) should go to **Crew**, not vanish.
- Contacts: `DP: Jordan Lee, 704-555-2222, jordan@lee.co` → name `Jordan Lee`, contact shows phone **and** email on one line. A person with no contact shows just the name. Try a person with only an email, only a phone, and both.
- Colon-less crew: `Jordan Lee — DP — 704-555-2222` and `DP Jordan Lee 704-555-2222` — do they still get a role, name and contact?
- Conditions: `Conditions: Partly cloudy, 48°F · Sunrise 7:10a / Sunset 6:02p` → weather chip shows a cloud-ish icon + "Partly cloudy · 48°", plus sunrise and sunset chips. Try `Rain`, `Snow`, `Windy` — does the weather icon change?
- Locations: `Set:`, `Crew parking:`, `Nearest hospital:` get the right icons (pin / P / cross). A line with no `#` section but a location-ish label should still be found.

## 2 · Editing (the whole sheet is tap-to-edit)
- Tap and change: the project title, date (does the top-right date **and** the strip date both update?), general call, wrap, each conditions chip, a location, a crew name/role/contact, a schedule time/description, the notes.
- Add/delete: `+ Add location`, `+ Add` person in a department, `+ Add department`, `+ Add schedule row`, and the ✕ delete on each. Delete the **only** person in a department — does the empty department disappear?
- Refresh the page after edits — do they survive? (localStorage)

## 3 · Rebuild safety
- Build a sheet, edit a few fields, click **Re-type sheet**, leave the text unchanged, click Build again → edits should be **kept**.
- Now change the text and Build → it should warn ("Tap again to rebuild…") and only replace on the second tap.

## 4 · Two tabs
- Open the tool in two tabs. Build in A. In B, edit something. Back in A, edit something else. Confirm neither tab silently wipes the other's work (a stale tab should not overwrite a newer sheet).

## 5 · Print / PDF  *(the main deliverable)*
- Print / Save PDF for the example. Expected: a clean **one-page** US-Letter sheet with proper margins, **no** edit controls (+ Add, ✕), **no** grey placeholder text in empty fields, and sections not split awkwardly across a page break. A very large crew may run to a 2nd page — check the break is clean.
- Check the tiny "Created by…" credit prints at the bottom.

## 6 · Mobile & volume
- At 320px and 390px wide: no horizontal scrolling; crew collapses to one column; everything legible and tappable.
- Build a big day: 3 departments of 6 people each, 15 schedule rows, 5 locations, long names and long notes. Does anything overflow, misalign, or break?

## 7 · Optional Auto-fill (online enrichment)
There's a "✨ Auto-fill weather + nearest hospital" button above Locations. It's opt-in; the rest of the tool is offline.
- With a real Set location (e.g. the example's Charlotte address) and a Date **within ~16 days**, click it. Expected: the conditions chips update with real weather + temp + sunrise/sunset, and a "Nearest hospital" location is added/updated with a name/address + distance. A clear status note should report what it filled.
- Remove the Date and click again → it should still try the hospital and tell you to add a Date for weather. Remove the Set location → it should ask you to add one, not crash.
- Use a nonsense location (`asdfghjkl`) → it should fail gracefully with a "couldn't fetch / fill manually" message, **never hang**.
- Confirm it never blocks the UI: the button says "Fetching…" then resolves; nothing freezes. Note if any call takes more than ~20s or spins forever (the hospital source, Overpass, is sometimes overloaded — a graceful failure is fine, a hang is not).
- Confirm the Auto-fill button and its note do **not** appear in the printed/PDF output.

## 8 · Empty / junk input
- Build with an empty textarea → it should prompt for input, not crash.
- Lines that are just a `#` heading with nothing under it, blank lines, emoji, trailing commas — handled gracefully?

Report everything you find.
