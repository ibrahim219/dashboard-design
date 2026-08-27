# Dashboard Design — Espada Crime Dispatch

**INS 204 · Systems Analysis & Design**
*Team Espada · Halogen Group Case Study*

---

## View the mockup

**Works right now, no setup:**
→ [Open the rendered mockup](https://htmlpreview.github.io/?https://github.com/ibrahim219/dashboard-design/blob/main/espada-crime-dispatch/index.html)

**Once GitHub Pages is switched on** (see below):
→ https://ibrahim219.github.io/dashboard-design/

**Read the source:**
→ [`espada-crime-dispatch/index.html`](espada-crime-dispatch/index.html)

> Note: the `raw.githubusercontent.com` URL serves the file as plain text, so it
> shows the code rather than the design. Use one of the links above instead.

---

## Turning on GitHub Pages (one-time, ~30 seconds)

Pages has to be enabled in the repo settings — pushing the files is not enough.
Only the repo owner can do this:

1. Open **[Settings → Pages](https://github.com/ibrahim219/dashboard-design/settings/pages)**
2. Under **Build and deployment → Source**, choose **Deploy from a branch**
3. Set **Branch** to `main` and the folder to **`/ (root)`**
4. Click **Save**
5. Wait 1–2 minutes, then reload https://ibrahim219.github.io/dashboard-design/

Until that is done, that URL returns a 404 — which is expected, not a broken build.

---

## What's inside

Five screens covering the dispatch workflow, alarm through sealed record:

| § | Screen | Focus |
|---|--------|-------|
| 00 | Design language | Palette, semantic colour, type roles |
| 01 | Unified command dashboard | Map, incident detail, proximity engine |
| 02 | Dispatch confirmation | Pre-filled modal, multi-channel notify, MFA gate |
| 03 | Live voice log | Real-time transcription and entity extraction |
| 04 | Field resolution form | Mobile close-out, sealed GPS/timestamp, receipt |
| 05 | Dispatch chain | Each stage against the manual step it replaces |

Screens 01–04 map to the three Software Designer action items in the team task
breakdown (dashboard wireframes, NLP interface, mobile web form). The numbered
callouts under each screen are the presentation talking points.

---

## How to edit

### On GitHub (no clone needed)
1. Open [`espada-crime-dispatch/index.html`](espada-crime-dispatch/index.html)
2. Click the **pencil icon** (Edit this file)
3. Change the HTML/CSS
4. **Commit changes** at the bottom

The file is a single self-contained page — all CSS is in one `<style>` block near
the top, and the design tokens (colours, fonts, spacing) are the `:root` variables
right at the start of it. Changing a token updates every screen at once.

### Locally
```bash
git clone https://github.com/ibrahim219/dashboard-design
cd dashboard-design/espada-crime-dispatch
# open index.html in any browser — no build step, no dependencies
```

---

## Design rules

1. **Colour is reserved for state.** The oxblood brand accent (`#A32E3E`) never
   appears on an incident, so red / amber / green / blue each mean exactly one
   operational thing.
2. **Mono type = machine-captured, sans type = human-entered.** A dispatcher can
   tell at a glance which values a person could have typed and which the system
   sealed.
3. **Nothing the phone already knows is typed.** The field form is taps plus one
   optional voice note; GPS, timestamps and IDs are captured and non-editable.

---

## Notes

- Single-theme dark by intent — a fusion centre runs its screens dark.
- Fonts load from Google Fonts, so a fully offline machine falls back to system faces.
- All sites, guards, call signs, contacts and reference numbers are fictional.

---

## Next steps

- **Site visit** — collect notes on how Halogen's current operator screens are laid out
- **Refine** — rework the dashboard against what the walkthrough shows
- **Present** — screenshot the screens into the INS 204 deck
