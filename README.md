# Satyam Pandey — Portfolio 2026

A single-page personal portfolio built as a **scroll-driven 3D journey**: one fixed WebGL canvas behind the page, a camera that flies through a particle field as you scroll, and the content floating above it in glass panels.

- **Live:** https://portfolio.stym4pndy.workers.dev/
- **Source:** https://github.com/Stympndy/portfolio
- **Author:** Satyam Pandey — [sstym4pndy@gmail.com](mailto:sstym4pndy@gmail.com) · [GitHub](https://github.com/Stympndy) · [LinkedIn](https://linkedin.com/in/satyam-pandey-273371339)

---

## Screenshots

| | |
| --- | --- |
| ![Hero — the glass panel over the three.js particle field](screenshots/01-hero.jpg) | ![Mid-journey — the Experience panel with a wireframe torus knot drifting past](screenshots/02-experience.jpg) |
| ![Contact — the panel with the email link and copy button, a wireframe knot beside it](screenshots/03-contact.jpg) | ![Ask my résumé — a question typed into the chat and answered from the keyword table](screenshots/04-ask.jpg) |

![Mobile, 390 px wide — the 3D scene becomes a block above the text](screenshots/05-mobile.jpg)

---

## What is in it

| Section | Contents |
| --- | --- |
| Hero | name, one-paragraph lede, Email / Download résumé / GitHub / LinkedIn buttons, four key numbers |
| About me | three paragraphs and a facts table (based in, studying, focus, career objective) |
| Technical skills | six cards — languages, frontend, backend, AI / ML, databases, tools & methods |
| Projects | YatraAI, DocuMind, EcoQuest — screenshot, notes, stack line, live / source links |
| Education | B.Tech CSE (CGPA 7.51 / 10, 2023–2027), 12th, 10th |
| Experience | CodeAlpha and Oasis Infobyte internships |
| Certifications | AWS, Microsoft, Accenture (Forage), FutureSkills PRIME |
| Contact | email, phone, copy-email button, send-a-message link |
| GitHub / LinkedIn | two link cards |
| Ask my résumé | a chat box that answers common questions from a keyword table |

---

## Tech stack

- **Markup** — HTML5 in one file (`index.html`), semantic sections, no templating.
- **Styling** — hand-written CSS3: custom properties, grid + flexbox, `clamp()` type scale, `@keyframes`.
- **3D** — [three.js 0.160](https://threejs.org/) loaded through an ES-module import map (jsDelivr): 3,200-point particle field, 12 wireframe objects, scroll-driven camera, exponential fog.
- **Logic** — vanilla JavaScript: scroll reveal, active-section nav, count-up numbers, the chat matcher, copy email, hover effects.
- **Fonts** — Space Grotesk and JetBrains Mono, embedded as base64 `woff2` (no network request).
- **Images** — three WebP screenshots at 1280 × 800.
- **Hosting** — GitHub repository → Cloudflare Workers (Workers Builds); every commit to `main` redeploys.

No framework, no build step, no backend, no analytics.

---

## Files

```
index.html                     the whole site (CSS + JS inline)
README.md                      this file
assets/
  yatraai.webp                 YatraAI home screen
  documind.webp                DocuMind tutor workspace
  ecoquest.webp                EcoQuest landing page
  SatyamPandeyResume.pdf       résumé (also embedded in the download button)
screenshots/
  01-hero.jpg … 05-mobile.jpg  the captures used in this README
report/
  Satyam_Pandey_Portfolio_Report.pdf   7-page project report
```

---

## Run it locally

No build step — open the file:

```bash
# double-click index.html, or serve it:
python3 -m http.server 8000
# → http://localhost:8000
```

The 3D scene loads three.js from a CDN, so it needs an internet connection. Everything else (text, screenshots, résumé download, chat) works offline.

---

## How it works

### Scroll → camera

The camera starts at `z = 8` and ends at `z = −92` as the page scrolls top to bottom:

| Value | Rule |
| --- | --- |
| Depth | `z = 8 − 100·p` |
| Sideways drift | `x = 1.6 · sin(3πp)` |
| Height drift | `y = 0.9 · cos(2πp)` |
| Smoothing | scroll value lerped by `0.06` per frame |
| Look ahead | `lookAt(0, 0, z − 8)` |

`p` is the scroll progress (0 → 1). The camera position is smoothed each frame so it glides rather than jumps.

### The scene

- **3,200 points** across a 30 × 18 × 110 corridor; 9 % of them use the accent colour; additive blending and fog at 0.021.
- **12 wireframe objects** — icosahedron, torus knot, octahedron, torus, dodecahedron — spaced 9 units apart from `z = −6` to `−105`, each rotating slowly.
- **Reduced motion** — when `prefers-reduced-motion: reduce` is set, the camera holds still and one frame is drawn.

### The “Ask my résumé” chat

Fifteen answers, each with a keyword list. On submit the question is lowercased; every answer scores one point per keyword that matches at a word boundary, the highest score wins and ties go to the earlier entry. There is **no AI model and no network call** — it is a scripted matcher, and the page says so.

### Résumé download

The button carries the PDF inline as a base64 data URI (`download="SatyamPandeyResume.pdf"`), so it downloads even if the file is missing from `assets/`.

### Hover and motion

Magnetic buttons, screenshots that tilt toward the pointer, a spotlight on skill cards, a count-up on the four numbers, a nav underline that sweeps in, a marquee that pauses on hover, a scroll-progress line and a dot rail that tracks the active section. All of it switches off under `prefers-reduced-motion`.

---

## Customising

**Colours** — change the custom properties at the top of the `<style>` block:

```css
:root{
  --bg:#0a0a0b;      /* page background */
  --ink:#f2f1ec;     /* main text */
  --accent:#ff5b2e;  /* one accent colour */
}
```

The 3D accent is the same value in the module script:

```js
const ACCENT = 0xff5b2e;
```

**Scene tuning** — in the module script: `N` (particle count), the `shapes` array, the loop that places the 12 objects, and the `place()` function that maps scroll to the camera.

**Chat answers** — edit the `QA` array: `{ k: ["keywords…"], a: "answer…" }`.

---

## Deploying

The site is served by **Cloudflare Workers** (Workers Builds) from the GitHub repo:

1. Commit `index.html` and `assets/` to the repo (Cloudflare's root directory is set to the folder holding them).
2. Cloudflare runs `npx wrangler deploy` and publishes in about 30 seconds.
3. The workers.dev route gives the address `portfolio.stym4pndy.workers.dev`.

To host it anywhere else, upload the same files as a static site — there is no build step.

---

## Checks

- 0 console errors (window `error` and `unhandledrejection` listeners).
- Layout checked in Chromium at 1280 × 900 and 390 × 1000.
- The chat was spot-checked with six questions plus a nonsense fallback.
- The count-up ends on 7.51, 98/100, ~80 %, 500+.
- The download anchor carries `download="SatyamPandeyResume.pdf"` and a base64 PDF data URI.

---

## Credits

- [three.js](https://threejs.org/) (MIT) via jsDelivr.
- Space Grotesk and JetBrains Mono from Google Fonts (SIL Open Font License), embedded in the page.
- Built as the **SkillOrbit First Minor Project**, December 2026.
