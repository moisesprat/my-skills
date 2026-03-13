# LBO — Leveraged Buyout Reference

## When to Use
- Private equity acquisition scenarios
- Take-private transactions
- Assessing maximum acquisition price a PE firm could pay
- Understanding debt capacity of a business
- Any scenario where financial leverage is the primary value driver

## Core LBO Logic

```
PE firm acquires company using:
  ~30-40% Equity  +  ~60-70% Debt
       ↓
Operates 3-7 years (typical hold: 5 years)
       ↓
Exits via IPO / strategic sale / secondary buyout
       ↓
Returns measured as IRR and MOIC to equity investors
```

Target returns: IRR ≥ 20%, MOIC ≥ 2.0x (PE fund minimums)

---

## Inputs Required

### Transaction Inputs
```
Entry EV/EBITDA multiple:     [x]x  (based on comps + control premium)
LTM EBITDA:                   $[  ]M
Entry Enterprise Value (EV):  $[  ]M  [= EBITDA × multiple]
Existing Net Debt:             $[  ]M
Entry Equity Value:            $[  ]M  [= EV - Existing Net Debt]
```

### Capital Structure (Sources & Uses)

```
SOURCES:                           USES:
Senior Debt:      $[  ]M [x]x EBITDA    Purchase Equity:  $[  ]M
Subordinated:     $[  ]M [x]x EBITDA    Refinance Debt:   $[  ]M
Sponsor Equity:   $[  ]M [x]%           Transaction Fees: $[  ]M (~2% EV)
                  ─────────                               ─────────
Total:            $[  ]M                Total:            $[  ]M
```

Debt capacity benchmarks by sector:
- Stable / defensive (consumer staples): 5-6x EBITDA
- Cyclical (industrials): 4-5x EBITDA
- High growth (tech): 3-4x EBITDA (lenders focus on recurring revenue)

### Debt Terms
```
Senior Debt:
  Interest Rate:    SOFR + [x]% (or fixed [x]%)
  Amortization:     [x]% annually (typically 5-10%)
  Maturity:         [5-7 years]

Subordinated / PIK:
  Interest Rate:    [x]% (higher, often 10-14%)
  PIK option:       [Yes/No]
  Maturity:         [7-9 years]
```

---

## Step-by-Step Execution

### Step 1 — Operating Model (5-year hold)

```
Year:              Y+1    Y+2    Y+3    Y+4    Y+5
Revenue:           [  ]   [  ]   [  ]   [  ]   [  ]
Revenue Growth:    [  ]%  [  ]%  [  ]%  [  ]%  [  ]%
EBITDA Margin:     [  ]%  [  ]%  [  ]%  [  ]%  [  ]%
EBITDA:            [  ]   [  ]   [  ]   [  ]   [  ]
- D&A:             [  ]   [  ]   [  ]   [  ]   [  ]
EBIT:              [  ]   [  ]   [  ]   [  ]   [  ]
- Interest:        [  ]   [  ]   [  ]   [  ]   [  ]
EBT:               [  ]   [  ]   [  ]   [  ]   [  ]
- Taxes:           [  ]   [  ]   [  ]   [  ]   [  ]
Net Income:        [  ]   [  ]   [  ]   [  ]   [  ]
+ D&A:             [  ]   [  ]   [  ]   [  ]   [  ]
- CapEx:           [  ]   [  ]   [  ]   [  ]   [  ]
- ΔNWC:            [  ]   [  ]   [  ]   [  ]   [  ]
= Free Cash Flow:  [  ]   [  ]   [  ]   [  ]   [  ]
```

### Step 2 — Debt Repayment Schedule

```
Year:                  Entry   Y+1    Y+2    Y+3    Y+4    Y+5
Opening Debt:          [   ]   [   ]   [   ]   [   ]   [   ]
+ PIK Interest:        —       [   ]   [   ]   [   ]   [   ]
- Cash Sweep:          —       [   ]   [   ]   [   ]   [   ]
- Mandatory Amort.:    —       [   ]   [   ]   [   ]   [   ]
= Closing Debt:        [   ]   [   ]   [   ]   [   ]   [   ]

Cash Available for Sweep = FCF after mandatory amortization
Assume 100% cash sweep unless restricted
```

### Step 3 — Exit Valuation

```
Exit Year:              Y+5 (default, adjust as needed)
Exit EBITDA:           $[  ]M
Exit EV/EBITDA:        [x]x  (assume same as entry or justify change)
                        ────────────
Exit EV:               $[  ]M
- Remaining Debt:      $[  ]M  (from debt schedule)
+ Remaining Cash:      $[  ]M
                        ────────────
Exit Equity Value:     $[  ]M
```

Exit multiple assumption: use entry multiple as base case.
Bull case: +1x turn. Bear case: -1x turn.

### Step 4 — Returns Calculation

```
Equity Invested:      $[  ]M   (at entry)
Exit Equity Value:    $[  ]M   (at exit)

MOIC = Exit Equity / Entry Equity = [x]x

IRR: solve for r where:
  Entry Equity = Exit Equity / (1+r)^n
  
  Year 0:    -$[  ]M  (equity invested)
  Year 5:    +$[  ]M  (exit proceeds)
  IRR:        [x]%

Quick IRR reference:
  2.0x in 5 years ≈ 15% IRR
  2.5x in 5 years ≈ 20% IRR
  3.0x in 5 years ≈ 25% IRR
  3.5x in 5 years ≈ 29% IRR
```

---

## Sensitivity Analysis (mandatory for LBO)

**Primary: Entry Multiple vs. Exit Multiple**
```
               Exit 6x   Exit 7x   Exit 8x   Exit 9x   Exit 10x
Entry 7x IRR:  [  ]%     [  ]%     [  ]%     [  ]%     [  ]%
Entry 8x IRR:  [  ]%     [  ]%   **BASE**    [  ]%     [  ]%
Entry 9x IRR:  [  ]%     [  ]%     [  ]%     [  ]%     [  ]%
Entry 10x IRR: [  ]%     [  ]%     [  ]%     [  ]%     [  ]%
```

**Secondary: Revenue Growth vs. EBITDA Margin**
```
               Margin-2pp  Margin-1pp  BASE  Margin+1pp  Margin+2pp
Growth-2%:     [  ]%       [  ]%      [  ]%   [  ]%       [  ]%
Growth BASE:   [  ]%       [  ]%      [  ]%   [  ]%       [  ]%
Growth+2%:     [  ]%       [  ]%      [  ]%   [  ]%       [  ]%
```

---

## Maximum Affordable Price (MAP)

Work backwards from target IRR to find max entry multiple:

```
Target IRR: 20% minimum
Target MOIC: 2.5x minimum

Solve for: Max Entry EV where IRR ≥ 20% in base case
Max Entry EV:      $[  ]M
Max EV/EBITDA:     [x]x
vs. Current Ask:   [x]x

Conclusion: [Deal works / Overpaying by [x]x turns]
```

---

## LBO Quality Checklist

- [ ] Business has stable, recurring cash flows (LBO requires debt service)
- [ ] Asset base supports collateral (secured lenders requirement)
- [ ] Management team aligned (rollover equity or new hire plan)
- [ ] Clear exit path identified (strategic buyers, PE secondaries, IPO market)
- [ ] Covenant headroom tested (minimum 15-20% buffer on EBITDA covenants)
- [ ] Downside case still achieves >15% IRR

## Common LBO Pitfalls

- Underestimating interest burden impact on cash flow
- Ignoring working capital absorption in growth years
- Exit multiple = entry multiple without justification
- Not modelling PIK toggle in downside scenario
- Forgetting transaction fees (M&A advisory, financing fees, legal): typically 2-3% of EV
- Using EBITDA without adjusting for maintenance CapEx (use EBITDA - CapEx for debt capacity in asset-heavy businesses)
