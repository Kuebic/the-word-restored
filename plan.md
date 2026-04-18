# The Word Restored — Website Design Requirements

> **Brand name placeholder:** "The Word Restored" — all instances must be easy to find/replace globally.

---

## Project Overview

A homepage for an ongoing online Bible study series. The study approaches scripture with a fresh, practical perspective rooted in restoration theology (drawing from multiple sources; the core lens is not named explicitly — simply framed as *a new perspective on ancient text*). Tone is pastoral, warm, and conversational — the kind of person who has thought deeply but explains things simply.

Target audience: open to all Christians, seekers, and curious people — not insider jargon, not academic gatekeeping.

Sessions are hosted live on **Zoom** with **Jitsi** as a backup platform (if Zoom fails mid-pivot, people need to find the Jitsi link fast and clearly).

---

## Design Task

Build **5 distinct homepage designs** for the same content/requirements below. Each must be a self-contained HTML file with all CSS and JS inline. No external dependencies except fonts (Google Fonts allowed) and standard CDN libraries if needed.

Each design should feel genuinely distinct — different palettes, typography, layout rhythm, and aesthetic personality. They will be shown to the host for a vote. Do not make them variations of the same template.

Use the `frontend-design` skill guidelines: bold aesthetic direction, distinctive typography, no generic AI-slop aesthetics (no purple gradients, no Inter/Roboto defaults, no cookie-cutter layouts).

---

## 5 Design Concepts

| # | Codename | Palette | Aesthetic |
|---|---|---|---|
| 1 | **Cozy Scholar** | Warm cream, amber, dark walnut brown | Living-room bookshelf. Candle-lit. Leather + linen. The anchor concept — closest to host's cozy living-room vibe. |
| 2 | **Open Table** | Soft white, sage green, warm gray | Sunday brunch energy. Welcoming, airy, community-first. |
| 3 | **Dawn Seeker** | Deep navy → sunrise gold gradient | Early morning prayer. Spiritual urgency. Hopeful, dramatic. |
| 4 | **Modern Word** | Clean white, charcoal, electric blue accent | Podcast-era professionalism. Accessible to younger/digital-native crowd. |
| 5 | **Restored Garden** | Earthy terracotta, forest green, cream | Organic, grounded, timeless. Restoration + nature imagery. |

---

## Content Sections (all 5 designs must include all of these)

### 1. Header / Nav
- Site name: **The Word Restored**
- Tagline (suggest a short one per design, or use): *"A fresh look at scripture — for everyone."*
- Nav links: `Home` · `Study Notes` · `Recordings` · `Podcast` · `About` · `Subscribe`
- Sticky on scroll preferred

---

### 2. Hero Section
- Large headline + subheadline
- Two primary CTAs side by side:
  - `Join Live Session` (primary)
  - `Watch Past Sessions` (secondary)
- Hero should visually set the tone for each design concept
- Include a subtle tagline or one-liner about the study's perspective (non-threatening, inviting)

---

### 3. Live Session Widget *(3 states — implement all three, use JS to toggle for demo)*

This is critical UX. People may be rushing to find the link mid-session.

**State A — LIVE NOW 🔴**
- Bold "LIVE NOW" indicator (pulsing dot)
- Large, obvious **Join on Zoom** button
- Below it, smaller but clearly visible: **"Zoom not working? → Join on Jitsi"** (backup link)
- Both links must be present simultaneously; Jitsi is labeled explicitly as backup

**State B — STARTING SOON 🟡**
- "Starting in [countdown timer]" 
- Both Zoom + Jitsi links visible (Jitsi labeled backup)
- Reminder: "Add to Calendar" button

**State C — NEXT SESSION ⚫**
- Next session date + time displayed
- "Get Reminded" email capture (single input)
- Link to past recordings

Include a small toggle in the demo so reviewer can switch between states.

---

### 4. Blog / Study Notes Feed
- Card grid layout (3 columns desktop, 2 tablet, 1 mobile)
- Each card: thumbnail/cover image area, title, short excerpt, date, tag(s)
- Tags: filterable by topic (e.g., `Love`, `Restoration`, `Family`, `Prophecy`, `Creation`, `Practical Living`)
- "Load More" or pagination
- Use 3–4 sample cards with placeholder content relevant to the study theme

---

### 5. Past Recordings
- Video embed placeholders (16:9 ratio boxes, YouTube embed style)
- Each: title, date, short description, topic tag
- Filterable/sortable by date or topic
- Show 3–4 sample recordings in the layout

---

### 6. Podcast Section
- Embedded audio player (styled, not default browser UI)
- Latest episode featured prominently
- "Listen on" badges: **Spotify** · **Apple Podcasts** · **RSS Feed**
- RSS feed link must be clearly visible (not hidden in footer only) — some users specifically want raw RSS

---

### 7. Subscribe / Stay Connected
- Email newsletter signup (name + email, single CTA button)
- RSS feed link (labeled plainly: "Subscribe via RSS")
- Optional: social follow links (YouTube, Instagram, Facebook — placeholder icons)
- Friendly copy: not "sign up for updates" — something warmer

---

### 8. About Section
- Host bio area (placeholder avatar/photo)
- Short paragraph: who this is for, what makes this study different (fresh perspective, practical, welcoming)
- Do NOT use insider Unificationist terminology — keep it open and inviting
- Example framing: *"We approach the Bible with fresh eyes — drawing from a wide range of theological traditions to ask old questions in new ways."*

---

### 9. Footer
- Site name
- Nav links repeated (compact)
- RSS feed link
- Newsletter signup (micro — just email field)
- Social icons
- Copyright line

---

## Technical Requirements

- **Single HTML file** per design (CSS + JS inline, no external files)
- **Google Fonts** allowed via `<link>`
- **Mobile-first responsive** — must look great on 375px width and up
- **WCAG AA** accessibility minimum (contrast ratios, alt text, focus states)
- **No heavy frameworks** — vanilla HTML/CSS/JS preferred; lightweight libraries (Alpine.js, etc.) acceptable if needed
- Live session widget state toggle: simple JS button or set of radio buttons for demo purposes
- All links are `#` placeholders — no real URLs needed
- Performance: no unnecessary JS, fast perceived load

---

## Typography Direction (per design)

Each design must use **distinct font pairings** — no two designs should share the same fonts. Avoid Inter, Roboto, Arial, system-ui as primary choices. Aim for character.

Suggestions (not locked):
1. Cozy Scholar → `Playfair Display` + `Lora`
2. Open Table → `DM Serif Display` + `Nunito`
3. Dawn Seeker → `Cormorant Garamond` + `Source Sans 3`
4. Modern Word → `Syne` + `IBM Plex Sans`
5. Restored Garden → `Freight Display` or `Spectral` + `Karla`

---

## Notes for Claude Code

- Build all 5 as separate files: `design-1-cozy-scholar.html`, `design-2-open-table.html`, etc.
- Make it easy for people giving input to swap between the sites
- Each file is fully self-contained and demo-ready
- The host will view these side by side to pick a direction
- "The Word Restored" is a placeholder name — use a CSS class or clearly marked variable so it's trivial to swap
- Cozy Scholar (#1) is the host's likely preference — give it the most polish if prioritization is needed
- Do NOT converge — if the 5 designs start looking similar, push them further apart