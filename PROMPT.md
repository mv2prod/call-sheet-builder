# Call Sheet Builder — the "brain"

This is the remixable prompt behind the [Call Sheet Builder](https://mv2prod.github.io/call-sheet-builder/). Hand it to any capable AI (Claude, etc.) to rebuild the tool or make your own variant — your branding, your sections, your fields.

Everything is one file, no dependencies, works offline.

---

## Prompt

> Build me a single self-contained `index.html` **call sheet builder** — no frameworks, no build step, no network calls, works fully offline. Vanilla HTML/CSS/JS only. It must do this:
>
> **Input screen.** A project-name field and one big textarea. The user types the shoot day in plain text. Parse it:
> - Top lines anywhere: `Date:`, `General call:` (or `Call:`/`Crew call:`), `Wrap:`, `Conditions:` (or `Weather:`).
> - Sections started by a `#` heading: **Locations**, **Schedule**, **Crew**, **Notes**.
> - **Conditions** → parse into weather word (sunny/cloudy/rain/…), temperature (e.g. `54°F`), sunrise and sunset times. Show each as a small rounded chip with a matching inline-SVG icon (sun/cloud/rain/…, sunrise, sunset).
> - **Locations** → `Label: value` lines (Set, Crew parking, Nearest hospital, …). Give each a small icon (map-pin by default, a "P" for parking, a cross for hospital).
> - **Schedule** → lines that start with a time (`7:00a`, `8:00 AM`, `12:00p`); split into time + description.
> - **Crew** → `Role: Name, phone, email` (phone/email optional). Auto-group people into departments (Production, Camera, G&E, Sound, Art & Wardrobe, Talent, Post) by matching the role to a keyword list; anything unknown goes to "Crew". Pull a phone (regex) and an email (regex) out of the line into a small contact string.
>
> **Built sheet.** Render a clean, **US-Letter, one-page** document (a white page, ~816px wide, with comfortable internal margins). Layout, top to bottom:
> 1. Header: "Call Sheet" (serif) on the left, "CALL SHEET" + date on the right.
> 2. Project title (uppercase) + a small count line.
> 3. A strip: a big **General Call** time (accent color) with a clock icon, plus Date and Est. Wrap.
> 4. Conditions chips (icons).
> 5. **Locations** (icon-led, compact grid).
> 6. **Schedule** (time-led list) — this is the priority, keep it prominent and above crew.
> 7. **Crew & contacts** at the bottom, compact, in **two columns**, grouped by department; each person is one line: `ROLE  Name  ·  phone · email`, with the contact in a notably smaller font so it stays on one line.
> 8. **Notes.**
> 9. A tiny "Created by …" credit line at the very bottom (so the sheet stays white-label up top and won't look like another company's call sheet).
>
> **Everything is editable** in the built sheet — every field is `contenteditable`; tap to change. Add/delete rows for locations, schedule and crew; add a department. Keep edits in `localStorage` so a refresh restores the sheet; guard against two tabs overwriting each other (stamp a revision + tab id, and on save adopt a newer version instead of clobbering it).
>
> **Print:** a `@media print` rule and `@page { size: letter }` so it prints/saves to a clean one-page PDF — hide the editor, toolbar, add/delete buttons; empty fields print blank (no placeholder text).
>
> **Style:** warm paper background, near-black ink, ONE accent color, a serif italic for small accents, system sans for everything else (no web-font downloads). Flat — no drop shadows. Keep it legible but compact so a full crew doesn't take over the page.

---

## Make it yours

- Swap the accent color and the credit line for your own.
- Add sections (meals, walkie channels, safety/COVID, vendors) by adding a `#` heading keyword and a render block.
- Change the department list / role keywords to match how your team is organized.
- Add fields to each person (call time per person, pickup, agency).

Built with Claude by [MV2 Productions](https://mv2prod.co).
