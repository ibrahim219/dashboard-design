# Dashboard Design — Espada Crime Dispatch

**INS 204 · Systems Analysis & Design**  
*Team Espada · Halogen Group Case Study*

---

## 📱 View the Mockup

**Live interactive mockup:**  
→ **[View Full Design](https://ibrahim219.github.io/dashboard-design/espada-crime-dispatch/index.html)**

Or explore directly in this repo:  
- [`espada-crime-dispatch/index.html`](espada-crime-dispatch/index.html) — Complete five-screen dossier

---

## 🎨 What's Inside

Five screens covering the complete dispatch workflow:

| Screen | Focus |
|--------|-------|
| **00** | Design language — palette, color semantics, typography |
| **01** | Unified dashboard — map, incident queue, proximity engine |
| **02** | Dispatch confirmation — pre-filled modal, MFA gate |
| **03** | Voice log — live transcription, entity extraction |
| **04** | Field form — mobile close-out, sealed GPS/timestamp |
| **05** | Dispatch chain — five stages (alarm → sealed record) |

---

## 🛠️ How to Edit

### Option 1: Edit in GitHub
1. Go to [`espada-crime-dispatch/index.html`](espada-crime-dispatch/index.html)
2. Click the **pencil icon** (Edit this file)
3. Make changes to the HTML/CSS
4. Commit with a clear message

### Option 2: Clone & Edit Locally
```bash
git clone https://github.com/ibrahim219/dashboard-design
cd dashboard-design/espada-crime-dispatch

# Open in your browser
open index.html

# Edit in your editor, then push
git add index.html
git commit -m "Description of changes"
git push
```

### Option 3: Use an IDE
- **VS Code** → "Open with Code" on the file
- **GitHub Codespaces** → Click Code → Codespaces tab
- **Glitch** → Import this repo for live preview

---

## 💡 Design Rules

Two core rules guide every screen:

1. **Colour is reserved for state**  
   The oxblood brand accent never appears on an incident, so red/amber/green/blue mean exactly one operational thing each.

2. **Mono type = machine-captured, sans = human-entered**  
   A dispatcher can tell at a glance which values a person could have typed.

---

## 📊 Dashboard at a Glance

**Left side:** Full-width GPS map with incident pins, unit positions, and geofence boundaries  
**Right side:** Incident summary + proximity engine (top 3 closest units ranked by distance/ETA)

---

## 🚀 Next Steps

- **Wednesday site visit** → Gather real layout notes from Halogen's current screens
- **Refine dashboard** → Update mockup to match their actual operator workflow
- **Prepare presentation** → Screenshot screens into final deck

---

## 👥 Contributing

This is a live design — all contributors welcome to:
- Suggest layout improvements
- Refine mockups
- Add annotations
- Report issues

Open an issue or pull request with your changes.

---

**Status:** Ready for INS 204 presentation  
**Last updated:** August 27, 2026
