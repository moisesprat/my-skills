# Business Plan Design Guide

## Aesthetic Direction: "Refined Institutional"

The business plan should feel like it was designed by a top-tier consultancy — think McKinsey meets Y Combinator. Dark, authoritative, with sharp data visualizations and generous whitespace.

---

## Color Palette

Use CSS variables:

```css
:root {
  --bg-primary: #0A0E1A;        /* Deep navy background */
  --bg-secondary: #111827;      /* Card/section background */
  --bg-tertiary: #1C2333;       /* Subtle surface elevation */
  --accent-primary: #3B82F6;    /* Electric blue — CTAs, highlights */
  --accent-secondary: #10B981;  /* Emerald green — positive metrics */
  --accent-warning: #F59E0B;    /* Amber — risks, cautions */
  --accent-danger: #EF4444;     /* Red — high risks */
  --text-primary: #F9FAFB;      /* Near white */
  --text-secondary: #9CA3AF;    /* Muted grey */
  --text-muted: #4B5563;        /* Subtle labels */
  --border: rgba(255,255,255,0.08);
  --glow: rgba(59,130,246,0.15);
}
```

**Print override:** swap to white background for `@media print`.

---

## Typography

```css
@import url('https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:wght@300;400;500;600&family=JetBrains+Mono:wght@400;500&display=swap');

--font-display: 'DM Serif Display', serif;   /* Section titles, hero */
--font-body: 'DM Sans', sans-serif;          /* Body text, labels */
--font-mono: 'JetBrains Mono', monospace;    /* Numbers, financial data */
```

---

## Layout Structure

```
┌─────────────────────────────────────────────────┐
│  TOP HEADER — Company name + tagline + date     │
├──────────┬──────────────────────────────────────┤
│          │                                       │
│  SIDEBAR │   MAIN CONTENT AREA                  │
│  (nav)   │   (sections scroll here)             │
│  240px   │                                       │
│          │                                       │
└──────────┴──────────────────────────────────────┘
```

- Sidebar: sticky, dark, section links with active state
- Content: max-width 860px, centered in remaining space
- Sections: full-width within content area, generous padding

---

## Section Card Pattern

Each section should open with:
1. **Section badge** — small pill with section number (e.g., "01 / EXECUTIVE SUMMARY")
2. **Section title** — large, display font
3. **Section subtitle** — one-line description in muted text
4. **Divider line** — thin `border-bottom` in `--border` color
5. **Content blocks** — cards, tables, charts inside

```html
<section id="executive-summary" class="section">
  <div class="section-header">
    <span class="section-badge">01 / EXECUTIVE SUMMARY</span>
    <h2 class="section-title">The Opportunity</h2>
    <p class="section-subtitle">Why this, why now, why us</p>
  </div>
  <!-- content -->
</section>
```

---

## Key UI Components

### Metric Cards (for KPIs, key numbers)
```html
<div class="metric-grid">
  <div class="metric-card">
    <span class="metric-value">$4.2B</span>
    <span class="metric-label">Total Addressable Market</span>
    <span class="metric-source">Source: [TBC]</span>
  </div>
</div>
```
Style: dark card, large mono font for value, colored accent top-border.

### Risk Matrix (2x2 visual grid)
- X-axis: Likelihood (Low → High)
- Y-axis: Impact (Low → High)
- Each risk: colored dot placed in the grid
- Quadrant colors: green (low/low) → amber → red (high/high)

### Financial Tables
- Use `--font-mono` for all numbers
- Alternate row backgrounds for readability
- Bold the "Total" / "Net" rows
- Color positive numbers in `--accent-secondary`, negative in `--accent-danger`

### Charts (Chart.js)
- Background: `transparent`
- Grid lines: `rgba(255,255,255,0.05)`
- Font color: `--text-secondary`
- Preferred chart types:
  - Revenue growth: **Bar chart** (grouped: Base / Upside)
  - Cash flow: **Line chart** with fill
  - Revenue mix: **Doughnut chart**

---

## Navigation Sidebar

```css
.sidebar {
  position: sticky;
  top: 0;
  height: 100vh;
  width: 240px;
  background: var(--bg-secondary);
  border-right: 1px solid var(--border);
  padding: 2rem 1.5rem;
}

.nav-link.active {
  color: var(--accent-primary);
  border-left: 2px solid var(--accent-primary);
  padding-left: 0.75rem;
}
```

Active section should update as user scrolls (use IntersectionObserver).

---

## Hero / Cover Section

The very top of the document (above the sidebar layout) should include:
- Full-width dark hero with subtle gradient or noise texture
- Company logo placeholder (circular monogram from initials)
- Company name in display font (large)
- Tagline / one-liner
- "Investor Brief · Confidential · [Year]" badge
- Subtle animated gradient or particle effect (CSS only)

---

## Print Styles

```css
@media print {
  :root {
    --bg-primary: #ffffff;
    --bg-secondary: #f8f9fa;
    --bg-tertiary: #f1f3f5;
    --text-primary: #111827;
    --text-secondary: #374151;
    --border: #e5e7eb;
  }
  .sidebar { display: none; }
  .main-content { margin-left: 0; }
  section { page-break-inside: avoid; }
}
```

---

## Micro-interactions

- Sidebar links: smooth scroll to section
- Section entrance: fade-in + slight translateY on scroll (CSS `@keyframes`)
- Metric cards: subtle hover glow using `box-shadow: 0 0 20px var(--glow)`
- Navigation active state: transitions smoothly between sections
