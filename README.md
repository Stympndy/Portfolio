<div align="center">

# 👋 Satyam Pandey — Portfolio 2026

**One page. One WebGL canvas. A camera that flies.**

A scroll-driven 3D journey through a particle field — nine sections floating in glass panels over it.

[🌐 **View it live →**](https://portfolio.stym4pndy.workers.dev/)

![three.js](https://img.shields.io/badge/3D-three.js%200.160-ff5b2e?style=flat-square)
![No framework](https://img.shields.io/badge/framework-none-0a0a0b?style=flat-square)
![No build step](https://img.shields.io/badge/build%20step-none-0a0a0b?style=flat-square)
![One file](https://img.shields.io/badge/site-one%20index.html-0a0a0b?style=flat-square)
![Cloudflare Workers](https://img.shields.io/badge/hosted-Cloudflare%20Workers-f38020?style=flat-square)

</div>

---

## ✨ What's inside

- 🏠 **Hero** — name, lede, Email / Download résumé / GitHub / LinkedIn, four key numbers
- 🧑‍💻 **About me** — three paragraphs + a facts table (based in, studying, focus, career objective)
- 🛠️ **Technical skills** — six cards: languages, frontend, backend, AI / ML, databases, tools
- 🚀 **Projects** — YatraAI, DocuMind, EcoQuest Glow — screenshot, notes, stack line, live / source links
- 🎓 **Education** — B.Tech CSE (CGPA 7.51 / 10, 2023–2027), 12th, 10th
- 💼 **Experience** — CodeAlpha and Oasis Infobyte internships
- 🏅 **Certifications** — AWS, Microsoft, Accenture (Forage), FutureSkills PRIME
- 📬 **Contact** — email, phone, copy-email button, send-a-message link
- 🔗 **GitHub / LinkedIn** — two link cards
- 💬 **Ask my résumé** — a chat box that answers common questions from a keyword table

---

## 🧱 The stack

| Layer | What it is |
| --- | --- |
| 📝 Markup | HTML5, one file — semantic sections, no templating |
| 🎨 Styling | hand-written CSS3 — custom properties, grid + flexbox, `clamp()` type scale, `@keyframes` |
| 🌌 3D | **three.js 0.160** via an ES-module import map (jsDelivr) — WebGL, particle field, wireframe objects |
| ⚙️ Logic | vanilla JS — scroll reveal, active-section nav, count-up, chat matcher, copy email, hover effects |
| 🔤 Fonts | Space Grotesk + JetBrains Mono, embedded as base64 `woff2` (no network request) |
| 🖼️ Images | three WebP screenshots at 1280 × 800 |
| ☁️ Hosting | GitHub → Cloudflare Workers (Workers Builds), redeploys on every commit to `main` |

> No framework · no build step · no backend · no analytics

---

## 🔧 Under the hood

### 🎥 Scroll → camera

The camera starts at `z = 8` and ends at `z = −92` as the page scrolls top to bottom.

| Value | Rule |
| --- | --- |
| Depth | `z = 8 − 100·p` |
| Sideways drift | `x = 1.6 · sin(3πp)` |
| Height drift | `y = 0.9 · cos(2πp)` |
| Smoothing | scroll value lerped by `0.06` per frame |
| Look ahead | `lookAt(0, 0, z − 8)` |

`p` is the scroll progress, 0 → 1. The position is smoothed every frame, so the camera glides instead of jumping.

### 🌌 The scene

- **3,200 points** in a 30 × 18 × 110 corridor — 9 % of them accent-coloured, additive blending, fog at 0.021
- **12 wireframe objects** — icosahedron, torus knot, octahedron, torus, dodecahedron — every 9 units from `z = −6` to `−105`, each slowly rotating
- **Reduced motion** — with `prefers-reduced-motion: reduce` the camera holds still and one frame is drawn

### 💬 The “Ask my résumé” chat

- Fifteen answers, each with a keyword list
- On submit the question is lowercased; every answer scores one point per keyword that matches at a word boundary
- Highest score wins; ties go to the earlier entry
- No AI model, no network call — a scripted matcher, and the page says so

### 📄 Résumé download

- The button carries the PDF inline as a base64 data URI (`download="SatyamPandeyResume.pdf"`)
- It downloads even if the file is missing from `assets/`

### 🖱️ Hover and motion

- 🧲 Magnetic buttons that lean toward the pointer
- 🖼️ Screenshots that tilt in 3D toward the cursor
- 💡 A spotlight that follows the pointer on skill cards
- 🔢 The four numbers count up when they scroll into view
- ➖ Nav underline sweeps in · marquee pauses on hover · progress line · dot rail
- 🛑 All of it switches off under `prefers-reduced-motion`

---

## 🚀 Run it

No build step — just open the file:

```bash
# open satyam-pandey-portfolio-final/index.html, or serve it:
python3 -m http.server 8000
# → http://localhost:8000/satyam-pandey-portfolio-final/
```

> The 3D scene pulls three.js from a CDN, so it needs a connection. Everything else works offline.

---

## 🎨 Make it yours

**Colours** — the custom properties at the top of the `<style>` block:

```css
:root{
  --bg:#0a0a0b;      /* page background */
  --ink:#f2f1ec;     /* main text */
  --accent:#ff5b2e;  /* the one accent colour */
}
```

**3D accent** — the same value in the module script:

```js
const ACCENT = 0xff5b2e;
```

- 🎛️ **Scene tuning** — in the module script: `N` (particle count), the `shapes` array, the loop that places the 12 objects, and `place()` which maps scroll to the camera
- 💬 **Chat answers** — edit the `QA` array: `{ k: ["keywords…"], a: "answer…" }`

---

## 📁 Repo layout

```
README.md                                    this file
satyam-pandey-portfolio-final/
  index.html                                 the whole site (CSS + JS inline)
  assets/
    yatraai.webp                             YatraAI home screen
    documind.webp                            DocuMind tutor workspace
    ecoquest.webp                            EcoQuest Glow landing page
    SatyamPandeyResume.pdf                   résumé (also embedded in the download button)
  report/
    Satyam_Pandey_Portfolio_Report.pdf       7-page project report
  vercel.json                                clean URLs for Vercel
```

---

## ☁️ Deploying

Served by **Cloudflare Workers** (Workers Builds) from this repo — root directory `satyam-pandey-portfolio-final`:

1. Commit `index.html` and `assets/` to the repo
2. Cloudflare runs `npx wrangler deploy` and publishes in about 30 seconds
3. The workers.dev route gives the address `portfolio.stym4pndy.workers.dev`

Vercel works from the same folder too — `vercel.json` only sets clean URLs.

---

## ✅ Checks

- 0 console errors (window `error` and `unhandledrejection` listeners)
- Layout checked in Chromium at 1280 × 900 and 390 × 1000
- Chat spot-checked with six questions plus a nonsense fallback
- Count-up ends on 7.51, 58, ~80 %, 500+
- Download anchor carries `download="SatyamPandeyResume.pdf"` and a base64 PDF data URI

---

## 🙏 Credits

- [three.js](https://threejs.org/) (MIT) via jsDelivr
- Space Grotesk and JetBrains Mono from Google Fonts (SIL Open Font License), embedded in the page
- Built as the **SkillOrbit First Minor Project**, December 2026

<sub>Satyam Pandey · [stym4pndy@gmail.com](mailto:stym4pndy@gmail.com) · [GitHub](https://github.com/Stympndy) · [LinkedIn](https://linkedin.com/in/satyam-pandey-273371339)</sub>
