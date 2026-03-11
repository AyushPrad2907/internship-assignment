# 🚀 Karo Pitch — Landing Page

> **Internship Assignment** | Frontend Web Development  
> A modern, professional landing page for **Karo Pitch** — India's premier founder-investor platform where early-stage founders can pitch their startups directly to investors and raise funding.

---

## 📸 Overview

Karo Pitch is an initiative by **KaroStartup** that bridges the gap between bold early-stage founders from across India and active investors ready to back the next generation of breakthrough companies.

This landing page was designed and built as a frontend internship assignment, replicating the quality and aesthetic of platforms like Y Combinator, AngelList, and Product Hunt.

---

## ✨ Features

- **Fully Responsive** — Works seamlessly on desktop, tablet, and mobile
- **Smooth Animations** — Scroll-triggered reveals, hover effects, and counter animations
- **Mouse Parallax** — Interactive hero background that reacts to cursor movement
- **Animated Stat Counters** — Numbers count up on scroll into view
- **Marquee Ticker** — Auto-scrolling category strip (pauses on hover)
- **Sticky Navigation** — Navbar gains blur + border on scroll
- **Zero Dependencies** — Pure HTML, CSS, and vanilla JavaScript. No frameworks, no libraries.

---

## 🗂️ Sections

| # | Section | Description |
|---|---------|-------------|
| 1 | **Hero** | Headline, subtext, CTA buttons, animated stats |
| 2 | **About Karo Pitch** | Platform overview with feature cards and key metrics |
| 3 | **How It Works** | 4-step process with numbered cards |
| 4 | **Who Can Apply** | 6 startup category cards |
| 5 | **Investor Network** | 8 investor/VC firm cards |
| 6 | **Featured Startups** | 6 example startup cards with stage badges |
| 7 | **About KaroStartup** | Parent platform info with founder testimonial |
| 8 | **Call to Action** | Final conversion section with dual CTAs |
| 9 | **Footer** | Links, socials, and branding |

---

## 🎨 Design System

### Color Palette
| Token | Hex | Usage |
|-------|-----|-------|
| `--ink` | `#06070F` | Primary background |
| `--card` | `#111428` | Card backgrounds |
| `--violet` | `#7C3AED` | Primary accent, buttons |
| `--violet-l` | `#A78BFA` | Light violet, labels |
| `--violet-xl` | `#C4B5FD` | Italic headings, shimmer |
| `--amber` | `#F59E0B` | Gold accent, CTA buttons |
| `--amber-l` | `#FCD34D` | Light gold highlights |

### Typography
| Font | Usage |
|------|-------|
| **Instrument Serif** | All display headings — cinematic, editorial feel with beautiful italic cuts |
| **Outfit** | Body text, labels, buttons — clean and modern |

### Animations
- `fadeUp` — Hero content entrance animation
- `shimmerMove` — Gradient shimmer on headline text
- `auroraPulse` — Breathing aurora background effect
- `orbFloat` — Floating background orbs
- `marquee` — Horizontal ticker scroll
- `[data-reveal]` — Intersection Observer scroll reveals with stagger delays
- Mouse parallax — RAF-throttled orb movement on `mousemove`

---

## 🗃️ File Structure

```
karopitch/
│
├── index.html          # Main landing page (single-file)
└── README.md           # This file
```

> The entire project is a **single self-contained HTML file** — all CSS and JavaScript are embedded inline. No build tools, no `npm install`, no configuration required.

---

## 🚀 Getting Started

### Option 1 — Open directly in browser
```bash
# Just double-click the file, or:
open karopitch.html
```

### Option 2 — Serve locally
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Then open: http://localhost:8000
```

### Option 3 — Deploy to Netlify (recommended for submission)
1. Go to [netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop `karopitch.html`
3. Get a live shareable URL instantly ✅

---

## 📱 Responsive Breakpoints

| Breakpoint | Layout Changes |
|------------|---------------|
| `> 1024px` | Full desktop grid — 4-column steps, 4-column investors |
| `≤ 1024px` | 2-column grids, stacked about/KS sections |
| `≤ 768px` | Mobile nav (hamburger), 2-column categories |
| `≤ 540px` | Single column everything, stacked footers |

---

## 🛠️ Tech Stack

| Technology | Details |
|------------|---------|
| **HTML5** | Semantic markup with ARIA labels |
| **CSS3** | Custom properties, Grid, Flexbox, animations |
| **Vanilla JS** | IntersectionObserver, requestAnimationFrame, no jQuery |
| **Google Fonts** | Instrument Serif + Outfit (loaded via CDN) |

---

## 🌟 Key Technical Highlights

**Scroll Reveal System**
```html
<!-- Add data-reveal to any element, optionally delay it -->
<div data-reveal data-delay="2">Animates in on scroll</div>
```

**Counter Animation**
```html
<!-- Auto-animates from 0 to target when scrolled into view -->
<div data-count="500" data-suffix="+">0+</div>
```

**CSS Aurora Background**
```css
/* Multi-layered radial gradients that breathe using hue-rotate */
background:
  radial-gradient(ellipse 80% 60% at 50% 0%, rgba(124,58,237,.22) 0%, transparent 70%),
  radial-gradient(ellipse 50% 40% at 80% 70%, rgba(59,130,246,.1) 0%, transparent 60%);
animation: auroraPulse 12s ease-in-out infinite alternate;
```

---

## 👤 Author

**Internship Assignment Submission**  
Platform: [KaroStartup](https://karostartup.in) · Karo Pitch  
Built with HTML, CSS & Vanilla JavaScript

---

## 📄 License

This project was created as part of an internship assignment for KaroStartup / Karo Pitch.  
All startup names, investor names, and statistics used are illustrative examples created for demonstration purposes.

---

*Built with ♥ in India 🇮🇳*
