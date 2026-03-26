---
name: business-plan
description: >
  Expert skill for generating professional investor-ready business plans as polished, interactive HTML documents.
  Use this skill PROACTIVELY whenever the user mentions: business plan, investor deck, startup pitch, business idea,
  go-to-market plan, market analysis, financial projections, value proposition document, pitch for investors,
  business case, venture plan, startup document, or asks to "turn my idea into a business plan".
  Also trigger when a user describes a business idea and wants it structured, validated, or presented professionally —
  even if they don't explicitly say "business plan". The output is always a beautiful single-file interactive HTML
  document designed to impress angel investors, VCs, and strategic partners.
---

# Business Plan Skill

Generates a **professional, investor-ready business plan** as a polished single-file interactive HTML document.

The output is designed to impress sophisticated investors (angels, VCs, family offices) with:
- Clear narrative arc from problem → solution → market → money
- Financial projections presented visually (charts, tables)
- Executive-grade design aesthetic

---

## Workflow

### Step 1 — Gather Input

If the user provides a rough idea or description, extract the following. Ask only for what's truly missing — don't interrogate if context is clear:

**Required inputs:**
- Business name (or working title)
- Core idea / problem being solved
- Target customer
- Revenue model (how it makes money)

**Nice to have (use placeholders if missing):**
- Founding team info
- Market size estimates
- Competitive landscape
- Funding ask and use of funds
- Geographic focus

**Placeholders to use when data is missing:**
- `[TBC]` — to be confirmed by founder
- `[XX]` — numerical estimate pending
- `[Founder Name]` — team member placeholder

---

### Step 2 — Structure the Content

Always include these **7 mandatory sections** in order:

1. **Executive Summary** — One-page pitch: who, what, why now, ask
2. **Problem & Value Proposition** — Pain point + unique solution + differentiation
3. **Market Analysis** — TAM / SAM / SOM with methodology; trends; timing rationale
4. **Business Model & Revenue Streams** — How money flows; pricing; unit economics if available
5. **Financial Plan** — 3-year projections: P&L summary, revenue ramp, cash flow, key assumptions
6. **Risk Analysis & Mitigation** — Top 5–8 risks with likelihood/impact matrix + mitigation actions
7. **Team & Structure** — Founders, advisors, org structure, hiring plan

Optional sections to add if data is provided:
- Roadmap & Milestones
- Exit Strategy
- Appendix / Supporting Data

---

### Step 3 — Generate the HTML Document

Build a **single-file HTML** with embedded CSS and JS. Follow the design guidance in `references/design-guide.md`.

**Key technical requirements:**
- Self-contained: no external dependencies except Google Fonts (CDN) and Chart.js (CDN)
- Print-friendly: `@media print` styles that produce clean PDF export
- Responsive: works on desktop and tablet
- Navigation: sticky sidebar or top nav with section anchors
- Charts: use Chart.js for financial visualizations (bar, line, doughnut)
- Risk matrix: visual 2D grid (likelihood × impact)

**Sections must render as visually distinct "chapters"** — not a wall of text.

For detailed design system guidance → read `references/design-guide.md`
For financial tables and chart templates → read `references/financial-templates.md`

---

### Step 4 — Output

Produce the HTML file and save to `/mnt/user-data/outputs/[business-name]-business-plan.html`

Then present it with `present_files` tool.

Briefly summarize:
- Sections included
- Any `[TBC]` placeholders the founder should fill in
- Suggested next iteration (e.g., "add real financial data to replace projections")

---

## Content Quality Standards

**Tone:** Confident, factual, investor-grade. No hype. No vague claims.
**Numbers:** Always cite methodology. "We estimate TAM of $4.2B based on [source/method]" > "$4.2B market"
**Risks:** Be honest. Investors respect founders who acknowledge real risks.
**Financials:** Conservative base case + optimistic upside scenario. Label assumptions clearly.
**Language:** English throughout (international investor standard). Use precise business vocabulary.

---

## Handling Incomplete Information

When the user provides a rough or minimal idea:
1. Make reasonable assumptions based on the industry/sector
2. Clearly mark assumptions with `[Assumed: ...]` inline
3. Note at the end: "Sections marked [Assumed] are based on industry benchmarks and should be validated"

Never refuse to generate because data is incomplete — a draft with placeholders is more useful than nothing.
