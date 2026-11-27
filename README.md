# Dimos Mossoras

**I test trading claims until they break.**

Mathematics undergraduate at the University of Athens (NKUA), graduating 2028.
Most of my work is falsification: I take a published result — an SSRN or JFE paper,
a prop-firm "protocol", a YouTube edge — write the hypothesis, rules, costs and
success criteria into a spec, lock it **before computing a single number**, then run
it on real data with commission and slippage on both sides of every trade.

**11 claims tested. 1 survived.** The negative results are the ones that took the work.

### Selected results → [`edge-lab`](https://github.com/ItsD1m/edge-lab)

| Claim | Verdict |
|---|---|
| Turn-of-month effect (Xu & McConnell, *FAJ* 2008) | **Rejected.** The paper's window ranks 15th of the month's 21 positions; family-wise p = 0.71. Post-2006 the 95% CI excludes the claimed effect at **98.6% power** — a rejection, not a small sample. |
| Commodity value factor (Asness, Moskowitz & Pedersen, *JF* 2013) | **Passed, then killed.** 7.46%/yr, t = 2.11, family-wise p = 0.0296 — until re-priced off ETFs with correct roll accounting: 0.68%/yr, t = 0.27. It was a **roll artifact**. |
| Residual momentum (Blitz, Huij & Martens, 2011) | **Split verdict.** Alpha 0.834%/mo, t = 4.97 on 49 paper industry portfolios; 0.076%/mo, t = 0.28 on 9 tradeable ETFs net of costs. The driver is the **size of the cross-section**, not the residualisation. |
| Sector rotation on a 200-day filter | **Rejected.** The alpha *is* `timing(SPY, 200)` — add it as a factor and t falls from 2.02 to 1.01. |
| RBOB gasoline, Monday short (my own search) | ✅ **Survived.** 26 years, 911 trades, PF 1.67 in-sample / 1.44 out-of-sample, t = 5.42, random-benchmark p = 0.001. |

The engine behind these is ~2,500 lines: automated lookahead detection that re-runs
each strategy on truncated data, minimum-detectable-effect analysis *before* the test,
trial counting with family-wise correction and deflated Sharpe, random direction and
time-of-day-matched random entry benchmarks, cost stress at 2× and 3×, Monte Carlo
and walk-forward. Every variant I try is logged — one study carries 3,816 of them.

### Other work

Live execution and risk tooling on the Interactive Brokers and Tastytrade APIs ·
a SQL + Power BI
analytics stack for the Athens Exchange (25 securities, 936 trading days, 23k price
rows; integrity constraints enforced in the schema, star-schema export, 18 DAX
measures) · satellite nowcasting of Cushing crude storage
from Sentinel-2 imagery (430 tanks, 94 MMbbl, paired t = 25) · reproducible
public-data analysis on Eurostat and ELSTAT — an EU financial-stress map, salary
versus work-life balance across Europe (r = 0.37), Greek housing cost burden by
income quintile.

**Python** (pandas, NumPy, statsmodels, SciPy) · **SQL** · **R** · Power BI · Git

### Looking for

Quantitative trading or research internship, **summer 2027**. Interested in
market making, options and energy — and in the sort of desk where a rejected
hypothesis counts as a result.

🎸 Outside this, I play guitar.
