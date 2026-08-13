Create a single-page marketing/informational website for "Samsung Innovation 
Campus @ RVCE" (SIC × RVCE) — a joint tech upskilling program between Samsung 
R&D Institute Bangalore (SRI-B) and RV College of Engineering, training 
students in AI, IoT, and Coding & Programming.

CONTEXT / REFERENCE
There's an existing page for a similar program at another college: 
sic.rnsit.ac.in. Use it only to understand what content/sections this type 
of page typically needs — do not copy its visual design. Also loosely draw 
on noth.in (a Paris creative studio site) for a couple of structural ideas: 
a punchy short-line hero statement, and hairline-divided editorial rows for 
list content — but this build should look nothing like either site visually.

TECH STACK
- Plain HTML/CSS/JS, single file, no framework, no build step
- Google Fonts via CDN
- Canvas API for the hero animation (no external libraries)
- Fully responsive down to ~375px
- Respect prefers-reduced-motion — freeze/disable all decorative animation 
  (canvas, aurora blobs, marquee, cursor glow, tilt, magnetic buttons) when set
- Visible keyboard focus states on all interactive elements

DESIGN DIRECTION — dark, premium, circuit/tech theme
Do NOT default to generic AI-template looks (no cream+terracotta, no flat 
dark+single-neon-green minimalism, no plain corporate blue). This should feel 
expensive and alive — a dark, glassy, gradient-lit tech aesthetic.

Design tokens:
- Colors: --bg:#05070f --bg-elev:#0a0e22 --glass:rgba(255,255,255,0.045) 
  --glass-border:rgba(255,255,255,0.09) --cyan:#4fd8e8 --violet:#7c6fff 
  --amber:#ffb74d --text:#f2f4ff --muted:#8d93bd --line:rgba(255,255,255,0.09)
- Type: 'Space Grotesk' for display/headlines (600–700 weight), 'IBM Plex Sans' 
  for body copy, 'IBM Plex Mono' for eyebrows/labels/data/index numbers
- Radius: small/sharp (2–3px), not rounded — keeps it technical, not soft

SIGNATURE ELEMENTS (what makes this stand out — build all of these)
1. Aurora background: 3 large blurred radial-gradient blobs (cyan, violet, 
   indigo) positioned off-screen edges, mix-blend-mode: screen, slowly 
   drifting/scaling via CSS keyframes (20-30s loops, staggered delays) — 
   fixed behind everything, low opacity (~0.3)
2. A subtle fixed full-page SVG layer of orthogonal "circuit trace" paths 
   (2-3 paths from top to bottom) at low opacity, with small glowing dots 
   animating along them continuously via SVG animateMotion — pure ambience
3. Hero visual: an animated particle constellation on <canvas> — ~40 nodes 
   drifting slowly, connecting with faint cyan lines when close to each 
   other, AND connecting to the cursor with violet lines when the mouse is 
   near/inside the canvas. Wrap it in two slow-spinning dashed concentric 
   rings (CSS animation, opposite directions, 40s/60s)
4. Cursor glow: a large soft blurred radial-gradient circle (cyan→violet) 
   that follows the mouse across the whole page with slight lag/lerp easing, 
   desktop only (hidden on touch/coarse-pointer)
5. Gradient shimmer text: the hero headline and a couple of other key 
   headings use a background-clip:text gradient (white→cyan→violet) that 
   slowly shifts position via CSS animation
6. Glassmorphism: cards, nav bar, and the marquee strip use 
   backdrop-filter:blur() with translucent backgrounds and thin light borders
7. 3D tilt on hover for the track cards (JS mousemove → perspective/rotateX/
   rotateY transform, reset on mouseleave)
8. Magnetic buttons (subtle translate toward cursor on hover) + a ripple 
   effect on click (JS-generated span, scale+fade animation)
9. A horizontal scrolling marquee ticker of track/keyword tags between the 
   hero and the About section
10. In the Journey timeline, a vertical progress line that visually "fills" 
    (height animates via scroll position, not just per-node) as the user 
    scrolls through that section, in addition to individual nodes lighting 
    up via IntersectionObserver
11. Scroll progress bar (thin, fixed to top, cyan→violet→amber gradient) 
    tracking page scroll position
12. Count-up number animation for stats when scrolled into view

SECTIONS (in order)
1. Sticky nav — glass blur background, gets a bottom border on scroll. 
   Logo "SIC × RVCE" with a blinking status dot. Links: About, Tracks, 
   Mentors, Journey, Apply
2. Hero — eyebrow label, short punchy gradient headline (2-3 words per line, 
   e.g. "Where builders get made."), one-sentence subhead on the Samsung–
   RVCE partnership, two CTAs (Apply / View Tracks), a small stat line 
   below the CTAs (Tracks — 03, Format — Offline + Online, Capstone — 
   Real-world project), constellation canvas on the right (stacks below 
   on mobile)
3. About — two columns: left is prose on the partnership + a 3-stat glass 
   strip below (tracks offered, cohort size — LEAVE THIS ONE EMPTY/
   PLACEHOLDER since it's RVCE-specific, mentoring ratio); right is a 
   glass "programme spec" card (delivered by / hosted at / format / tracks / 
   capstone / outcome)
4. Tracks — 3-column grid: Coding & Programming, Artificial Intelligence, 
   IoT. Tag "TRACK 01/02/03", short description, small hover-lit pin 
   indicators, full 3D tilt on hover
5. Mentors (NEW section) — grid of 6 empty "mentor node" cards (3 tagged 
   Samsung, 3 tagged RVCE): a dashed circular avatar placeholder with a "+" 
   icon, "Add name" in muted italic text, "Add role" below it — these must 
   stay visibly empty/template, not filled with invented names
6. Journey — 5-step numbered vertical timeline with the scroll-fill effect: 
   Induction & Track Selection → Core Training (classroom + online) → 
   Applied Labs & Mini-Projects → Capstone Project → Demo Day & Certification
7. Impact — 4-stat grid with count-up + gradient-text numbers, framed around 
   SRI-B's broader India SIC network (Nth campus launched, X+ students 
   trained network-wide, X+ partner institutes — these can use real/
   approximate public figures) plus one RVCE-specific stat left as "Add #" 
   placeholder
8. Apply — centered CTA, gradient headline, short copy, two buttons (Start 
   Application / Download Brochure — placeholder hrefs), a small note 
   flagging that the links need to be swapped for the real form/brochure URL
9. Footer — brand mark + copyright + "concept site, not an official Samsung 
   or RVCE publication" disclaimer

CONTENT RULES
- Do not invent specific numbers for anything RVCE-specific (cohort size, 
  dates, application deadlines) — leave those as clearly-marked empty/
  placeholder fields ("Add #", "Add date") rather than fabricated figures
- Do not invent mentor names — mentor cards stay empty templates
- Keep tone professional despite the flashy visuals — this represents two 
  real institutions

Build as one clean, well-commented HTML file. Flag any remaining placeholder 
content with an HTML comment.
Show me how this wud look as a website