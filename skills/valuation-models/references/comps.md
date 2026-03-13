# Comps — Comparable Company Analysis Reference

## When to Use
- Market-based valuation anchor (always useful as sanity check)
- When DCF assumptions are highly uncertain
- IPO pricing or M&A fairness opinions
- Fast relative valuation across a sector

## Inputs Required

```
Target Company:      [name / ticker]
Sector:              [GICS classification]
Geography:           [US / EU / Global]
Size bracket:        [revenue range for peer selection]
```

---

## Step-by-Step Execution

### Step 1 — Peer Group Selection

Select 6-10 comparable companies. Criteria (in order of priority):
1. **Same industry** (GICS sub-industry level)
2. **Similar business model** (e.g., SaaS vs. perpetual license)
3. **Similar size** (revenue within 0.3x–3x of target)
4. **Similar geography** (same market dynamics)
5. **Similar growth profile** (within ±10pp revenue growth)

```
Peer Set:
1. [Company A] — [ticker] — [rationale]
2. [Company B] — [ticker] — [rationale]
...
Excluded: [Company X] — [reason: outlier M&A / distressed / different model]
```

Flag if fewer than 5 peers available — valuation less reliable.

### Step 2 — Collect Trading Multiples

For each peer, collect:

```
Company   | EV/Revenue | EV/EBITDA | EV/EBIT | P/E  | EV/FCF | NTM Rev Growth
----------|-----------|-----------|---------|------|--------|---------------
[Peer 1]  |    [x]x   |    [x]x   |   [x]x  | [x]x |  [x]x  |    [x]%
[Peer 2]  |    [x]x   |    [x]x   |   [x]x  | [x]x |  [x]x  |    [x]%
...
----------|-----------|-----------|---------|------|--------|---------------
Mean      |    [x]x   |    [x]x   |   [x]x  | [x]x |  [x]x  |    [x]%
Median    |    [x]x   |    [x]x   |   [x]x  | [x]x |  [x]x  |    [x]%
25th pct  |    [x]x   |    [x]x   |   [x]x  | [x]x |  [x]x  |    [x]%
75th pct  |    [x]x   |    [x]x   |   [x]x  | [x]x |  [x]x  |    [x]%
```

Use **NTM (Next Twelve Months)** multiples as primary. LTM as secondary.

### Step 3 — Select Relevant Multiples

Priority by business type:

| Business Type | Primary Multiple | Secondary |
|---|---|---|
| High-growth tech / SaaS | EV/Revenue | EV/Gross Profit |
| Mature industrial | EV/EBITDA | EV/EBIT |
| Capital-light services | P/E | EV/FCF |
| Capital-intensive | EV/EBITDA | EV/Invested Capital |
| Unprofitable growth | EV/Revenue | EV/Gross Profit |

### Step 4 — Apply Premium / Discount to Target

Justify any deviation from peer median:

```
Premium/discount drivers:
(+) Above-peer revenue growth:      +[x]% to multiple
(+) Higher margins than peers:      +[x]% to multiple
(+) Market leadership / moat:       +[x]% to multiple
(-) Smaller scale / less liquid:    -[x]% to multiple
(-) Higher leverage:                -[x]% to multiple
(-) Execution risk:                 -[x]% to multiple

Net adjustment: [+/-x]% → Applied multiple: [result]x
```

### Step 5 — Calculate Implied EV and Equity Value

```
Selected Multiple: EV/EBITDA = [x]x

Target NTM EBITDA:       $[   ]M
× Applied Multiple:      [x]x
─────────────────────────────────
Implied EV:              $[   ]M
- Net Debt:              $[   ]M
─────────────────────────────────
Implied Equity Value:    $[   ]M
÷ Shares Outstanding:    [   ]M
─────────────────────────────────
Implied Share Price:     $[   ]
```

### Step 6 — Valuation Range

Apply 25th–75th percentile of peer multiples for range:

```
              25th pct    Median    75th pct
Multiple:       [x]x       [x]x      [x]x
Implied EV:    $[  ]M     $[  ]M    $[  ]M
Implied Price: $[  ]      $[  ]     $[  ]
```

---

## Sensitivity Analysis

Vary the applied multiple:

```
Multiple:    [x-1]x   [x-0.5]x   [BASE]x   [x+0.5]x   [x+1]x
Equity Val:  $[   ]    $[   ]    $[   ]     $[   ]     $[   ]
Per Share:   $[   ]    $[   ]    $[   ]     $[   ]     $[   ]
```

---

## Comps Quality Checklist

- [ ] Minimum 5 peers (flag if fewer)
- [ ] Peers verified: same business model, not just same sector code
- [ ] Outliers removed and documented
- [ ] NTM estimates used (not only historical)
- [ ] Premium/discount explicitly justified
- [ ] Data source noted (Bloomberg / FactSet / public filings)

## Common Comps Pitfalls

- Using book multiples instead of market multiples
- Mixing LTM and NTM without flagging
- Including distressed or M&A-rumored companies as peers
- Applying sector median blindly without adjusting for target's growth/margin profile
- Ignoring liquidity discount for private company targets (apply 15-25% DLOM)
