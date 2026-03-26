# Financial Templates Reference

## P&L Summary Table (3-Year)

Structure for the HTML table:

| | Year 1 | Year 2 | Year 3 |
|---|---|---|---|
| **Revenue** | | | |
| - Stream A | $[XX]K | $[XX]K | $[XX]K |
| - Stream B | $[XX]K | $[XX]K | $[XX]K |
| **Total Revenue** | $[XX]K | $[XX]K | $[XX]K |
| | | | |
| **Cost of Goods Sold** | | | |
| - Direct Costs | ($[XX]K) | ($[XX]K) | ($[XX]K) |
| **Gross Profit** | $[XX]K | $[XX]K | $[XX]K |
| *Gross Margin %* | [XX]% | [XX]% | [XX]% |
| | | | |
| **Operating Expenses** | | | |
| - Salaries & Benefits | ($[XX]K) | ($[XX]K) | ($[XX]K) |
| - Sales & Marketing | ($[XX]K) | ($[XX]K) | ($[XX]K) |
| - Technology / Infra | ($[XX]K) | ($[XX]K) | ($[XX]K) |
| - G&A | ($[XX]K) | ($[XX]K) | ($[XX]K) |
| **Total OpEx** | ($[XX]K) | ($[XX]K) | ($[XX]K) |
| | | | |
| **EBITDA** | ($[XX]K) | $[XX]K | $[XX]K |
| *EBITDA Margin %* | ([XX]%) | [XX]% | [XX]% |

Notes:
- Negative values shown in parentheses and colored red
- Year 1 typically shows loss (investment phase)
- Breakeven typically Year 2–3 for most startups

---

## Key Financial Assumptions Block

Always include an "Assumptions" section after the financial table:

```
Key Assumptions:
• Average Revenue Per User (ARPU): $[XX]/month
• Customer Acquisition Cost (CAC): $[XX]
• Customer Lifetime Value (LTV): $[XX] → LTV:CAC ratio = [XX]x
• Monthly Churn Rate: [XX]%
• Gross Margin target: [XX]% at scale
• Headcount growth: [XX] → [XX] → [XX] FTE
• Funding required: $[XX]M to reach cash flow positive
```

---

## Revenue Scenarios

Always present two scenarios:

| Scenario | Year 1 | Year 2 | Year 3 | Key Difference |
|---|---|---|---|---|
| **Base Case** | $[XX]K | $[XX]K | $[XX]M | Conservative growth, limited marketing |
| **Upside Case** | $[XX]K | $[XX]K | $[XX]M | Accelerated sales, partnership channels |

---

## Chart.js Templates

### Revenue Bar Chart (Base vs Upside)
```javascript
{
  type: 'bar',
  data: {
    labels: ['Year 1', 'Year 2', 'Year 3'],
    datasets: [
      {
        label: 'Base Case',
        data: [XX, XX, XX],
        backgroundColor: 'rgba(59, 130, 246, 0.7)',
        borderColor: 'rgba(59, 130, 246, 1)',
        borderWidth: 1
      },
      {
        label: 'Upside Case',
        data: [XX, XX, XX],
        backgroundColor: 'rgba(16, 185, 129, 0.5)',
        borderColor: 'rgba(16, 185, 129, 1)',
        borderWidth: 1
      }
    ]
  },
  options: {
    responsive: true,
    plugins: {
      legend: { labels: { color: '#9CA3AF' } }
    },
    scales: {
      x: { ticks: { color: '#9CA3AF' }, grid: { color: 'rgba(255,255,255,0.05)' } },
      y: { ticks: { color: '#9CA3AF' }, grid: { color: 'rgba(255,255,255,0.05)' } }
    }
  }
}
```

### Cash Flow Line Chart
```javascript
{
  type: 'line',
  data: {
    labels: ['Q1', 'Q2', 'Q3', 'Q4', 'Y2 H1', 'Y2 H2', 'Y3'],
    datasets: [{
      label: 'Cumulative Cash Flow',
      data: [-XX, -XX, -XX, -XX, -XX, XX, XX],
      borderColor: 'rgba(59, 130, 246, 1)',
      backgroundColor: 'rgba(59, 130, 246, 0.1)',
      fill: true,
      tension: 0.4
    }]
  }
}
```

---

## Risk Matrix Data Structure

```javascript
const risks = [
  {
    id: 1,
    name: "Market Adoption Risk",
    description: "Target customers may be slow to adopt the new solution",
    likelihood: 3,  // 1-5 scale
    impact: 4,      // 1-5 scale
    mitigation: "Early design partners, pilot program in Q1"
  },
  // ... more risks
];
```

Likelihood × Impact quadrants:
- **Low/Low** (1-2, 1-2): Green — monitor
- **Medium** (mix): Amber — active management
- **High/High** (4-5, 4-5): Red — mitigation required

---

## TAM/SAM/SOM Visual

Use a nested donut or concentric circles approach:

```
        ╔═══════════════════════╗
        ║      TAM: $[XX]B      ║
        ║   ┌─────────────┐    ║
        ║   │  SAM: $[XX]M │    ║
        ║   │  ┌───────┐  │    ║
        ║   │  │SOM:$[X]M│  │    ║
        ║   │  └───────┘  │    ║
        ║   └─────────────┘    ║
        ╚═══════════════════════╝
```

Or use Chart.js doughnut with 3 rings.

Include methodology note:
- TAM: Total global market for [category] — Source: [report/estimate]
- SAM: Serviceable subset matching our ICP — [geography + segment filter]
- SOM: Realistic capture in 3 years — [X]% of SAM based on [assumption]
