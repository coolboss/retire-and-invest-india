# Retire & Invest · India

A lightweight, zero-dependency suite of static HTML retirement planning calculators built specifically for Indian retirees and investors. Runs 100% client-side in the browser—no backend, no build step, no telemetry, and full offline support.

## Included Tools

### 1. Retirement Runway (`retirement-runway/`)
The core Indian corpus-sizing and asset-allocation planner.
- **21 Indian Investment Avenues:** Side-by-side comparison of SCSS, POMIS, RBI Floating Rate Bonds, Senior-Citizen & Small Finance Bank FDs, PPF, Tax-Free Bonds, AAA Corporate Bonds, Short-Duration Debt, Arbitrage, Hybrid/Multi-Asset funds, Index/Flexi-Cap Equity, Gold ETFs, REITs/InvITs, and Annuities.
- **Equity Allocation Paradox Curve:** Live 0%–100% equity sweep against Bank FD, RBI Bonds, or Arbitrage funds showing where survival probability peaks versus where extra equity boosts median legacy wealth while worsening sequence-of-returns failure risk.
- **Category-Level Indian Inflation:** Compares Official CPI (~5%) against Realistic urban household inflation (6.5% essentials, 11% healthcare, 8% travel) and Stress scenarios.
- **Three-Bucket Allocation Guide & 85% Affordability Solver.**

### 2. Retirement Runway · Adaptive Lab (`retirement-adaptive/`)
A standalone companion strategy lab for testing dynamic decumulation rules and historical Indian market paths without overwriting your core planner's saved settings.
- **4 Equity Glidepaths:** Static mix, Rising Equity Glidepath (Pfau–Kitces, default 30%→70%), Declining Glidepath (70%→30%), and an explicit 2-bucket Cash-Buffer simulation.
- **6 Dynamic Withdrawal Rules:** Static inflation-adjusted, Skip-raise after losses, Guyton–Klinger guardrails, Endowment blend, Bengen Floor & Ceiling, and Core-Protected guardrails (keeping Essentials + Health at 100% while flexing Discretionary, Travel, and Occasional spending).
- **3 Simulation Return Engines:**
  - *Parametric (fat-tail):* Custom equity/gold compound returns with a 1-in-20 crash regime.
  - *India Bootstrap (1-yr):* Resamples calendar years from 2000–2025 Indian data (NSE Nifty 50, 24K Gold in ₹, 1–3Y Bank FD, India CPI).
  - *India Block Bootstrap (3-yr):* Resamples circular 3-year blocks to preserve multi-year market and inflation regimes (2000–02 slump, 2008–09 crash/rebound, 2009–13 high CPI).
- **Saraogi's Modified Failure Rate & 4-Pillar Score:** Flags both portfolio depletion and prolonged real spending drops below 67% of planned budget.

## Shared Modeling Highlights (FY 2026–27)

- **New-Regime Income Tax (`Auto` mode):** Nil up to ₹12 L with Section 87A marginal relief, slab rates through 30%, surcharge marginal relief at ₹50 L / ₹1 Cr / ₹2 Cr, and 4% cess. Pre-retirement taxable income is deflated to today's ₹ to prevent artificial bracket creep.
- **Capital Gains Accuracy:** Section 112A equity LTCG drag scales dynamically with real equity corpus size relative to the ₹1.25 L/person annual exemption. Gold ETFs and 35–65% hybrid funds are modelled under Section 112 (no ₹1.25 L exemption). Debt-fund redemptions are included in `Auto` slab estimation.
- **Pre-Tax Volatility & Mid-Year Cash Flows:** Market volatility and crashes are applied pre-tax (taxes do not cushion unrealised losses), and annual withdrawals are split mid-year to approximate monthly drawdowns.

## Repository Structure

```text
.
├── index.html                  # Landing page introducing both tools
├── retirement-runway/
│   └── index.html              # Core Retirement Runway planner
├── retirement-adaptive/
│   └── index.html              # Standalone Adaptive Lab companion app
├── netlify.toml                # Optional Netlify static deploy config
├── .nojekyll                   # Disables Jekyll on GitHub Pages
└── README.md
```

## Deploying to GitHub Pages or Netlify

### GitHub Pages
1. Upload all files in this package to the root of your `retire-and-invest-india` repository.
2. Open **Settings → Pages**, set **Source** to **Deploy from a branch** (`main` / `/ (root)`), and save.
3. Your tools will be live at:
   - `/` (Landing page)
   - `/retirement-runway/` (Core planner)
   - `/retirement-adaptive/` (Adaptive Lab)

### Netlify
Connect the GitHub repository directly—`netlify.toml` publishes `.` with zero build command and clean security headers.

## Live links

- Landing page: https://coolboss.github.io/retire-and-invest-india/
- Retirement Runway: https://coolboss.github.io/retire-and-invest-india/retirement-runway/
- Adaptive Lab: https://coolboss.github.io/retire-and-invest-india/retirement-adaptive/

Rupee for Life (the personal finance guide that used to live here) now has its own repo: [coolboss/rupee-for-life](https://github.com/coolboss/rupee-for-life).

## Disclaimer

These tools are educational planning aids, not personalised financial or tax advice. Small-savings rates and tax rules change periodically; review your plan annually with actual figures.
