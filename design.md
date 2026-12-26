# Design & Architecture Specification: SIC × RVCE

Single-page marketing and informational website for **Samsung Innovation Campus @ RVCE (SIC × RVCE)** — a joint tech upskilling program between Samsung R&D Institute Bangalore (SRI-B) and RV College of Engineering (RVCE), training students in AI, IoT, and Coding & Programming.

---

## 1. Technical Stack & Constraints
- **Core Technology**: Pure HTML5 / CSS3 / Vanilla JavaScript. One `index.html`, no build tools, no JS frameworks.
- **Motion**: [anime.js](https://animejs.com) v5.1.0 (MIT), vendored at `assets/vendor/` so the page works offline.
- **Typography**: Google Fonts loaded via CDN:
  - Display / Headlines: `Space Grotesk` (weights: 600, 700)
  - Body Copy: `IBM Plex Sans` (weights: 400, 500)
  - Topic tags: `IBM Plex Mono` (weights: 400, 500)
- **Canvas API**: 2D canvas for the hero particle stage; anime.js drives its state.
- **Responsive Layout**: Fully responsive down to ~375px mobile viewports.
- **Accessibility & Motion Preferences**:
  - Full support for `prefers-reduced-motion: reduce`. Disables/freezes decorative animations (canvas motion, aurora blob movement, marquee scrolling, cursor glow, 3D card tilt, magnetic button translation).
  - High-visibility keyboard focus states (`:focus-visible`) across all interactive elements (`outline: 2px solid var(--cyan)`).

---

## 2. Design System & Design Tokens

### Color Palette
- **Background**: `--bg: #05070f` (deep dark cosmic navy)
- **Elevated Surface**: `--bg-elev: #0a0e22` (glass card surface background)
- **Glass Tint**: `--glass: rgba(255, 255, 255, 0.045)`
- **Glass Border**: `--glass-border: rgba(255, 255, 255, 0.09)`
- **Cyan Accent**: `--cyan: #4fd8e8`
- **Violet Accent**: `--violet: #7c6fff`
- **Amber Accent**: `--amber: #ffb74d`
- **Primary Text**: `--text: #f2f4ff`
- **Muted Text**: `--muted: #8d93bd`
- **Hailline Border / Grid Line**: `--line: rgba(255, 255, 255, 0.09)`

### Technical Geometry (Border Radii)
- **Small Sharp Radius**: `--r-sm: 2px`
- **Medium Sharp Radius**: `--r-md: 3px`
- **Large Sharp Radius**: `--r-lg: 3px`
- **Note**: Sharp 2–3px corners maintain an expensive, precise, technical aesthetic (avoiding soft rounded pill looks).

---

## 3. Signature Visual Elements

Each track owns one colour everywhere it appears: **Coding = cyan, AI = violet, IoT = amber**.

1. **Particle stage (hero)**: one pool of particles morphs between the wordmark, a chip, `</>`, a neural net and a broadcast signal. It parts around the cursor, sends a shockwave on click, and comes apart as the hero scrolls away.
2. **Opening title**: particles spell SIC × RVCE once per session. Any click, key or scroll skips it. Replay with `?intro=true`.
3. **Marquee**: speeds up with scroll velocity.
4. **About**: prose lights up at reading height; the spec card's frame is traced and its values decode.
5. **Track scenes**: a small looping machine per card (code typing, network firing, sensors reporting) that speeds up on hover or focus, with 3D tilt and spotlight.
6. **Team portraits**: duotone at rest, full colour on hover (always full colour on touch).
7. **Journey trace**: a PCB trace routed between the five steps, drawn by scroll with a signal travelling along it.
8. **Impact dot field**: ripples outward on entry, hover and click behind the count-up numbers.
9. **Apply panel**: circuit traces converge on the panel and feed pulses into it.
10. **Back to top**: appears after the hero; its border fills with reading progress.
11. **Small details**: headings rise from a mask, button labels roll on hover, FAQ rules draw in, and the centred footer logos part from the divider.
12. **Living background**: drifting aurora colour, signals running the circuit traces, cursor glow, and a particle web in the hero.
13. **Extra motion**: section traces, decoding labels, leaning portraits, hero lines that part on scroll, footer columns.

**Kept out on purpose**: gradient text and neon shadows on interface elements.

---

## 4. Page Architecture & Section Layout

1. **Sticky Navigation Bar**:
   - Glass blur backdrop, bottom border appearing on scroll.
   - Logo: `SIC × RVCE` with a live pulsing green status dot.
   - Nav Links: About, Tracks, Mentors, Journey, Apply.

2. **Hero Section**:
   - Eyebrow: `SAMSUNG R&D INSTITUTE BANGALORE × RVCE`
   - Headline: Short, punchy gradient text ("Where builders get made.").
   - Subhead: Overview of the SRI-B & RVCE joint upskilling initiative.
   - CTAs: Primary magnetic button ("Apply Now") & Secondary magnetic button ("Explore Tracks").
   - Spec Bar: Tracks — 03, Format — Offline + Online, Capstone — Real-world project.
   - Right Column: Constellation canvas wrapped in rotating dashed tech rings.

3. **About Section**:
   - 2-Column Editorial Grid: Left column contains program vision + 3-stat glass strip (Tracks Offered: 03, Cohort Size: `Add #` placeholder, Mentorship Ratio: 1:15).
   - Right column: Glass "Programme Spec" card detailing Delivery, Host Campus, Format, Tracks, Capstone, and Certification.

4. **Tracks Section**:
   - 3-Column Grid: Coding & Programming, Artificial Intelligence, Internet of Things (IoT).
   - Card features: Track number eyebrow tag (`TRACK 01/02/03`), title, description, key modules list, pin indicators, 3D hover tilt.

5. **Mentors Section**:
   - 6-Node Template Grid (3 tagged Samsung SRI-B, 3 tagged RVCE).
   - Empty template cards: Dashed circular avatar holder with `+` icon, italic `Add name` placeholder, `Add role` subtitle.

6. **Journey Section**:
   - 5-Step Vertical Timeline with interactive scroll-fill progress line:
     1. Induction & Track Selection
     2. Core Training (Classroom + Online Labs)
     3. Applied Labs & Mini-Projects
     4. Capstone Project Development
     5. Demo Day & Certification

7. **Impact Section**:
   - 4-Stat Grid featuring count-up numbers: SRI-B India Network stats (Campus Count, Students Trained, Partner Institutes) + 1 RVCE specific placeholder (`Add #`).

8. **Apply / CTA Section**:
   - Centered CTA block with gradient headline.
   - Dual CTAs: "Start Application" and "Download Brochure".
   - Note indicating placeholder link status for integration.

9. **Footer**:
   - Brand mark (`SIC × RVCE`), copyright notice, and mandatory concept site disclaimer.

---

## 5. Content Rules & Integrity
- **RVCE Specific Figures**: Never invent cohort sizes, application dates, or deadlines — keep as clean placeholders (`Add #`, `Add date`).
- **Mentor Placeholders**: Keep mentor cards strictly as empty template nodes (`Add name`, `Add role`).
- **Tone**: Maintain an authoritative, institutional, tech-forward, and professional tone throughout.
