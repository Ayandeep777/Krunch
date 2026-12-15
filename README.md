# Munch Protein: Democratizing Daily Protein for Young Urban India

**Institution:** Indian Institute of Management Jammu (IIM Jammu) | MBA Trimester 5  
**Course:** Product & Brand Management (PBM — 3 Credits)  
**Target Company:** Nestlé India Ltd.

## Group 3 Roster
- **MBA25065** — Bibin M
- **MBA25103** — Harith Krishna P
- **MBA25108** — Hasna Babu
- **MBA24057** — Ayandeep Maji
- **MBA25064** — Bharathwaj P
- **MBA25033** — Ananya Arzare
- **MBA25097** — Gourav Das

---

## Repository Contents
- `index.html` — Root entry page for static web hosting (identical build of `Munch_Protein_World.html`).
- `Munch_Protein_World.html` — Self-contained single-file 3D interactive web presentation (~6.53 MB, with Three.js and visual assets embedded directly).
- `STORYBOARD.md` — 16-scene storyboard mapping all 7 PBM project journey steps and brand equity frameworks.
- `.nojekyll` — Prevents GitHub Pages from filtering files through Jekyll.

---

## Interactive Presentation Controls
- **Navigate Slides (1–16):** Mouse scroll, `←` / `→` / `↑` / `↓`, `Space`, `PageUp` / `PageDown`, or the bottom dock arrows (`←` / `→`). After Slide 16, advancing loops smoothly back to Slide 01 (or use **`Loop to 01 ↻`** on Slide 16).
- **Expand Any Slide:** Click **`⤢ Expand`** on any slide card (or press **`E`**) to enlarge that card full-center; click **`⤡ Back to City`** (or press **`Esc`**) to return to the 3D city before scrolling onward.
- **Overhead City Map:** Click **`City Map`** (or press **`M`**) to jump directly to any of the 16 Nestlé City landmarks.
- **Speaker Notes:** Click **`Notes (N)`** (or press **`N`**) for the presenter script on each stop.
- **Faculty PDF Handout:** Click **`Share / PDF`** → **`Save 16-Slide Faculty PDF`** to print or save all 16 slides cleanly one per page.
- **Theme Toggle:** Click **`☀` / `☾`** in the top-right bar to switch between **Golden Day** and **Cacao Night**.
- **3D Mascot & Landmark Interactions:**
  - Hover near or over the **Running Munch** bar mascot on the road to make him turn and wave back; scroll speed controls his running stride (`🏃 Run Munch` toggles continuous laps).
  - Hover/click competitor bars on **Slide 04**, toggle **Explode 3D Wafer Layers** & **Milk vs. Roasted Millet** on **Slide 08**, compare **Munch / KitKat / Nestlé a+** on **Slide 10**, illuminate tiers on **Slide 11**, add to cart on **Slide 13**, and toggle substitution sensitivity (`5% / 10% / 15%`) on **Slide 14**.

---

## How to Deploy the Site

### Option 1: GitHub Pages (Recommended)
Because `index.html` and `.nojekyll` are already at the root of the `main` branch:
1. Open your repository on GitHub: `https://github.com/Ayandeep777/Protein_Munch/settings/pages`
2. Under **Build and deployment → Source**, select **Deploy from a branch**.
3. Under **Branch**, select **`main`** and folder **`/ (root)`**, then click **Save**.
4. Wait ~1–2 minutes for GitHub Pages to finish building, then open your live link:
   `https://ayandeep777.github.io/Protein_Munch/`

### Option 2: Vercel or Netlify (Instant Static Hosting)
Clone or download this repository, then deploy the root folder directly:
- **Vercel CLI:**
  ```bash
  npx vercel --prod
  ```
- **Netlify CLI:**
  ```bash
  npx netlify-cli deploy --prod --dir .
  ```
  *(Or drag and drop the repository folder directly onto [Netlify Drop](https://app.netlify.com/drop).)*

### Option 3: Local Server or Offline Sharing
- **Offline (Zero Internet / Zero Server):** Download `Munch_Protein_World.html` (or `index.html`) and double-click it to open directly in Chrome, Edge, or Safari. All Three.js scripts and embedded product/persona visuals work offline.
- **Local HTTP Preview:**
  ```bash
  npx serve .
  ```
  Then open the printed `http://localhost:...` URL in your browser.
