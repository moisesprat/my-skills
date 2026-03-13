# DCF — Discounted Cash Flow Reference

## When to Use
- Business with predictable, stable free cash flows
- Mature companies with 3+ years of financial history
- Capital-intensive businesses where asset base matters
- When you want intrinsic value independent of market sentiment

## Inputs Required

### Historical P&L (3-5 years)
```
Revenue:        [Y-3] [Y-2] [Y-1] [Y0]
EBITDA:         [   ] [   ] [   ] [  ]
EBIT:           [   ] [   ] [   ] [  ]
Net Income:     [   ] [   ] [   ] [  ]
```

### Balance Sheet Items
```
Total Debt:          [current]
Cash & Equivalents:  [current]
Shares Outstanding:  [current]
Minority Interest:   [if applicable]
```

### Operating Assumptions
```
CapEx % Revenue:     [historical avg]
D&A % Revenue:       [historical avg]
Working Capital Δ:   [historical avg]
Tax Rate:            [effective rate]
```

---

## Step-by-Step Execution

### Step 1 — Revenue Projection (5-10 years)

Project revenue using the most appropriate driver:
- **Volume × Price** (consumer goods, SaaS seats)
- **Market size × Share** (new markets)
- **YoY growth rate** (stable growers)

```
Year:        Y+1    Y+2    Y+3    Y+4    Y+5
Revenue:     [  ]   [  ]   [  ]   [  ]   [  ]
Growth %:    [  ]   [  ]   [  ]   [  ]   [  ]
```

Justify growth rate vs. sector benchmarks. Flag if >20% CAGR — high risk.

### Step 2 — EBITDA Margin Evolution

```
Year:           Y+1    Y+2    Y+3    Y+4    Y+5
EBITDA Margin:  [  ]%  [  ]%  [  ]%  [  ]%  [  ]%
EBITDA:         [  ]   [  ]   [  ]   [  ]   [  ]
```

Converge to sector median margin by Y+3 unless strong thesis for above-market margins.

### Step 3 — Free Cash Flow to Firm (FCFF)

```
EBITDA
- D&A              → EBIT
- Taxes (EBIT × t) → NOPAT
+ D&A              → Operating CF
- CapEx
- ΔNWC (Working Capital change)
= FCFF
```

### Step 4 — WACC Calculation

```
Cost of Equity (CAPM):
  Ke = Rf + β × (Rm - Rf) + size premium
  
  Risk-Free Rate (Rf):    [10Y gov bond yield, current]
  Beta (β):               [levered, sector comparable]
  Equity Risk Premium:    [5.5% default for US, 6.5% EU]
  Size Premium:           [0% large cap / 1-3% mid / 3-5% small]

Cost of Debt:
  Kd (pre-tax):           [credit spread + Rf]
  Kd (post-tax):          [Kd × (1 - tax rate)]

Capital Structure:
  Debt / (Debt + Equity): [market values, not book]
  Equity / (Debt + Equity): [complement]

WACC = Ke × E/(D+E) + Kd(1-t) × D/(D+E)
```

Default WACC ranges by risk profile:
- Low risk (utility/pharma): 7-9%
- Medium risk (industrial/consumer): 9-11%
- High risk (tech/growth): 11-15%

### Step 5 — Terminal Value

Use Gordon Growth Model (preferred) or Exit Multiple:

**Gordon Growth:**
```
TV = FCFF(last year) × (1 + g) / (WACC - g)
g = long-term GDP growth (2-3% default)
```

**Exit Multiple:**
```
TV = EBITDA(last year) × EV/EBITDA(exit multiple)
Exit multiple = entry sector multiple × 0.85 (conservative haircut)
```

TV should represent 50-70% of total EV. If >80%, extend projection period.

### Step 6 — Enterprise Value & Equity Value

```
PV of FCFs:    Σ [FCFF(t) / (1+WACC)^t]
PV of TV:      TV / (1+WACC)^n
─────────────────────────────────────────
Enterprise Value (EV):   [sum]
- Net Debt:              [Total Debt - Cash]
- Minority Interest:     [if applicable]
+ Associates:            [equity investments]
─────────────────────────────────────────
Equity Value:            [result]
÷ Shares Outstanding:    [current]
─────────────────────────────────────────
Implied Share Price:     [result]
```

---

## Sensitivity Analysis (mandatory)

Always produce a 2D sensitivity table. Default: WACC vs. Terminal Growth Rate.

```
              g=1.5%   g=2.0%   g=2.5%   g=3.0%   g=3.5%
WACC=8.0%    [   ]    [   ]    [   ]    [   ]    [   ]
WACC=9.0%    [   ]    [   ]    [   ]    [   ]    [   ]
WACC=10.0%   [   ]  **BASE**   [   ]    [   ]    [   ]
WACC=11.0%   [   ]    [   ]    [   ]    [   ]    [   ]
WACC=12.0%   [   ]    [   ]    [   ]    [   ]    [   ]
```

Second sensitivity (optional): Revenue CAGR vs. EBITDA Margin.

---

## Common DCF Pitfalls — Flag These

- Terminal value >80% of EV → extend projection or challenge growth rate
- WACC below risk-free rate → recalculate
- Negative FCFF in terminal year → business model issue, flag
- Revenue CAGR > 25% sustained → requires strong justification
- Circular reference in WACC (debt changes with equity value) → use iterative approach
