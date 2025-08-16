# Portfolio Optimization in Excel — Efficient Frontier, MVP & Optimal Risky Portfolio across 8 ETFs


## Case Description
You act as an investment analyst building a diversified ETF portfolio (equities, bonds, real estate, gold). Using historical prices, you calculate returns and risk, construct the Minimum-Variance Portfolio (MVP), and find the Optimal Risky Portfolio (ORP) with and without short-selling. You then apply two-fund separation to blend the ORP with a risk-free asset.

**Universe (8 ETFs):** VTI, IJS, EFA, VWO, VNQ, TLT, LQD, IAUF.  
**Risk-free rate (annual):** 3.00%.

## Tasks
- Compute monthly holding-period returns (HPR) per ETF and summarize arithmetic & geometric means.
- Build the variance–covariance matrix; derive monthly and annualized risk metrics.
- Construct:
  - **MVP Case 1 (no shorting)** and **Case 2 (shorting allowed)**.
  - **ORP Case 1 (no shorting)** and **Case 2 (shorting allowed)** maximizing Sharpe.
- Apply **Two-Fund Separation** to combine the risk-free asset with the ORP.
- Provide reconciliation checks (weights sum, portfolio variance recalculation, symmetry of Σ).

## Accounting/Analytics Steps
1. **Data prep**
   - Compute HPR: `HPR_t = Price_t / Price_{t-1} - 1` for each ETF.
   - Clean missing rows; align dates across tickers.

2. **Single-asset stats**
   - **Arithmetic mean (monthly):** `=AVERAGE(HPR_range)`
   - **Geometric mean (monthly):** `=PRODUCT(1+HPR_range)^(1/COUNT(HPR_range))-1`
   - **Annualization:**
     - Return (arith): `= (1 + mean_monthly)^12 - 1`
     - Stdev: `= STDEV.S(HPR_range) * SQRT(12)`

3. **Risk model**
   - **Σ (variance–covariance):** `=COVARIANCE.P(HPR_i_range, HPR_j_range)` for all i,j
   - **Portfolio variance:** `σ_p^2 = wᵀ Σ w`
     - In Excel: `=MMULT(TRANSPOSE(w_range), MMULT(cov_matrix_range, w_range))`
   - **Portfolio stdev:** `σ_p = SQRT(σ_p^2)`
   - **Sharpe (annual):** `=(E[R_p] - r_f) / σ_p`

4. **Optimization (Solver)**
   - **MVP Case 1:** _Minimize_ `σ_p^2` s.t. `SUM(w)=1`, `w_i ≥ 0`.
   - **MVP Case 2:** _Minimize_ `σ_p^2` s.t. `SUM(w)=1` (shorting allowed).
   - **ORP Case 1:** _Maximize_ Sharpe s.t. `SUM(w)=1`, `w_i ≥ 0`.
   - **ORP Case 2:** _Maximize_ Sharpe s.t. `SUM(w)=1` (shorting allowed).

5. **Two-Fund Separation**
   - Combine risk-free and ORP:  
     `E[R_mix] = α·r_f + (1−α)·E[R_ORP]`  
     `σ_mix = (1−α)·σ_ORP` (because `σ_rf = 0`)

## Trial Balance / Data Summary (tables + checks)
**Equal-weight baseline (used in “Portfolio Risk/Return.xlsx”):** each ETF at **12.5%**, risk-free = **3.00%** (for Sharpe).  
**Portfolio (equal-weight) — Annualized results:**
| Metric | Value |
|---|---:|
| Portfolio Return (Annual) | **11.49%** |
| Portfolio Variance (Annual) | **1.9129%** |
| Portfolio Std Dev (Annual) | **13.83%** |
| Weights Sum | **100.00%** ✅ |
| Σ symmetry | **Yes** (by construction) ✅ |

**Single-asset highlights (monthly → annual):**
- **Best Geometric Return:** VTI **1.83%** → **24.30%** (annual).
- **Lowest Geometric Return:** TLT **0.19%** → **2.28%** (annual).
- **Lowest monthly stdev:** LQD **2.30%**; **Highest:** IJS **8.59%**.

## Financial Statements / Results (key numbers)
### Minimum-Variance Portfolio (MVP)
**Case 1 (no shorting):**
- **E[R] (annual):** **3.15%**, **σ (annual):** **7.25%**  
- **Weights:**
| ETF | Weight |
|---|---:|
| VTI | 0.00% |
| IJS | 0.00% |
| EFA | 0.94% |
| VWO | 0.00% |
| VNQ | 0.00% |
| **TLT** | **23.04%** |
| **LQD** | **66.80%** |
| IAUF | 9.22% |
| **Total** | **100.00%** ✅ |

**Case 2 (shorting allowed):**
- **E[R] (annual):** **0.56%**, **σ (annual):** **6.35%**  
- **Weights:**
| ETF | Weight |
|---|---:|
| **VTI** | **-16.52%** |
| **IJS** | **24.83%** |
| **EFA** | **16.77%** |
| **VWO** | **-31.29%** |
| **VNQ** | **-18.15%** |
| **TLT** | **21.20%** |
| **LQD** | **85.81%** |
| **IAUF** | **17.33%** |
| **Total** | **≈100.00%** ✅ |

> Allowing shorting pushes more weight into **LQD** and uses shorts as hedges to drop variance further.

### Optimal Risky Portfolio (ORP, Sharpe-max)
**Case 1 (no shorting):**
- **E[R] (annual):** **18.64%** | **σ (annual):** **14.81%** | **Sharpe:** **1.056**  
- **Weights:** VTI **74.32%**, TLT **25.68%** (others **0%**).  
  _Corner solution concentrates in two assets._

**Case 2 (shorting allowed):**
- **E[R] (annual):** **30.77%** | **σ (annual):** **16.16%** | **Sharpe:** **1.719**  
- **Weights:**  
  - **Longs:** VTI **170.90%**, IJS **31.20%**, TLT **77.90%**, IAUF **20.00%**  
  - **Shorts:** EFA **−50%**, VWO **−50%**, VNQ **−50%**, LQD **−50%**  
  - **Total:** **≈100.00%** ✅

### Two-Fund Separation (example blend)
Using **α = 50%** in risk-free (3%) and **50%** in ORP Case 1:
- `E[R_mix] = 0.5·0.03 + 0.5·0.1864 = **10.82%**`
- `σ_mix = 0.5·0.1481 = **7.41%**`  
_Check: weights sum to 100% ✅_

## Mapping / Logic (from source to outputs)
- **Prices ⟶ HPR:** `=(Price_t/Price_{t-1})-1`  
- **HPR ⟶ Single-asset stats:**  
  - Arithmetic mean: `=AVERAGE(range)`  
  - Geometric mean: `=PRODUCT(1+range)^(1/COUNT(range))-1`  
  - Annualize: returns via compounding; stdev via `*SQRT(12)`
- **HPR ⟶ Σ:** `=COVARIANCE.P(HPR_i, HPR_j)` for all i,j
- **Weights & Σ ⟶ σ_p:** `=SQRT(MMULT(TRANSPOSE(w), MMULT(Σ, w)))`
- **Weights & means ⟶ E[R_p]:** `=SUMPRODUCT(w, mean_vector)`
- **Sharpe:** `=(E[R_p]-r_f)/σ_p`
- **Solver configs:**  
  - MVP: Minimize `σ_p^2` with `SUM(w)=1`; Case 1 adds `w_i≥0`.  
  - ORP: Maximize Sharpe with same constraints (Case 2 allows shorts).

## How I Built It (tools & techniques)
- **Excel:** dynamic ranges, `MMULT`, `TRANSPOSE`, `SUMPRODUCT`, `STDEV.S`, `COVARIANCE.P`, compounding.  
- **Solver:** nonlinear optimization; constraint management (no-short vs. short).  
- **Design:** separate sheets for scenarios; clear assumption cells (risk-free rate, target/constraints); consistent labeling for automated summaries.



## What I Learned

- How constraints (no-short vs. short) shape the MVP and ORP, often creating corner solutions.
- Why geometric means better reflect compounding for long-horizon performance.
- How covariance structure drives diversification: lower correlation improves risk reduction at the portfolio level.
- Practical application of two-fund separation to dial risk/return precisely.

## Quick Skills Snapshot

- Excel Solver for mean-variance optimization (MVP & Sharpe-max).
- Building Σ matrices and using matrix algebra (MMULT) for portfolio risk.
- Compounding & annualization (arith vs. geom means).
- Two-Fund Separation and risk budgeting.
