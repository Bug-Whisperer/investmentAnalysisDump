# Canara Bank (NSE: CANBK | BSE: 532483) — Forensic Analysis

**Framework:** Value Investing Analysis Framework **v2.2** — run in **adapted form** (see §0.2; seven tools substituted)
**Analysis date:** 10 August 2026
**Price:** **₹131** (NSE ₹131.15 / BSE ₹131.20, 10-Aug live; prev close ₹131.95). *Screener cached ₹132 @ 07-Aug close — stale by 3 sessions.*
**Market cap:** ₹1,18,800 cr | **BVPS (Jun-26, computed):** ₹131.29 → **P/B 1.00x** | **ECL-adjusted BVPS ₹118.61 → P/B 1.10x**
**TTM standalone EPS ₹21.27 → P/E 6.2x** | Dividend ₹4.20, yield 3.2%
**Position held:** 252 shares @ ₹140.55 = ₹35,419 cost → ₹33,012 now → **−₹2,407 (−6.8%)**

> **Verdict up front: RETIRE (mandate exit). Portfolio fit: NO. Satellite Quality-Compounder lane: TESTED AND FAILED on the discount gate. Conviction: N/A.**

---

## 0. Mandate & Applicability Screen

### 0.1 Mandate Fit — fails, by two orders of magnitude

| Criterion | Mandate requirement | Canara Bank | Result |
|---|---|---|---|
| Market cap | ₹300–2,500 cr | **₹1,18,800 cr** | **48x–396x over** |
| Institutional discovery potential | Pre-discovery / underfollowed | FII **12.68%** + DII **11.91%** = **24.59%**; **15,21,088** shareholders | **Fully discovered** |
| SMILE "S" — distance from the ~₹5,000–6,000 cr institutional threshold | Below it, with room to grow | **20–24x above it** | **Category error, not a judgement call** |
| Sell-side coverage | Sparse to none | Antique, Axis, Motilal, Elara, Macquarie, Nuvama — quarterly, with price targets (₹161–170) | **Saturated** |
| Plausible return ceiling (§7) | Consistent with a 5x+ target | **~2.2x over 5 years (bull); 1.5–1.8x base** | **Structurally incompatible** |

**Graduation-zone rule fires.** Institutional ownership is 24.6% — above the ~20% threshold — coverage is saturated, and the name sits in BSE 100/200/500 and BSE PSU. The discovery re-rating leg this framework exists to exploit **does not exist here.** This is a mandate disqualifier independent of business quality, and it cannot be cured by valuation.

**§0.1a satellite routing:** the core-mandate failure is *not* on quality or governance — both hard gates are clean enough to keep the satellite lane open. It therefore routes to the **Quality-Compounder test (§8)**, which is run in full and formally fails at Gate 4. Detail in §8.

### 0.2 Sector Applicability Adapter — seven tools substituted

| Framework tool | Why it breaks here | Substitute used |
|---|---|---|
| FCF / Owners'-Earnings DCF | CFO swings **−₹39,978 cr (FY23) → +₹60,669 cr (FY25) → +₹7,942 cr (FY26)**: pure balance-sheet noise | Two-stage **residual income** + **justified P/B grid** + DDM sanity check |
| Screener "Free Cash Flow ₹6,652 cr", "CFO/OP 12%", "Working capital days 268→432", "might be capitalizing the interest cost" | All machine-generated on industrial assumptions | **Disregarded entirely** |
| "Contingent liabilities ₹6,04,935 cr" (flagged as a con) | For a bank these are LCs, guarantees, forex and derivative notionals — ordinary course | **Disregarded as a red flag** |
| ROCE (Screener: **6.52%**) | Interest expense is cost of goods for a lender | **RoA 1.0% + ROE 16.1%, with the 15.9x leverage multiple always beside it** |
| Cash-conversion cycle / working-capital trap gate | No inventory, no trade receivables | **Asset-quality integrity gate** (§3) |
| Operating-leverage inflection ("RJ setup") | No fixed-cost/contribution-margin breakeven; growth needs *proportional* regulatory capital | **Cost-to-income + credit-cost normalisation** (§5.3) |
| Depreciation / maintenance capex / CWIP | Screener shows depreciation **₹0** every quarter | Skipped |

**Seven substitutions — well past the three-tool threshold. This analysis is explicitly an adapted run.**

### 0.3 Data-Source Integrity Pre-Check

1. **Live price** ✅ Cross-checked. Screener ₹132 (07-Aug close) vs live ₹131.15/₹131.20 (10-Aug). Working price **₹131**.
2. **Split adjustment** ⚠️ FV is ₹2 (post 1:5 split). Screener's FY15 EPS ₹10.96 against PAT ₹2,931 cr implies ~267 cr shares; actual was 47.5 cr at FV ₹10. **The historical EPS series is partially unadjusted — not used.** All per-share figures below are recomputed from equity capital and net worth.
3. **Consolidation discontinuity** ⚠️ **Found and material.** Consolidated "Expenses" collapse from ₹13,251 cr (Sep-25) to **₹4,002 cr** (Dec-25) and "Other Income" from ₹9,942 cr to **₹2,152 cr**. Cause: **Canara Robeco AMC (51%→38%) and Canara HSBC Life (51%→36.5%) both listed in Oct-2025 and fell below 50%**, reclassifying from subsidiary to associate. Insurance premium income and claims left the P&L. FY26 consolidated revenue growth of +3.9% is therefore **not comparable** to FY25. Corroborated on the balance sheet: Other Liabilities fell ₹80,950 cr → ₹45,999 cr as policyholder liabilities deconsolidated.
4. **PAT vs EPS reconciliation** ⚠️ Consolidated FY26 PAT ₹19,712 cr ÷ 907 cr = ₹21.73, but Screener prints EPS ₹19.70 (implying ₹17,868 cr attributable). **Standalone used throughout** as the clean regulator-audited basis.
5. **Third-party feed errors** ⚠️ A widely-circulated screening blog currently lists Canara at "NPA ~3.7%, ROE ~12.5%, P/B ~0.7x". Actual: **GNPA 1.57%, ROE 16.1%, P/B 1.00x.** Stale by roughly two years. Audited filings take precedence.
6. **Base-year integrity** ⚠️ **The most important data catch in this file.**

   | Screener headline | Base year | Verdict |
   |---|---|---|
   | "5-Yr Profit CAGR: **44%**" | FY21 = ₹2,957 cr | FY21 immediately follows **FY20 loss (−₹1,921 cr)** and **FY18 loss (−₹3,873 cr)**. Post-crisis recovery base. **Artefact.** |
   | "10-Yr Profit CAGR: **24%**" | FY16 = **−₹2,535 cr** | CAGR off a **negative** base is mathematically undefined. **Unusable.** |
   | "5-Yr Stock Price CAGR: **34%**" | Price ~₹30 (2021 trough, ~0.4x book) | Measures the **re-rating off distress**, not compounding. |

   **Normalised off FY15 (₹2,931 cr — the last clean pre-crisis year): FY15→FY26 PAT CAGR = 18.9%.** That is the honest number, and it is what I carry into §4, §5 and §7. Not 44%.

7. **Live-events recency search (last ~6 months)** — completed:

   | Date | Event |
   |---|---|
   | **31 Jul 2026** | Sujit Kumar Sahoo designated **Group Chief Compliance Officer**, 3-year term from 1 July 2026 |
   | **29 Jul 2026** | Q1FY27 earnings-call transcript filed |
   | **27 Jul 2026** | Q1FY27 results; board considered dividend |
   | **6 Jun 2026** | **RBI penalty ₹2,49,658** — currency-chest delayed reporting |
   | **5 Jun 2026** | **RBI penalty ₹41.80 lakh** — CKYCR upload delays + accounts wrongly flagged inoperative (ISE 2025, position as at 31-Mar-2025) |
   | 12 Mar / 9 Mar / 18 Feb / 13 Feb 2026 | Rating updates — CARE, ICRA, CRISIL, India Ratings/Fitch. No downgrade found |

   **Most recent material item: 31 July 2026.** No SEBI action, no auditor resignation, no promoter stake change, no litigation threatening a core licence. Note the sequencing: **two RBI penalties within two days in June, followed by the creation of a Group Chief Compliance Officer post effective 1 July.** That reads as a remedial governance response, which is to management's credit — but it also confirms the compliance lapses were structural rather than clerical.

---

## 1. Business Model, Moat & Market Dynamics — **HARD GATE: FAILS as a compounder, PASSES as a viable business**

### 1.1 Blueprint

120-year-old GoI-controlled (62.93%) universal bank; Syndicate Bank amalgamated 1 April 2020. Gathers deposits, lends the spread, levered **15.9x** (assets ₹18,87,325 cr ÷ net worth ₹1,19,078 cr).

- **Global deposits** ₹16,11,685 cr (+11.63%) | **Global gross advances** ₹12,93,381 cr (+17.97%)
- **NII Q1FY27 ₹10,215 cr (+13.4%)** — first time above ₹10,000 cr
- Overseas advances +34.44% to ₹86,294 cr; overseas deposits +31.57% to ₹1,38,238 cr
- 250 branches planned FY27 (34 in Q1); digital spend >₹3,000 cr
- Residual stakes: **38% of listed Canara Robeco AMC, 36.5% of listed Canara HSBC Life**; subsidiaries/associates contributed ₹325.26 cr in Q1

### 1.2 Moat — **the liability side, and it is narrowing**

v2.2 is explicit: for a bank, the moat is the **deposit franchise**, not the loan book. Anyone can grow advances by pricing aggressively. Scoring it:

| Metric | Trend | Read |
|---|---|---|
| **CASA ratio** | FY22 **35.88%** → FY21 34.33% → Jun-23 30.98% → **Q1FY27 29.70%** | **−618 bps from peak.** Franchise eroding |
| **Cost of funds** | **5.18%** | High for a bank of this scale |
| **Borrowings** | FY25 ₹89,665 cr → FY26 **₹1,55,288 cr = +73.2%** | Wholesale funding surging |
| **Borrowings as % of total funding** | FY25 5.80% → FY26 **9.01%** | Mix shifting away from deposits |
| **Deposit growth vs advances growth** | +11.63% vs **+17.97%** — a **6.34 pp gap** | Loans outrunning the franchise |
| **Credit-deposit ratio** | Jun-25 75.9% → **Jun-26 80.3% (+4.3 pp)** | Balance sheet being worked harder |
| **FCNR(B) programme** | **$2.3–2.5bn**, $775mn raised in July, at ~6.20% effective after CRR/SLR dispensation | **Above** the 5.18% cost of funds |

**This is the finding that settles the moat question.** The bank is funding an 18% loan book with 11.6% deposit growth, plugging the gap with a 73% increase in borrowings and a multi-billion-dollar FCNR(B) programme priced *above* its existing cost of funds. The MD's own framing on the Q1 call — that FCNR(B) at 6.50% costs "around 6.20 some %" after the CRR/SLR benefit and yields "a traction of 30 basis points" — describes replacing expensive bulk deposits with slightly-less-expensive wholesale money. **That is liability management, not a franchise.**

**Pricing power: structurally absent.** ~44% of the book is EBLR-linked and reprices automatically on repo (currently 5.25%, unchanged). The bank does not set the price on nearly half its assets. Per v2.2: *price-taking by structure, not by competitive weakness — and not fixable by management.*

**Direction: eroding.** CASA down, cost of funds high, wholesale share up, CD ratio up. The branch network is a real barrier to entry and a real fixed-cost burden simultaneously.

### 1.3 Demand integrity

Credit demand is **structurally intact** — Indian credit/GDP ~55–60%, system growth ~18% YoY. Not a declining industry. Not a business to avoid.

But three forces dominate the next 3–5 years: (a) **ECL from 1 Apr 2027**, now management-quantified; (b) **NIM structurally capped** at ~2.5% by EBLR repricing and CASA erosion; (c) **funding constraint** — deposits cannot keep pace with the loan book.

**Unequivocal statement: viable business, temporary-hiccup-free, but structurally low-return. Not a decline story; not a compounder story either.**

### 1.4 Capacity & the Growth Ceiling *(v2.2 — required, and decisive)*

For a lender the ceiling is **funding and regulatory capital**, not physical plant.

| Constraint | Rate |
|---|---|
| Deposit growth (funding ceiling) | **11.63%** |
| Self-funding capital growth = ROE 16.1% × retention 79% | **12.72%** |
| Self-funding growth **during** ECL (FY28–29) | **7.34%–8.60%** |
| **Achievable sustainable growth ceiling** | **~11–12%** |
| Current advances growth | 17.97% — **funded by wholesale borrowing, not capacity** |
| System/TAM credit growth | ~18% — **irrelevant as Canara's rate** |

**This is the "industry is growing" fallacy in its purest form.** System credit growing 18% does not mean Canara can grow 18% sustainably; its deposits grow 11.6% and its capital self-funds 12.7% before ECL and ~8% during it. **The 18% currently being printed is borrowed growth, not earned capacity.** Management's own FY27 guidance is 11–12%. I carry **11–12%** — not 18% — into §4.

### 1.5 Per-Share Primacy — restated to today's 907 cr share basis

| FY | Shares (cr) | Net worth (₹cr) | **BVPS** | vs FY15 |
|---|---|---|---|---|
| FY15 | 237.5 | 32,492 | **₹136.81** | 1.00x |
| FY18 | 366.5 | 36,897 | ₹100.67 | 0.74x |
| FY20 | 515.0 | 41,206 | ₹80.01 | 0.58x |
| FY21 | 823.5 | 62,410 | ₹75.79 | 0.55x |
| FY22 | 907.0 | 69,961 | ₹77.13 | 0.56x |
| FY26 | 907.0 | 1,17,705 | **₹129.77** | **0.95x** |

**BVPS FY15 → FY26: ₹136.81 → ₹129.77 = −5.1% over eleven years (−0.48% CAGR).** Net worth grew 3.62x; share count grew 3.82x.

**Segmented by capital-structure regime (v2.2 requirement — both numbers are true and answer different questions):**

| Regime | BVPS | CAGR | Share count |
|---|---|---|---|
| **FY15–FY22** (recapitalisation) | ₹136.81 → ₹77.13 | **−7.9%** | 237.5 → 907 cr (**3.82x dilution**) |
| **FY22–FY26** (flat share count) | ₹77.13 → ₹129.77 | **+13.9%** | **907 cr, unchanged 4 years** |

The long window is a **governance warning about crisis behaviour** — what the sovereign promoter did when the bank needed capital. The recent window is the **evidence about today's engine** — and it is genuinely good: 13.9% per-share book compounding with zero dilution for four years.

**Hard-gate call: "not a compounder", NOT "not a viable business."** Eleven years of zero per-share book growth disqualifies it for a compounder mandate. But the current regime compounds, the book is clean, and the franchise is solvent. Per v2.2 these carry different verdicts, and the distinction governs everything downstream.

---

## 2. Management, Capital Allocation & Governance — **HARD GATE: PASS (amber)**

### 2.1 Controlling-Shareholder Taxonomy *(v2.2 — do not score generically)*

**Type: Sovereign / State (PSU).** Applying the correct row of the taxonomy:

| Signal | Naive reading | **Correct reading for a sovereign promoter** |
|---|---|---|
| Promoter holding **62.93%**, unchanged 4+ years | "Skin in the game" | **Not alignment.** A policy actor. Positive only as a solvency backstop |
| **Zero pledge** | "Strong positive" | **Meaningless.** A sovereign cannot pledge. **No credit given** |
| Stability across 8+ years | "Committed owner" | Neutral — the stake moved 78.52% (FY20) → 62.93% (FY22) through recapitalisation and OFS |

**The governance test that matters for this promoter type is the dilution record — and §1.5 shows it: 3.82x share issuance FY15–FY22, largely at distressed prices, destroying 44% of BVPS.** That is the specific risk the taxonomy tells us to test, and it is the single most relevant precedent for the ECL-era capital question in §1.4.

**Also structural:** PSU bank CEOs serve fixed ~3-year terms. Brajesh Kumar Singh is now MD & CEO. There is no owner-operator with a decade-long stake in outcomes — a permanent ceiling on "visionary leadership" scoring, not a criticism of the individual.

### 2.2 Governance record

| Check | Finding |
|---|---|
| RPT / tunneling | **Clean.** No promoter-rented property, no opaque subsidiary web. Two subsidiaries now separately listed and independently audited |
| Auditors | RBI-mandated rotation of statutory central auditors — no long-tenure conflict |
| SEBI action | **None found** |
| RBI penalties | ₹41.80 lakh (Jun-26, KYC/CKYCR + inoperative accounts); ₹2.49 lakh (Jun-26, currency chest); ₹1.63 cr (Jan-25, PSL/deposit rates/BSBDA) |
| Remedial response | **Group Chief Compliance Officer created, 3-year term from 1 Jul 2026** |
| Board changes | Shareholder director resigned Jul-2025 under RBI fit-&-proper (LIC employee disqualification) — a regulatory technicality, not a governance event |

**Amber, not red.** Penalties are immaterial in rupees (~₹1.7 cr cumulative against ₹19,291 cr TTM PAT) but form a **repeated pattern of operational-compliance lapse**. The Group CCO appointment is the right response. No hard-gate failure.

### 2.3 Buffett's $1 Test — dual window *(v2.2 requirement)*

**Recent window FY22–FY26:** cumulative PAT ₹70,308 cr → retained ~₹56,246 cr. Market cap ~₹26,683 cr (price ~₹30) → ₹1,18,817 cr. Value created ₹92,134 cr.
→ **₹1.64 per ₹1 retained. PASSES.**

**Full-cycle window FY16–FY26 — this one governs the gate:** cumulative PAT ₹69,578 cr → retained ~₹61,229 cr. Market cap ~₹12,526 cr → ₹1,18,817 cr = ₹1,06,291 cr gross. **Less ~₹24,066 cr of fresh equity injected** (net-worth bridge) = ₹82,225 cr attributable to retention.
→ **₹1.34 per ₹1 retained. PASSES.**

**Both windows pass — and I want to be precise that this is a better result than the per-share record alone would suggest.** The gap is explained by *when* the dilution happened: shares were issued at the bottom (FY16–FY21), so the per-share book was crushed, but the *aggregate* market value ultimately created per rupee retained still clears ₹1. Note the per-share reality alongside it: **BVPS over that same FY16–FY26 decade went ₹119.37 → ₹129.77, just +8.7% in ten years.**

### 2.4 Capital allocation classification

**Case (iv) — moderate-return + long runway.** Reinvestment runway is genuinely long (credit/GDP ~55–60%). But incremental ROE is ~14–16% pre-ECL against a 14% cost of equity — reinvesting at roughly 0–2 points above cost of capital. Per v2.2: *"technically accretive and practically unexciting; say so plainly rather than scoring it as a compounder."* Payout 20.4%, dividend ₹4.20, yield 3.2%.

### 2.5 M&A forensics

**Syndicate Bank amalgamation (1 Apr 2020) — state-directed, not management-initiated.**
- Moat: added scale; no distinct competitive advantage acquired
- Per-share: shares 515 cr (FY20) → 907 cr (FY22), **+76%**; BVPS ₹80.01 → ₹77.13. **Owners received a smaller slice of a bigger, no-more-valuable pie. Per-share value destroyed.**
- Financing: no internal capacity — the bank was loss-making
- **Whose decision:** government-directed. Judge the per-share outcome the same way, but **the management-quality inference is entirely different.** This is a sovereign-promoter risk crystallising, not a capital-allocation failure by the executive.

**Subsidiary IPOs (Oct 2025) — genuinely good, and the clearest evidence of competent allocation.**
- **Canara Robeco AMC:** 2.59 cr shares at ₹266; ~₹690 cr realised against a weighted-average cost of **₹2.01/share**. Stake 51%→38%
- **Canara HSBC Life:** 13.775 cr shares at ₹106; ~₹1,460 cr realised. Stake 51%→36.5%
- **Both pure OFS — non-dilutive to Canara Bank shareholders.** Cash in, no new bank shares. Correctly distinguished from a fresh issue, which would have been dilutive.

### 2.6 Guidance vs delivery

| Guidance | Outcome | Category |
|---|---|---|
| FY25 NIM 2.95–3.00% | Fell to 2.55% | **Miss — price/margin** |
| FY26 NIM 2.75–2.80% | Ended 2.54%; MD walked it back early and candidly | **Miss — price/margin** |
| FY26 credit growth 10–11% | Delivered **16%** | **Beat — volume** |
| FY26 GNPA 2.50% | Delivered **1.84%** | **Beat — asset quality** |
| FY27 business growth target | Delivered **14.37%**, advances **17.97%** | **Beat — volume** |
| FY27 NIM 2.50–2.60% | Q1 at 2.52% | On track |

**Pattern: reliable on volume and asset quality, chronically wrong on margin.** Per v2.2, where misses cluster on a variable management does not control, *that is evidence for the §1.2 moat conclusion, not merely a forecasting demerit.* NIM is set by the repo cycle and CASA competition. Management is not failing to forecast; it is failing to control something it cannot control.

---

## 3. Forensic Integrity & Structural Risks — **HARD GATE: PASS (strongest section)**

### 3.1 Asset-quality integrity gate (substituting for the cash-flow gate)

| Metric | Jun-23 | Mar-25 | **Jun-26** |
|---|---|---|---|
| Gross NPA | 5.16% | 2.94% | **1.57%** |
| Net NPA | 1.57% | 0.70% | **0.36%** |
| PCR (incl. written-off) | 88.0% | 93.2% | **94.19%** |
| **NNPA as % of net worth** | — | — | **3.9%** |

**Reported book needs no haircut for under-provisioning.** Net NPA is ₹4,656 cr against ₹1,19,078 cr of net worth. CET1 12.09%, CRAR 16.39%. This is genuinely top-decile among PSU banks and is the strongest fact in the investment case.

### 3.2 …but the book **does** need a haircut for a different reason

**ECL, now management-quantified on the Q1FY27 call: ₹10,000–13,000 cr, absorbed over two years through internal accruals, no capital raise.** RBI's final Directions apply from 1 April 2027; Stage 2 provisioning moves from ~40 bps to a minimum 500 bps.

This is a **known, dated, quantified charge against the same book**:

| ECL | Adjusted BVPS | **P/B at ₹131** |
|---|---|---|
| ₹10,000 cr | ₹120.26 | **1.09x** |
| ₹11,500 cr (midpoint) | **₹118.61** | **1.10x** |
| ₹13,000 cr | ₹116.95 | **1.12x** |

> **The stock is not at 1.00x book. On ECL-adjusted book it is 1.10x.** Every "trading below book value" claim about this name — including Screener's own Pro ("Stock is trading at 0.97 times its book value") — ignores a charge management has already quantified and dated.

### 3.3 Earnings-Quality Direction Check *(required)*

FY23→FY26 PAT went ₹11,345 cr → ₹19,712 cr. **The driver was a falling provision line, not operating expansion.** GNPA fell 5.16% → 1.57%; provisions fell 31.3% YoY in Q4FY26. Meanwhile NIM compressed 53 bps and Q4FY26 operating profit fell ~18%.

With PCR at 94.19% and NNPA at 0.36%, **there is essentially no write-back left to harvest.** Per v2.2: *a profit ramp driven by a cost line at a cycle floor is not an earnings engine — it is a spent tailwind.* And ECL makes the reversal **contractual rather than merely cyclical.**

### 3.4 Top structural risks, quantified

| # | Risk | Sensitivity |
|---|---|---|
| 1 | **NIM capped ~2.5%** (44% EBLR-linked, CASA 29.70%, cost of funds 5.18%) | **−25 bps ⇒ PAT −15.7%**, EPS ₹21.27 → ₹17.92 |
| 2 | **Credit-cost normalisation** from a 0.55% floor | At 0.90%: EPS ₹17.53. At 1.10%: ₹15.39. At 1.40%: ₹12.18 |
| 3 | **ECL transition, 1 Apr 2027** | ₹10,000–13,000 cr = **8.4%–10.9% of net worth**; consumes **33–43% of annual retained earnings** for two years |
| 4 | **Funding/capital squeeze** | Self-funding growth falls to **7.3–8.6%** during ECL against 11–18% growth ambition. Resolution: slower growth, CET1 erosion, or **equity issuance** — and §1.5 shows what issuance has historically done to BVPS |
| 5 | **Sovereign policy risk** | Directed lending, policy-delivery burden, below-book recapitalisation precedent. Unhedgeable |

**No live legal/licence threat found** in the §0.3.7 recency search — no pending court ruling, no concession renewal, no licence at risk. Risk 4 is the one that is new, quantified, and under-discussed.

### 3.5 Imperfect-to-perfect?

**No — the repair is behind you.** GNPA 5.16% → 1.57%; PCR 88% → 94%; losses → ₹19,187 cr PAT; P/B ~0.4x → 1.00x. Per v2.2: *if the clean-up already happened, you are being offered the position after the repair.* What lies ahead is ECL, margin pressure and a funding squeeze — **the opposite of the setup.**

---

## 4. Valuation — **LENS**

### 4.1 Discount rate

**14%**, within v2.2's stated **12–14% band for Indian financials**, at the top of it. Named and held stable, not re-derived from this quarter's risk-free rate.

**Arguing for the top of the band:** deposit moat narrowing (CASA −618 bps, borrowings +73%); no pricing power by regulation; **15.9x leverage**; **3 loss years in 12**; sovereign promoter with a below-book dilution record; a quantified ECL charge landing in 8 months.
**Arguing against 15%:** genuinely top-decile asset quality (NNPA 0.36%, PCR 94.19%); CET1 12.09%; a real, if narrowing, deposit franchise; four consecutive years of 13.9% per-share book compounding.

### 4.2 Reverse model (PRIMARY LENS) — implied sustainable ROE

| Cost of equity | On **reported** book (₹131.29) | On **ECL-adjusted** book (₹118.61) |
|---|---|---|
| 12% | 11.04% | 11.66% |
| 13% | 12.18% | 12.89% |
| **14% (chosen)** | **13.38%** | **14.18%** |
| 15% | 14.64% | 15.52% |

**Achievable, capped at the §1.4 growth ceiling — not at TAM:** RoA 0.90% (consensus FY29) × leverage ~15.5x ⇒ **ROE ~14.0%**, range **13–15%** post-ECL. Today's 16.1% is pre-ECL and provision-floor assisted.

**The gap: implied 14.18% vs achievable 13–15%. The price sits in the middle of the achievable range. There is no cushion in either direction.**

**Asymmetry-applicability test** *(required before invoking the false-reject warning)*: the warning protects businesses with **expanding returns and an undiscovered runway**. Canara has **compressing NIM, an eroding CASA base, a fully discovered register (24.6% institutional), and a −0.48% eleven-year BVPS CAGR**. **The asymmetry clause does not apply.** No compounder is being rejected on a technicality here.

### 4.3 Justified P/B grid *(v2.2 — grid, never a point estimate)*

At **sustainable ROE 14%**:

| g ＼ CoE | 12% | 13% | **14%** | 15% |
|---|---|---|---|---|
| 8% | 1.50x | 1.20x | **1.00x** | 0.86x |
| 9% | 1.67x | 1.25x | **1.00x** | 0.83x |
| 10% | 2.00x | 1.33x | **1.00x** | 0.80x |
| 11% | 3.00x | 1.50x | **1.00x** | 0.75x |

At **ROE 13%**, CoE 14%: 0.67x–0.83x. At **ROE 15%**, CoE 14%: 1.17x–1.33x.

**Model-fragility disclosure:** the ratio explodes as g → CoE (see the 3.00x and 5.00x cells at CoE 12%). **Do not anchor on any single cell.** The robust anchors are the grid as a whole plus the peer cross-check below.

**Peer cross-check (the most robust tool here):** SBI ~1.3x on ROE ~14.5%; Bank of Baroda ~0.9x on ROE ~13%; PNB ~0.7x on ROE ~11%. Canara at **1.00x reported / 1.10x ECL-adjusted** on ROE 16.1% falling to ~14%. **In line with the peer group on ECL-adjusted book — neither cheap nor dear.**

### 4.4 Intrinsic value RANGE at CoE 14%

| Scenario | Reported book | **ECL-adjusted book** |
|---|---|---|
| Bull — ROE holds 16% | ₹180 | ₹162 |
| Base+ — fade to 15% | ₹160 | ₹145 |
| **Base — fade to 14%** | **₹142** | **₹128** |
| Base− — fade to 13% | ₹125 | ₹112 |
| Bear — fade to 11.5% | ₹101 | ₹91 |
| Stress — fade to 10% | ₹79 | ₹71 |

**IV range: ₹91–₹162 (ECL-adjusted) | base case ₹112–₹145, midpoint ₹128.**
**Price ₹131 is ~2% ABOVE the ECL-adjusted base case and ~8% below the reported-book base case.** Fair value, on the honest basis marginally dear.

### 4.5 Double-counting flag & rate stability *(required)*

**Not double-counting.** I have not applied a punitive rate *and* penalised the name for "implied growth too high." At 14% the implied ROE (14.18%) sits inside the achievable range; the conclusion is "no cushion," not "too expensive."

**Rate stability — disclosed honestly: the VALUATION conclusion does flip across the range.** At 12% CoE the price requires only 11.0–11.7% ROE against 13–15% achievable — a real cushion, and the name would screen as modestly attractive. At 15% it requires 14.6–15.5% — no cushion, screens dear. **A valuation-only verdict here would be a statement about the discount rate, not about the business.**

**But the verdict below is not rate-dependent**, because it is driven by the mandate axis and the return ceiling — neither of which moves with the cost of equity. That distinction is the point of keeping mandate fit as a separate axis.

---

## 5. Re-Rating, Operating Leverage & Catalyst

### 5.1 Which risk dominates

**Earnings contraction, not multiple contraction.** At 6.2x on a 94%-provisioned book the multiple has little room to fall; the earnings base has room to halve (§3.4). Structural downside ~₹95–105 (0.80–0.88x ECL-adjusted book) on a credit-cycle turn: **−20% to −27%.** Bounded, not catastrophic — but the monitoring triggers must watch *credit cost and NIM*, not the P/E.

### 5.2 Optical illusion — both directions

**Forward direction — weak.** ₹131 ÷ ₹21.27 = 6.2x TTM. FY27E EPS ~₹23 → 5.7x; FY28E (post-ECL) ~₹21–23 → ~5.9x. That is **linear drift off a single-digit base**, and per v2.2 explicitly *signals nothing.* There is no stored leverage to be revealed.

**Reverse direction — this is the one that fires.** Credit cost is the cycle-extreme input:

| Credit cost | PAT (₹cr) | EPS | **P/E @ ₹131** |
|---|---|---|---|
| **0.55% (current floor)** | 19,291 | ₹21.27 | **6.2x** |
| 0.70% | 17,836 | ₹19.66 | 6.7x |
| **0.90% (normal mid-cycle)** | 15,896 | **₹17.53** | **7.5x** |
| 1.10% | 13,956 | ₹15.39 | 8.5x |
| 1.40% (stress) | 11,046 | ₹12.18 | 10.8x |

**The 6.2x is provision-floor cheapness.** Normalise and it is 7.5x — the market pricing earnings it does not believe are durable.

### 5.3 The double-peak test — **and an honest correction**

v2.2 asks whether this is the classic double-peak trap: **peak NIM + trough credit cost simultaneously**. It is not.

- **NIM 2.52% is 53 bps BELOW its own recent peak (3.05%) — a trough, not a peak**
- **Credit cost ~0.55% with PCR 94.19% — a floor**

**So: trough NIM + trough credit cost.** One input can improve; one can only worsen. That is a genuinely more balanced picture than a pure value trap, and I want to state it plainly rather than force the diagnostic: **these earnings are not peak-inflated.** There is real NIM optionality if the rate cycle turns.

What tilts it negative is asymmetry of *certainty*: the provision reversal is **contractual and dated** (ECL, 1 Apr 2027, ₹10,000–13,000 cr), while the NIM recovery is **exogenous, undated, and outside management's control.**

### 5.4 RJ operating-leverage inflection — **structurally absent**

Per §0.2, this diagnostic does not transfer to a bank, and forcing it would mislead. Stating why rather than faking a score: there is no fixed-cost/contribution-margin breakeven; cost-to-income is already **46.86%** (better than Central Bank 58.6%, Punjab & Sind 61%) with no under-absorbed base to fill; the bank is at **16.1% ROE, at or above its own decade-high profitability**, so the "depressed-and-about-to-inflect" precondition fails outright; and **growth requires proportional regulatory capital**, which v2.2 names as the definitional opposite of operating leverage.

Substituted diagnostic: **cost-to-income is deteriorating** (46.86% Q3FY26 → 53.82% Q4FY26), with 250 new branches and >₹3,000 cr digital spend planned in FY27. Fixed costs are stepping **up**, not being absorbed.

### 5.5 Spent-Catalyst Inventory *(required)*

| Catalyst | Status | Evidence |
|---|---|---|
| Asset-quality normalisation | **SPENT** | GNPA 5.16% → 1.57%; PCR 94.19%; nothing left to recover |
| Multiple re-rating off a distressed base | **SPENT** | ~0.4x → 1.00x book; 5-yr price CAGR 34% |
| Value unlock (subsidiary listings) | **SPENT** | Robeco + HSBC Life both listed Oct-2025; ~₹2,150 cr realised |
| Sector re-rating | **SPENT** | Nifty PSU Bank +55% off the Mar-2025 low; ATH Nov-2025 |
| Index inclusion | **SPENT** | Already BSE 100/200/500, BSE PSU, Nifty PSU Bank |
| Institutional entry / sell-side initiation | **SPENT** | FII+DII 24.6%; saturated coverage |
| Residual stake sales (Robeco 38%, HSBC Life 36.5%) | **LIVE** | RBI norms require further reduction. Non-dilutive. **~1–2% of market cap** |
| NIM recovery on a rate-cycle turn | **SPECULATIVE** | Repo unchanged at 5.25%. Entirely exogenous, undated |
| ROE-gap closure toward SBI's 1.3x | **SPECULATIVE** | Requires sustained ROE >16% *through* ECL. Low probability |
| Debt payoff / deleveraging | **N/A** | Not applicable to a bank |

**Six of ten catalysts are SPENT. One live catalyst is worth 1–2% of market cap. The two remaining are speculative and exogenous.**

### 5.6 Dead-money diagnosis

Per v2.2, name which of the two causes applies:

- **(a) Obscurity** — a good cheap business nobody looks at; mispricing will close. ❌ **Does not apply.** 24.6% institutional, 15.2 lakh shareholders, saturated coverage.
- **(b) Correct pricing** — fully discovered and fairly valued; nothing left to close; only fundamental improvement can move it. ✅ **This is the case.**

**Consequence: the return from here is the return of the business, with no re-rating cushion.** Stock is −11.3% over six months, 50-DMA ₹128.90 below 200-DMA ₹139.26. Time is a cost: the base case (§7) is ~1.5–1.8x over five years ≈ 9–12% price CAGR plus 3.2% yield.

---

## 6. The Multibagger Traits Scanner

### Peter Lynch — 2 of 6

| Test | Result |
|---|---|
| Dull / boring industry | ✅ |
| **Ignored / low institutional ownership** | ❌ **FII 12.68% + DII 11.91% = 24.59%**; MFs 6.31% |
| Insider buying | ❌ GoI static at 62.93% for 4+ years |
| Sensible buybacks | ❌ PSU banks do not buy back |
| Inventories vs sales | N/A |
| Hidden assets | ✅ 38% of listed Robeco + 36.5% of listed HSBC Life ≈ **~5% of market cap** — real, **not thesis-changing** |

### Vijay Kedia — SMILE: **1 clear pass of 4**

| | Test | Result |
|---|---|---|
| **S** | Small in size | ❌ **FAIL — ₹1,18,800 cr vs the ~₹5,000–6,000 cr threshold = 20–24x above it.** Free float 37.07% ≈ ₹44,000 cr. Liquidity is ample **precisely because institutions are already in — v2.2 scores that as a fail, not a pass** |
| **M** | Medium in experience | ✅ **PASS.** 120 years; survived the FY16–FY20 NPA crisis; absorbed Syndicate Bank |
| **L** | Large in aspiration | ❌ **FAIL.** FY27 credit guidance **11–12%**, down from 16% delivered. 3-year-term CEO. **Guidance direction is down** |
| **E** | Extra-large market potential | ⚠️ **SPLIT.** TAM vast (credit/GDP 55–60%), but at 11–12% the company compounds to only **1.7–1.8x revenue in ten years**, not 10x. **The pond is vast; the fish is no longer small** |

### Buffett & Munger — **0 of 3 economic tests**

| Test | Result |
|---|---|
| Undeniable pricing power | ❌ **Mandated price-taker** — 44% EBLR auto-repricing |
| Sustained ROE/ROCE >20% *without* heavy leverage | ❌ **16.1% ROE on 15.9x leverage. RoA 1.0%** |
| Economic engine from high-quality owner earnings | ❌ FY23–26 growth was **provision write-back**, not operating expansion (§3.3) |

### Migration roadmap — **not applicable** (already large-cap)

Substituted question: *what closes the multiple gap to SBI's ~1.3x, and what is the probability?* Requires sustained ROE >16% through the ECL transition, NIM recovery above 2.75%, and credit cost held below 0.75% through a cycle. **Probability: low**, against management's own moderating guidance.

**Scanner total: Lynch 2/6 · SMILE 1/4 · Buffett-Munger 0/3.**

---

## 7. Napkin Math

Modelling net worth forward with **ECL charged explicitly** in FY28–FY29:

| Scenario | Assumptions | BVPS FY31 | Exit P/B | Price | MoM | Price CAGR | **+3.2% div = total** |
|---|---|---|---|---|---|---|---|
| **Bull** | ROE 16.5%→15.5%, ECL ₹10,000 cr, re-rate to SBI-like 1.30x | ₹224 | 1.30x | ₹291 | **2.22x** | 17.3% | **20.5%** |
| **Base+** | ROE 15.5%→14.0%, ECL ₹11,500 cr, P/B 1.10x | ₹212 | 1.10x | ₹234 | **1.78x** | 12.3% | **15.5%** |
| **Base** | Same, P/B 0.95x | ₹212 | 0.95x | ₹202 | **1.54x** | 9.0% | **12.2%** |
| **Bear** | ROE 14.0%→11.5%, ECL ₹13,000 cr, P/B 0.75x | ₹196 | 0.75x | ₹147 | **1.12x** | 2.3% | **5.3%** |

**Plausible return ceiling: ~2.2x over five years. Base case 1.5–1.8x. Bear 1.1x.**

Against the mandate's yardstick — *earnings ~3x in 5 years, multiple re-rates 15x → 25x ⇒ ~5x* — **this fails by a wide margin. There is no 5x here and no arithmetic path to one.**

**Simplicity trap, both directions:** you do **not** need a 10-tab model. The thesis is two variables — sustainable ROE and exit P/B. That honesty is a point in its favour. But per v2.2, *a simple thesis is not automatically a good one — a two-variable thesis can be perfectly honest and still describe a bond substitute.* **That is exactly what this is: a 12–15% total-return instrument with bounded downside.**

### The 10-year-old test

> "It's a very old bank the government owns most of. It borrows from savers at about 5% and lends at about 8%, keeping about 2.5 paise on every rupee. It borrows sixteen rupees for every one it owns, so small mistakes hurt a lot.
>
> A while ago lots of borrowers didn't pay back. It lost money in three years out of twelve and had to sell so many new shares that the pie got bigger while each old slice got smaller. That's why a share bought in 2010 is still worth less today, sixteen years later.
>
> Right now it looks cheap because it just finished cleaning up all the old bad loans, so profits look the best they've ever looked. But next April a new rule makes it set aside another ₹10,000–13,000 crore, and it's lending faster than savers are giving it money — so it's borrowing the difference from abroad at a higher rate. It isn't broken. It just can't get much better from here."

**Per v2.2: if the plain-language version reads as the bear case, say so. It does. That is the finding.**

---

## 8. Verdict & Allocation

### Step 0 — Mandate verdict carried forward
**FAILS.** Market cap 48–396x above the band; institutional ownership 24.6%; SMILE "S" 20–24x above threshold; return ceiling ~2.2x vs a 5x+ mandate. Magnitude: **not marginal, categorical.**

### Step 1 — Hard gates

| Gate | Result | Basis |
|---|---|---|
| **Business quality** | ⚠️ **Fails as "not a compounder"; PASSES as "viable business"** | BVPS −0.48% CAGR over 11 years; NIM −53 bps and capped; CASA −618 bps; ROE 16.1% only via 15.9x leverage (RoA 1.0%); no pricing power. **But**: no structural demand decline, no obsolescence, no broken franchise, and +13.9% BVPS CAGR in the current regime |
| **Governance & forensic integrity** | ✅ **PASS (amber)** | No RPT tunneling, no SEBI action, no auditor issue; OFS monetisations genuinely accretive and non-dilutive. Amber: repeated RBI compliance penalties; sovereign promoter with a below-book dilution record; 3-year CEO terms |
| **Asset-quality integrity** (substituting cash-flow gate) | ✅ **PASS — strongly** | GNPA 1.57%, NNPA 0.36% (3.9% of net worth), PCR 94.19%, CET1 12.09%, CRAR 16.39% |
| **Per-share compounding record** | ⚠️ **Split** | FY15–FY22 **−7.9%**; FY22–FY26 **+13.9%** with flat share count |

**Which failure is it? "Not a compounder" — NOT "not a viable business."** No fraud, no accounting manipulation, no structural demand decline, no working-capital trap. Per v2.2 this routes to **RETIRE or HOLD**, never to AVOID/EXIT, and never to Buy.

### Step 2 — Discount rate
**14%**, top of v2.2's 12–14% band for Indian financials, justified in §4.1. Not double-counting. **Valuation conclusion is rate-sensitive and I disclose it: attractive at 12%, fair at 14%, dear at 15%. The RETIRE verdict is not rate-sensitive** — it rests on the mandate axis and the return ceiling, neither of which moves with the cost of equity.

### Step 3 — Price discipline

**IV range (ECL-adjusted, CoE 14%): ₹91–₹162 | base case ₹112–₹145, midpoint ₹128.**
**Price ₹131 = ~2% above the ECL-adjusted base midpoint.**

| Zone | Band | Action |
|---|---|---|
| Deep value (different mandate) | **< ₹90** (~0.76x adj book) | Genuine bargain — but still not this mandate |
| Satellite-eligible discount (~25–30% off base IV) | **₹90–₹96** | Would open the OWN gate. **Not available** |
| **Fair value — where we are** | **₹112–₹145** | **No adding, no urgency to sell** |
| Trim | **> ₹175** (~1.48x adj book) | Bull-case perfection priced |

### Step 4 — Verdict Coherence Check *(mandatory)*

| Check | Answer | Permitted actions |
|---|---|---|
| Hard gate failed as "not a viable business"? | **No** | — |
| Business quality failed as "not a compounder" only? | **Yes** | RETIRE or HOLD — never Buy |
| Mandate screen failed on quality/governance? | **No** — gates clean | Satellite lane stays **open** |
| Mandate failed ONLY on growth-ceiling/size, gates clean, per-share compounding real? | **Yes** (13.9% BVPS CAGR FY22–26) | **RETIRE/HOLD at fair value; OWN only at a genuine discount** |
| Calling OWN — Quality Compounder at fair value? | **No — declined.** Gate 4 fails (see below) | Correctly downgraded |
| Portfolio fit NO for the core sleeve? | **Yes** | Must pair with RETIRE / OWN / TRIM / EXIT → **RETIRE ✅** |
| Catalysts predominantly SPENT? | **Yes — 6 of 10** | Buy would require explicit justification. Not a Buy |
| Verdict flips with the discount rate? | **Valuation yes; mandate verdict no** | Disclosed in §4.5 |
| Influenced by the holder's average cost or unrealised P&L? | **No — struck.** Re-derived at zero shares | ✅ |

**All rows coherent.**

### The Satellite "OWN — Quality Compounder" gate, tested in full

| # | Gate | Result |
|---|---|---|
| 1 | Both hard gates pass cleanly | ✅ Pass (governance amber, not fail) |
| 2 | Real per-share compounding in the current regime | ✅ **Pass — BVPS +13.9% CAGR FY22–FY26, share count flat** |
| 3 | Fails core mandate *only* on return ceiling / size / spent discovery | ✅ Pass |
| 4 | **Genuine margin of safety: ~≥25–30% discount to base IV, or implied ROE comfortably below achievable** | ❌ **FAIL. Price is 7.7% below reported-book base IV and 2.3% ABOVE ECL-adjusted base IV. Implied ROE 14.18% sits mid-range against 13–15% achievable — no cushion** |
| 5 | Base-case total return ≥13–15% with survivable bear | ⚠️ Marginal — base 12.2%, base+ 15.5%, bear +5.3% (survivable) |
| 6 | Beats the lazy alternative (index / cheap large-cap compounder) | ❌ Not demonstrably, at fair value with no catalyst |

**Gate 4 is dispositive.** v2.2 states it plainly: *"Fair value fails this test — that is the line between OWN and HOLD/RETIRE. A discount is the entire difference."* **This is not an OWN — Quality Compounder. It would become one at roughly ₹90–96**, and I'd revisit it there.

---

## THE FINAL VERDICT

### 1. Tactical action: **RETIRE (mandate exit)**

Hard gates pass in the "viable business" sense. Price is fair. **The mandate screen fails categorically** — 48–396x outside the size band, discovery leg spent, return ceiling ~2.2x against a 5x+ mandate. There is **no thesis break and no urgency.** Exit on capital reallocation only (Reason 1b), gated on an identified replacement.

Explicitly **not** EXIT/AVOID: no fraud, no accounting manipulation, no structural decline, no working-capital trap, book genuinely clean.
Explicitly **not** HOLD: v2.2 permits HOLD only where the mandate screen passes; it does not. *"A Hold on a name that fails the mandate screen is not a decision; it is a deferral."*
Explicitly **not** OWN — Quality Compounder: Gate 4 fails on the discount.

### 2. Discount rate: **14%**
Top of the 12–14% band for Indian financials. Not double-counting. Valuation flips across 12–15%; **the mandate verdict does not.**

### 3. Intrinsic value range
**₹91–₹162 (ECL-adjusted) | base ₹112–₹145, midpoint ₹128.**
Price ₹131 = **+2% vs base midpoint**. Upside to bull ₹162 = +24%; downside to bear ₹91 = −31%.
**Margin of safety required to buy: below ~₹90–96. Not available.**

### 4. Re-rating catalyst & discovery runway
**The runway has already been run.** Six of ten catalysts SPENT. The one LIVE catalyst (residual Robeco/HSBC Life stake sales) is worth 1–2% of market cap. The two remaining are speculative and exogenous. Dead-money cause is **(b) correct pricing**, not obscurity — which per v2.2 *is a reason to leave, not a reason to wait.*

### 5. Portfolio fit: **NO** (core sleeve) · **NO** (satellite sleeve, at this price)

- Core: market cap 48–396x over band; SMILE 1/4; Buffett-Munger 0/3; ceiling 2.2x
- **Satellite: fails Gate 4 on the discount.** Would qualify at ~₹90–96 — worth writing down as a watch level
- **Where it does belong:** a PSU-value or dividend-income sleeve, where 1.00x reported book (1.10x adjusted), a 3.2% cash-funded yield, and bounded downside on a 94%-provisioned book is a perfectly sound proposition. **It is a good asset in the wrong portfolio.**

### 6. Conviction Rating: **N/A** — not a Buy call

*Counterfactual for calibration: had this been forced to a Buy it would cap at **3/10** — gated by the weakest hard-gate pillar (business quality: −0.48% eleven-year BVPS CAGR, 15.9x leverage on 1.0% RoA, a narrowing deposit moat), with no margin of safety and 6 of 10 catalysts spent. v2.2's own band: "3–4 — weak; probably should be Watch or Retire, not Buy."*

### Entry & Accumulation Plan
**None issued** — RETIRE calls get no accumulation plan. Reference bands are in Step 3; **₹90–96 is the level at which this becomes a genuine value proposition for a different mandate**, and the level at which the satellite gate would reopen.

---

## Exit & Sell Discipline — pre-committed triggers

**Default = do nothing.** Burden of proof sits on the sell. **Your ₹140.55 average cost is struck from this analysis** — the verdict was re-derived at zero shares. The −6.8% paper loss is not an argument in either direction; note only that a realised short-term capital loss can be set off against other capital gains in India, so there is **no tax drag** on exiting here.

### Reason 1b — Mandate exit (**the live one**)
- **Trigger: an identified in-mandate candidate (₹300–2,500 cr, pre-discovery, both hard gates clean) reaching 7+ conviction and requiring funding.** The bar is cleared *in principle* by the §0.1 failure; it awaits only a specific destination.
- **Cash test:** vs an identified 7+ conviction Buy → **reallocate.** vs cash/liquid fund while searching → **do not sell.** A 12–15% compounder with bounded downside beats ~6% cash on the mere expectation that something better exists.
- **Sequencing: find the replacement first, then fund it from here.** At ₹33,012 the position is small enough to create no urgency; it need not be the first thing you touch.

### Reason 3 — Thesis break → **full Exit, price-independent**

| # | Trigger |
|---|---|
| 1 | **Any fresh equity issuance below 1.2x book** — the exact mechanism that took BVPS from ₹136.81 to ₹129.77. **A GoI OFS is non-dilutive and is NOT a trigger — distinguish carefully** |
| 2 | **ECL disclosure exceeding ₹15,000 cr**, or a capital raise announced to fund it |
| 3 | **CET1 below 10.5%** — capital-raise pressure, i.e. trigger 1 in waiting |
| 4 | **PCR below 85%** for two consecutive quarters — write-back being used to manufacture EPS |
| 5 | **Slippage above 1.5% annualised**, or GNPA rising QoQ for two consecutive quarters |
| 6 | **Credit cost above 1.00%** for two consecutive quarters — EPS ₹21 → ₹15 |
| 7 | **NIM below 2.40%** for two consecutive quarters |
| 8 | **CASA below 28%**, or borrowings above 12% of total funding — the deposit moat breaking |
| 9 | **Cost-to-income above 55%** for two consecutive quarters |
| 10 | Auditor qualification/resignation, or RBI supervisory action beyond a monetary penalty (business restriction, PCA) |

### Reason 2 — Egregious valuation **and** peaking earnings → **Trim**
Trim 20–30% above **₹175 (~1.48x ECL-adjusted book)** *while* credit growth decelerates below 10%. Above ₹175 with ROE still ≥15% and growth ≥12% is a hold, not a sell.

### Reason 4 — Reverse model structurally impossible → **Exit**
Fires only if price implies sustainable ROE **above ~18%** — never delivered by Indian PSU banking through a full cycle at 2.5% NIM. Currently implies 14.18%. **Dormant.**

---

## Verification items outstanding

| Item | Why it matters | How to resolve |
|---|---|---|
| **Canara's own Stage-1/2/3 ECL parallel-run disclosure** | Management's ₹10,000–13,000 cr is a guided range, not a disclosed computation. **This is the single item that most changes the verdict** | Q2/Q3 FY27 investor presentation |
| **SMA-1 / SMA-2 book** | Leading indicator for triggers 5 and 6; absent from Screener | Investor presentation |
| FY26 annual report RPT schedule | Governance gate rests on secondary sources | BSE filing (available, not yet read) |
| Q1FY27 CET1/CRAR (exact) | Trigger 3 baseline; I used Jun-24-era 12.09%/16.39% | Q1FY27 presentation |
| Full Q1FY27 concall transcript | Read via secondary summaries only | BSE, filed 29 Jul 2026 |
| Mark-to-market of residual Robeco (38%) / HSBC Life (36.5%) stakes | Precise sum-of-parts; estimated at ~5% of market cap | Current market prices of both listed entities |

**Single most verdict-changing unresolved item: the ECL parallel-run disclosure.** If it comes back materially above ₹15,000 cr (>12.6% of net worth), the adjusted book falls below ₹115, the self-funding growth rate drops under 7%, and an equity raise moves from possible to likely — which would convert this from a clean RETIRE into a **thesis break under trigger 1** and force a full Exit regardless of the mandate discussion.

---

*Research and due-diligence framework output, not investment advice. I am not a registered investment adviser. Framework v2.2 run in **adapted form** — seven tools substituted per §0.2, all named. Screener's CFO, Free Cash Flow, ROCE, working-capital-days and contingent-liability fields are structurally invalid for a bank and were disregarded, not overlooked. Screener price (₹132, 07-Aug close) was stale; all valuation uses the live 10-Aug price of ₹131. Headline Screener CAGRs (5-yr profit 44%, 10-yr profit 24%, 5-yr price 34%) were rejected for base-year distortion and replaced with a normalised 18.9% FY15→FY26 PAT CAGR. Cross-verify against primary filings before acting.*
