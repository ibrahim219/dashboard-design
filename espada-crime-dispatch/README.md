# Espada Crime Dispatch — Interface Design Dossier

INS 204 (Introduction to Systems Analysis and Design), University of Lagos.
Software Designer deliverable for Team Espada's Halogen Group case study.

`index.html` is a self-contained HTML/CSS mockup dossier — no build step, no
dependencies. Open it in any browser, or use the published Artifact link.

## What's in it

| § | Screen | Covers |
|---|--------|--------|
| 00 | Design language | Palette, semantic colour, type roles |
| 01 | Unified command dashboard | Alert feed + GPS map + client record on one pane; proximity engine results |
| 02 | Dispatch confirmation | One-click dispatch, multi-channel notify, MFA on high-risk commands |
| 03 | Live voice log | Real-time transcription and entity extraction for control room operators |
| 04 | Field resolution form | Mobile-responsive guard close-out, sealed GPS/timestamp block, receipt |
| 05 | Dispatch chain | Five stages from alarm to sealed record, against the manual step each replaces |

Screens 01–04 map to the three Software Designer action items in the team task
breakdown (dashboard wireframes, NLP interface, mobile web form). Numbered
callouts under each screen are the presentation talking points.

## Design rules the mockups follow

1. **Colour is reserved for state.** The oxblood brand accent never appears on an
   incident, so red/amber/green/blue mean exactly one operational thing each.
2. **Mono type = machine-captured, sans type = human-entered.** A dispatcher can
   tell at a glance which values a person could have typed.
3. **Nothing the phone already knows is typed.** The field form is taps plus one
   optional voice note; GPS, timestamps and IDs are sealed and non-editable.

## Notes

- Single-theme dark by intent — a fusion centre runs its screens dark. Every
  colour is painted explicitly rather than inherited.
- Fixed-width console mockups sit in horizontally scrollable frames so they
  never squash; the page itself never scrolls sideways.
- All sites, guards, call signs, contacts and reference numbers are fictional.
