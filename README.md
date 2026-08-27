# Dashboard Design — Espada Crime Dispatch

**INS 204 · Systems Analysis & Design**  
*Team Espada · Halogen Group Case Study*

---

## 🎨 View the Mockup

**Live preview (GitHub Pages deploying — give it 2 min):**  
→ https://ibrahim219.github.io/dashboard-design/espada-crime-dispatch/index.html

**View source on GitHub:**  
→ [`espada-crime-dispatch/index.html`](espada-crime-dispatch/index.html)

**Quick view (raw HTML):**
→ https://raw.githubusercontent.com/ibrahim219/dashboard-design/main/espada-crime-dispatch/index.html

---

## 🎯 What's Inside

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

## ✏️ How to Edit

### Option 1: Edit Directly on GitHub (Easiest)
1. Open [`espada-crime-dispatch/index.html`](espada-crime-dispatch/index.html)
2. Click the **pencil icon** (top right, "Edit this file")
3. Make your changes to the HTML/CSS
4. Scroll down → **Commit changes** → add a message → **Commit**

### Option 2: Clone & Work Locally
```bash
git clone https://github.com/ibrahim219/dashboard-design
cd dashboard-design/espada-crime-dispatch

# Open in browser to preview
open index.html

# Edit in your favorite editor, then:
git add index.html
git commit -m "Your description"
git push
```

### Option 3: Online Editors
- **GitHub Codespaces** → Click Code → Codespaces tab (free for personal repos)
- **Glitch** → Import this repo for instant live preview + edit
- **GitPod** → Open in browser with `https://gitpod.io/#github.com/ibrahim219/dashboard-design`

---

## 🎨 Design Rules

Two core principles guide every screen:

1. **Colour is reserved for state**  
   The oxblood brand accent (#A32E3E) never appears on an incident. When something turns red/amber/green/blue, it means exactly one operational thing.

2. **Mono type = machine-captured, sans = human-entered**  
   IBM Plex Mono shows GPS coordinates, timestamps, IDs (system data).  
   IBM Plex Sans shows everything a human wrote (descriptions, notes).

---

## 📊 Dashboard Overview

- **Left:** Full-width GPS map with incident pins, patrol units, geofence boundaries
- **Right:** Incident summary + Proximity Engine (top 3 closest units ranked by distance & ETA)
- **Bottom:** Pre-filled Dispatch button → modal with MFA gate

---

## 🚀 Next Steps

- **Wednesday site visit** → Gather layout notes from Halogen's current screens  
- **Refine based on feedback** → Update dashboard to match their real workflow
- **Final presentation** → Screenshot into INS 204 slide deck

---

## 🤝 Contributing

All team members welcome to:
- Edit screens directly on GitHub
- Suggest improvements via issues
- Refine layouts before the presentation
- Add annotations or notes

Just click the pencil icon and commit your changes.

---

**Status:** Ready for INS 204 presentation  
**Live:** https://ibrahim219.github.io/dashboard-design/  
**Last updated:** August 27, 2026
