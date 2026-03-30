# TROV Blueprint

**Browser-based residential real estate underwriting tool for 1–4 unit investment properties.**

🔗 **Live at [trov.estate](https://trov.estate)**

---

## What is TROV Blueprint?

TROV Blueprint is a free, two-stage residential real estate underwriting tool. It is browser-based, requires no account or login, and models deals with lender-grade precision across three loan types — Conventional, FHA, and DSCR.

It is built for serious real estate investors who want to underwrite 1–4 unit income-producing properties the way a lender actually does — not just a back-of-napkin estimate.

---

## Two Stage Architecture

### Stage 1 — Screener
Quick acquisition-level analysis to determine whether a deal is worth pursuing before committing to full underwriting.

- Deal Dashboard
- Deal Inputs
- Loan Sizing
- Income
- Expenses
- Cashflow
- Deal Metrics
- Deal Sensitivity

### Stage 2 — Underwriting Engine
Full hold-period financial modeling for deals that pass the screener.

- UW Dashboard
- UW Inputs
- Refi Engine
- Amortization
- Debt Schedule
- Proforma
- Property Value
- Equity Flow
- Capital Recovery
- Exit
- Returns

---

## Key Features

### FHA Loan Type — House Hacking Mode
When FHA is selected the tool automatically assumes owner-occupancy of one unit. Rental income is calculated from non-owner units only, matching how FHA owner-occupied financing actually works for 2–4 unit properties.

### FHA Self-Sufficiency Test (Auto-Activation)
For 3–4 unit properties using FHA financing the self-sufficiency test activates automatically per HUD Handbook 4000.1. The tool calculates whether 75% of gross market rent from all units covers full PITI plus mortgage insurance and displays a clear pass or fail result. No other residential underwriting software currently models this automatically.

### DSCR Three-Constraint Loan Sizing
TROV sizes DSCR loans the way a non-QM lender actually does — computing the maximum loan amount under three simultaneous constraints: DSCR floor, LTV cap, and debt yield minimum. The binding constraint is identified explicitly.

### PMI and MIP Cancellation Mid-Amortization
- Conventional PMI cancels when the loan balance falls to 80% of the original purchase price
- FHA MIP cancels after 132 months for loans originated at or below 90% LTV
- Both cancellations are reflected in actual monthly cash flow projections

### Dual Property Valuation Methods
Track property value using either cap rate on annual NOI or a fixed appreciation rate. Both methods feed live into LTV calculations, refinance engine constraint sizing, equity flow era separation, and exit proceeds.

### Dual Independent Sensitivity Systems
- Stage 1 sensitivity — rent, vacancy, interest rate, insurance, taxes, variable expense multipliers
- Stage 2 sensitivity — rent growth, expense growth rates, exit cap rate, refi rate, refi LTV, refi closing costs, discount rate
- Both systems operate independently with Best, Base, Worst, and Stress scenarios

### Cascading Refinance Engine
The refinance event looks up the actual property value and loan balance at the trigger month from the live proforma and amortization schedule, sizes the replacement loan using three-constraint logic, and cascades through debt schedule, proforma, equity flow, capital recovery, and returns automatically.

### Dual IRR Distinction
- Leveraged IRR — full equity cashflow including refi proceeds and sale proceeds
- IRR from Operations Only — operating cashflows only, excluding refi and exit
- Separates income-generation performance from financing and exit timing

---

## Who It Is For

- Serious self-directed residential real estate investors
- Investors analyzing 1–4 unit income-producing properties
- Anyone who currently uses a custom Excel model and wants a structured browser-based alternative
- Investors evaluating FHA house hacking deals on 2–4 unit properties
- Investors sizing DSCR loans and wanting to understand lender constraints

---

## Privacy

All calculations run entirely in your browser. No data is stored, transmitted, or shared. Your deal inputs exist only in your current browser session.

---

## Status

TROV Blueprint is in active development. A full module-by-module audit against the underlying financial model is currently in progress. See [trov.estate/about](https://trov.estate/about) for current verification status of each module.

---

## Disclaimer

TROV Blueprint is a financial modeling tool for educational and analytical purposes only. All outputs are hypothetical projections based entirely on user-provided inputs. This tool does not constitute financial, investment, tax, or legal advice. Always conduct your own due diligence and consult qualified professionals before making any investment decision.

---

*Not affiliated with trovestate.com, the former Trov insurance application, or any other similarly named product or service.*
