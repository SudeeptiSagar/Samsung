# Design & Architecture Specification: SIC × RVCE

Single-page marketing and informational website for **Samsung Innovation Campus @ RVCE (SIC × RVCE)** — a joint tech upskilling program between Samsung R&D Institute Bangalore (SRI-B) and RV College of Engineering (RVCE), training students in AI, IoT, and Coding & Programming.

---

## 1. Technical Stack & Constraints
- **Core Technology**: Pure HTML5 / CSS3 / Vanilla JavaScript. Single-file architecture, no build tools, no external JS frameworks.
- **Typography**: Google Fonts loaded via CDN:
  - Display / Headlines: `Space Grotesk` (weights: 600, 700)
  - Body Copy: `IBM Plex Sans` (weights: 400, 500)
  - Eyebrows, Labels, Data, Index Numbers: `IBM Plex Mono` (weights: 400, 500)
- **Canvas API**: Pure 2D Canvas API for hero constellation animation (zero external libraries).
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

## 3. Signature Visual Elements (12 Key Features)

1. **Aurora Background**: 3 large blurred radial-gradient blobs (cyan, violet, indigo) placed at off-screen edges with `mix-blend-mode: screen`. Drifting and scaling via CSS keyframe loops (20–30s staggered delays) at low opacity (~0.3).
2. **Circuit Trace SVG Layer**: Fixed full-page SVG background layer with orthogonal tech trace paths and glowing dots animating continuously via SVG `<animateMotion>`.
3. **Hero Constellation Canvas**: Interactive `<canvas>` rendering ~40 drifting nodes connected by faint cyan lines when close, and drawing violet lines to the mouse cursor when hovering over/near the canvas. Framed by two counter-rotating dashed concentric rings.
4. **Desktop Cursor Glow**: Smooth mouse-following radial gradient light circle (`cyan → violet`) using lerp position easing (hidden on touch devices).
5. **Gradient Shimmer Text**: Hero headlines and primary section titles styled with `background-clip: text` shifting gradients (`white → cyan → violet`).
6. **Glassmorphism Panels**: Cards, sticky navigation bar, marquee strip, and spec panels with `backdrop-filter: blur(12px)` and thin `--glass-border`.
7. **3D Tilt Track Cards**: Mouse-movement perspective transformation (`rotateX`, `rotateY`, `translateZ`) on Track cards, resetting smoothly on mouseleave.
8. **Magnetic Buttons & Click Ripple**: Buttons subtly shift towards cursor position on hover; clicking triggers an expanding translucent ripple element.
9. **Horizontal Marquee Ticker**: Endless smooth scrolling marquee banner displaying program tags between Hero and About sections.
10. **Journey Timeline Scroll-Fill**: Vertical timeline spine line height dynamically animates based on scroll position, lighting up step nodes via `IntersectionObserver`.
11. **Scroll Progress Bar**: Fixed top 3px scroll indicator bar with gradient fill (`cyan → violet → amber`).
12. **Animated Count-up Stats**: Numbers in the Impact section perform a smooth cubic ease-out counting animation when scrolled into view.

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
