# Ksolves India Ltd (NSE: KSOLVES | BSE: 543599)
## Forensic Financial Analysis & Value/GARP Assessment — Framework v2.3
### Independent Re-Run — Clean Slate, Unanchored

| | |
|---|---|
| **Analysis date** | 26 August 2026 |
| **Reference price** | **₹274.45** (NSE close, 24-Aug-2026) |
| **Cross-check** | ₹277.25 (10-Aug-26, ICICI Direct); ₹291.05 (Yahoo/NSE delayed); Screener cached price **stale** |
| **Shares outstanding** | 2.3712 cr (FV ₹5, post-split) |
| **Market cap** | **₹651 cr** |
| **Net cash** | ₹17 cr (30-Jun-2026) → **EV ₹634 cr** |
| **TTM P/E (consol)** | **17.5×** | 
| **P/B** | ~22.4× |
| **Dividend yield** | ~4.0% |
| **Position held** | None declared — analysed as a fresh open-from-zero decision |
| **Framework run** | Standard (industrial/services); **no sector adapter substitutions required** |

> **Methodology note.** This is a genuine second-pass rebuild from primary and near-primary sources (BSE/NSE filings, Q4 FY26 and Q1 FY27 concall transcripts, CRISIL rating rationales, company IR disclosures), with zero anchoring to any prior pass. Reconciliation against the earlier run is deliberately placed **after** the verdict (Appendix A) to avoid contaminating the analysis.

---

## ⚠️ HEADLINE FINDING — STATED FIRST, AS THE FRAMEWORK REQUIRES

**Ksolves passes the market-cap band but fails the mandate on the substance the band is a proxy for: institutional discovery has already happened, and been given back.**

This is not a pre-discovery micro-cap. It is a **post-discovery, post-de-rating** micro-cap. Shareholder count went from **120 (Mar-21) → 62,190 (Sep-25)**, a ~500× retail discovery event. FII holding went **0.00% → 1.87% (Mar-24) → 0.08% (Mar-26)** — institutions arrived and left. The stock is **−62.6% from its ₹733.83 all-time high (19-Jan-2024)** and still trades at **22× book**. The re-rating engine this framework exists to exploit **has already run its cycle in both directions.** Retail is now net *leaving* (62,190 → 59,268).

Separately and independently, **business quality fails as "not a compounder"**: EPS has gone **backwards** over two years, and operating margin has compressed **16 percentage points in five years**.

---

## 0. MANDATE & APPLICABILITY SCREEN

### 0.1 Mandate Fit Screen

Mandate parameters applied: ₹300–2,500 cr core band; pre-discovery/underfollowed; target ~5×+ over five years.

| Criterion | Mandate requirement | Ksolves | Pass/Fail |
|---|---|---|---|
| Market cap | ₹300–2,500 cr | **₹651 cr** — core sweet spot | ✅ PASS |
| Institutional discovery potential | Pre-discovery / underfollowed | FII **0.08%**, DII **0.01%**, **zero MF schemes**, no broker research reports | ⚠️ **AMBIGUOUS — see below** |
| SMILE "S" — distance from ~₹5–6k cr threshold | Below, with room to grow into it | 0.11–0.13× of threshold; ample headroom on paper | ✅ PASS |
| Sell-side coverage | Sparse to none | None found | ✅ PASS |
| Plausible return ceiling (§7) | ~5×+ / 5 yr | **Bull ~2.5×; Base ~1.34×** | ❌ **FAIL** |

**The ownership-vs-size adjudication (v2.3 rule: where they disagree, ownership wins).** Here the rupee band says PASS and the *raw* ownership percentages appear to say PASS too — 0.08% FII looks maximally undiscovered. **This is a trap, and reading it naively is the single biggest error available on this name.**

The framework's own language resolves it: *"Retail-driven re-rating (shareholder count up 10x, P/B expanded dramatically without institutional participation) can spend the re-rating leg even with low reported institutional ownership."*

That is precisely and literally what happened:

| Date | Shareholders | FII % | Event |
|---|---|---|---|
| Mar-2021 | 120 | 0.00% | Pre-discovery (SME board) |
| Mar-2022 | 1,778 | 0.00% | Discovery begins |
| Mar-2023 | 12,498 | 0.16% | |
| **Jan-2024** | — | — | **All-time high ₹733.83** |
| Mar-2024 | 46,302 | **1.87%** | Peak institutional interest |
| Sep-2025 | **62,190** | 0.10% | Peak retail; institutions gone |
| Mar-2026 | 59,268 | **0.08%** | Retail now exiting too |

Low FII% here is **not virgin territory — it is a vacated position.** The correct read is not "institutions haven't found it yet" but "institutions found it, priced it, and left." Per the framework's two-cause dead-money split (§5), this is **cause (b): correct pricing after discovery**, not cause (a): obscurity. Those look identical on a screen and demand opposite conclusions.

**Verdict: MANDATE FAIL** — on the return ceiling (hard arithmetic) and on spent discovery (the re-rating leg is not merely thin, it has been round-tripped).

**Satellite routing:** Deferred to §8. Preview — the satellite lane is **CLOSED** because the failure is *not* purely on the size/ceiling axis; per-share compounding and moat direction also fail.

### 0.2 Sector Applicability Adapter

Ksolves is an **asset-light IT services business**. It is **not** a bank, NBFC, insurer, holdco, or REIT. The framework's standard machinery — FCF/Owners' Earnings DCF, cash-conversion cycle, ROCE, $1 test — **all apply as designed. No substitutions made.**

Two calibrations rather than substitutions:
1. **ROCE/ROE of 127%/132% must NOT be read as a moat signal.** For a people business employing almost no capital, astronomical return ratios are an arithmetic artefact of a near-zero denominator. They prove the business *doesn't need capital*; they say nothing about defensibility. Scoring these as "Buffett-grade returns" would be a category error.
2. **Depreciation/maintenance-capex/CWIP analysis is immaterial** (fixed assets ₹6 cr on ₹163 cr revenue) — noted and skipped.

### 0.3 Data-Source Integrity Pre-Check

| # | Check | Result |
|---|---|---|
| 1 | **Live price** | ⚠️ **Screener cached price stale** (showed 13-Jul and 21-Jul stamps across fetches). Live cross-check: ₹274.45 (24-Aug), ₹277.25 (10-Aug). **Anchored to ₹274.45.** Screener market cap (₹653–694 cr across snapshots) internally inconsistent with its own displayed price — do not trust. |
| 2 | **Split/bonus adjustment** | ✅ **PASS.** Tested `PAT ÷ 2.3712 cr` against reported EPS for every year FY21–FY26; all reconcile within ₹0.20. Screener's EPS series **is** fully restated for both the FY22 bonus (equity capital ₹1cr→₹12cr via reserve capitalisation — **non-dilutive**) and the FY25 stock split (FV ₹10→₹5). Long-run per-share CAGRs are therefore usable. |
| 3 | **Consolidation discontinuities** | Subsidiaries: Kartik Solutions Pvt Ltd (100%, acq. FY19) and Ksolves LLC USA (100%, w.e.f. 11-Jun-2021). CRISIL rates on a combined basis. **No deconsolidation events.** Standalone vs consolidated gap is material at the margin: Q1 FY27 revenue **+6.5% standalone vs +10.0% consolidated** — the US subsidiary carries the growth. **Consolidated used throughout.** |
| 4 | **PAT vs EPS reconciliation** | ✅ FY26 consolidated: ₹34.33 cr ÷ 2.3712 cr = ₹14.48 = reported EPS ₹14.48. Exact. |
| 5 | **Third-party feed errors** | Multiple found. 52-week high quoted variously as ₹354.85 / ₹402 / ₹405.10 / ₹537 across feeds (mix of BSE/NSE, pre/post-split, and stale windows). Market cap quoted ₹651–₹813 cr. TipRanks shows a stale ₹322.50 with a Jan-2026 earnings date. **Audited filings and the two most recent live quotes take precedence.** |
| 6 | **Base-year integrity for every CAGR** | ⚠️ **Two artefacts identified and discarded:** (a) Screener's **"10-Yr profit growth 74%"** and **"10-Yr sales growth 58%"** are built off a FY16 base of ~₹0 cr PAT / ₹2 cr sales — **meaningless, discarded.** (b) The **5-yr EPS CAGR of 33.3%** uses FY21 as base — but FY21 was a **boom year** (revenue tripled ₹8cr→₹24cr), i.e. an *elevated*, not depressed, base. It is therefore not a low-base artefact, but it flatters by compounding off a step-change. **The operative, honest figure is the FY24→FY26 window: EPS −1.7% CAGR.** That number, not 33%, is carried into §4, §5 and §7. |
| 7 | **Live-events & recency search (last ~6 months)** | Completed 26-Aug-2026. **No SEBI/regulatory action, no litigation, no auditor or board resignations, no promoter pledge or stake change found.** Promoters filed **nil-encumbrance declarations with NSE/BSE on 09-Apr-2026**. CRISIL **reaffirmed BBB/Stable on 05-Dec-2025** (no downgrade). **The single most material live event is commercial, not legal: the 15-Jul-2026 Q1 FY27 disclosure that two large clients have ramped down and that FY27 guidance is withdrawn.** Most recent material item: **15-Jul-2026**. |

---

## 1. BUSINESS MODEL, MOAT & MARKET DYNAMICS — *HARD GATE*

### The Business Blueprint

Ksolves is a **CMMI Level 3 offshore software services firm** founded 2012 by Ratan Srivastava, headquartered in Noida with delivery centres in Noida/Indore, a US sales office, and East Africa presence. It sells **billable engineering capacity** across Salesforce (its largest practice), Odoo/ERP, Big Data (Kafka/Spark/NiFi), AI/ML, DevOps, and penetration testing.

**How it converts to cash:** time-and-material and managed-services engagements, billed monthly, collected in ~55–70 days. There is no inventory, no retention money, no unbilled-revenue overhang. Historically excellent cash conversion (CFO/OP 90–95%).

**Revenue architecture (FY26/Q1 FY27):**
- **Geography:** 82% overseas; **North America 63%** (was ~70% in FY23, ~64.8% FY24, ~60% FY25 per CRISIL). Europe/Australia the stated diversification targets.
- **Customer concentration: top 10 clients > 50% of revenue** *(confirmed by an analyst question on the Q1 FY27 call, unchallenged by management).*
- **Recurring:** management claims >80% from repeat customers. **Caveat — the CFO redefined this on the Q1 FY27 call:** *"More than 80% of our revenue comes from repeat customers, including new additional work from these clients. This percentage can vary each quarter."* That is **repeat-customer revenue, not contracted recurring revenue.** It is a materially weaker claim than "82% recurring" implies, and the two ramped-down clients prove the point.
- **Segment mix:** Services ~97%, Products ~3% — **and management has now explicitly abandoned products.**

### 🔴 The Moat Assessment — ERODING, and proven with a metric trail

The framework demands the *direction* of the moat be proven with a multi-period metric, not asserted. Here is the trail:

| | FY21 | FY22 | FY23 | FY24 | FY25 | FY26 |
|---|---|---|---|---|---|---|
| **Operating margin (standalone)** | **45%** | 43% | 43% | 43% | 35% | **29%** |

**A 16-percentage-point compression in realisation over five years.** Management attributes FY25–FY26 to "strategic investments" (ESOP costs, senior leadership hires, international branding, new labour regulations). That is a *partially* legitimate explanation — but note what it means either way: **a business that must spend 16 points of margin to keep growing 18% does not have pricing power.** Whether the margin went to competitors (price-taking) or to its own employees (wage inflation with no ability to pass it on), the economic conclusion is identical.

**Corroborating evidence the moat is thin:**
- **Revenue per employee is nearly flat:** FY24 ₹25.7 L → FY25 ₹26.1 L → FY26 ₹27.1 L. ~2.7% CAGR — barely wage inflation. Growth is **headcount-driven, not realisation-driven.** This is the arithmetic signature of labour arbitrage, not IP.
- **CRISIL's own stated weaknesses:** *"high fixed cost base & susceptibility to employee attrition and vulnerability of operating margin."* An independent credit assessor names margin vulnerability as a rating constraint. The rating itself — **BBB/Stable** — is modest for a debt-free company, reflecting small scale and concentration.
- **The product business has been abandoned.** On the Q1 FY27 call, asked about growing product contribution: *"We are focusing solely on services and plan to be a completely service-based company."* The Odoo app store franchise (Dashboard Ninja, #1 app) was the **only genuinely IP-like, non-linear asset** on the balance sheet. Walking away from it converts Ksolves into a **pure people-arbitrage shop** with no scalable intangible. Management frames this as margin-accretive focus; structurally, **it is the removal of the only moat candidate.**

**ROIIC > cost of capital over the next decade?** Unanswerable in the usual way, because the business consumes almost no incremental capital — it consumes *incremental people*. The right question is whether it can earn a widening spread on billable hours, and the margin trail says **no, the spread is narrowing.**

### The AI Question — handled carefully, in both directions

Management has rebranded to "AI-first" with an "En(AI)bling™" framework, 600+ AI-certified employees, and 50+ agents in production. Two readings:

- **Bull:** AI is a *service line* they sell, and internal AI adoption is genuinely expanding margin (30.3% in Q1 FY27, a six-quarter high, on "cost optimization").
- **Bear:** Ksolves' economics *are* billable developer-hours. GenAI compresses exactly those. Their own margin expansion via "AI efficiencies" while headcount attrites is **evidence the deflation is real** — they are currently capturing it, but in a competitive services market that saving gets competed away to clients within a cycle or two.

**A notable internal contradiction on the Q1 FY27 call, which I flag rather than resolve.** Asked whether the slowdown was client-concentrated, the CEO said two clients reduced business *"due to internal decisions and **AI adoption**."* Asked in the very next question whether those clients were insourcing with AI, he said: *"No, the reduction is **not due to AI**... The decision was driven by geopolitical and internal reasons, including management changes and cost-cutting."* Both statements are on the same transcript, minutes apart. This does not prove anything — but on the single most thesis-critical question on the call, management's account changed within one Q&A. It goes in the credibility ledger (§2) and caps confidence in the "AI is a tailwind" framing.

### Sector Outlook & Demand Integrity

Global IT services spend is soft; Indian mid-tier IT is growing low-single-digits. Ksolves' 18.4% FY26 growth genuinely outpaced the sector. **But the demand-integrity call must be made on the newest data, not the FY26 print:**

- Q1 FY27 revenue **−3.7% QoQ — the first sequential decline in over a year**
- Management guides **"softness over the next 2–3 quarters"**
- **FY27 guidance (18–20%, given 30-Apr-2026) was NOT reaffirmed on 15-Jul-2026** — withdrawn 2½ months after issue
- **"Impact will be more visible in Q2 and Q3"** — i.e. the worst is ahead, not behind

**Unequivocal call:** This is a **genuine operational hiccup with structural undertones, not yet a structural decline.** The demand loss is client-specific (two accounts), the pipeline is reportedly intact, revenue is still +10% YoY, and the balance sheet is unimpaired. **It is not a business to avoid on demand grounds.** But it is decisively *not* the "temporary hiccup to bet on" either, because the hiccup has **no visible end-date** and the margin trail behind it is structural.

### Capacity & the Growth Ceiling (the "industry is growing" fallacy)

**Ksolves has no physical capacity ceiling — it has a demand-and-headcount ceiling, which binds the same way.**

- **Growth identity:** Revenue growth = headcount growth × realisation growth. With realisation growth ~2.7% and flat, **essentially all growth must come from adding billable people.**
- **The binding constraint is not seats or servers — it is (a) demand, which just contracted, and (b) the ability to hire, train and *bill* engineers.** Headcount ~600 (FY26) from ~420 (FY24).
- **Critical application of the v2.2 rule:** the ~₹8–10 lakh-crore global IT services TAM is **irrelevant as Ksolves' growth rate.** Ksolves grows at *its own* billable-headcount rate, which is currently constrained by having just lost two large engagements it *"faces challenges in quickly replacing."*

**Achievable growth carried into §4 (the hard input):**
- **FY27: ~0–5%** (two client ramp-downs, softness in Q2/Q3 explicitly guided, guidance withdrawn)
- **FY28 onward, if clients are replaced: ~12–15%** (headcount growth at flat realisation)
- **Long-run 10-yr sustainable: ~10–13%**

**Do not plug 18–20% into any model.** That was management's own guidance and *management themselves withdrew it.*

### 🔴 Per-Share Primacy — the gate-deciding evidence

Restated to today's 2.3712 cr share count (series verified split/bonus-adjusted in §0.3):

| Metric | FY21 | FY22 | FY23 | FY24 | FY25 | FY26 |
|---|---|---|---|---|---|---|
| **EPS (₹)** | 3.32 | 6.51 | 10.49 | **14.44** | 14.66 | **13.95** |
| **BVPS (₹)** | — | 6.75 | 9.70 | 10.12 | 9.28 | 12.23 |

**Segmented by capital-structure regime (as the framework requires):**

| Window | EPS CAGR | Reading |
|---|---|---|
| **FY21→FY26 (5 yr)** | **+33.3%** | Real, but compounds off a FY21 step-change (revenue tripled that year). Describes the *IPO-era scale-up*, a regime that has ended. |
| **FY23→FY26 (3 yr)** | **+10.0%** | The transition. |
| **FY24→FY26 (2 yr)** | **−1.7%** | ⬅️ **THE OPERATIVE NUMBER. Today's engine.** |

**Net worth vs share count:** share count has been **flat since FY22** (the FY22 change was a *bonus issue* capitalising reserves — non-dilutive; zero fresh equity has been issued). So per-share and aggregate tell the same story here. **Net-worth growth from new shares: 0%.** That is a genuine and important positive — there is no dilution problem whatsoever.

**BVPS +16% CAGR (FY22→FY26)** looks better than EPS, but is an artefact of payout timing (FY26 payout fell relative to FY25's), not of compounding. **Only ~10.3% of FY23–FY26 cumulative earnings (₹126.6 cr) were retained** — ₹13 cr of net-worth growth. This is a **distribution vehicle**, not a compounding vehicle.

### 🔴 HARD-GATE CALL — Business Quality

**FAIL — of the "NOT A COMPOUNDER" kind, not the "NOT A VIABLE BUSINESS" kind.** This distinction is consequential and I am naming it explicitly.

- **It IS a viable business:** ₹163 cr revenue, growing; ₹34 cr PAT; net cash; 90% cash conversion; no dilution; no fraud indicator; genuine client relationships; CRISIL BBB/Stable reaffirmed.
- **It is NOT a compounder:** EPS −1.7% over two years; operating margin −16 pts over five; realisation per employee flat; the only IP-like asset deliberately discontinued; growth purely headcount-linear; top-10 concentration >50% with two of them ramping down.

Per §8 Step 1, this routes to **RETIRE**, not AVOID. (Though see the value-trap guard in §8 — several elements are firing.)

---

## 2. MANAGEMENT, CAPITAL ALLOCATION & ANTI-TUNNELING — *HARD GATE*

### Controlling-Shareholder Taxonomy

| Classification | **Founder / family owner-operator** |
|---|---|
| Promoter | Ratan Kumar Srivastava (Chairman & MD, founder 2012; ex-Persistent, Birlasoft, Tech Mahindra, HSBC) + Deepali Verma (Whole-Time Director, previously CFO) |
| Holding | **58.92%** (stable at 58.94% for **12 consecutive quarters**, Jun-23 → Dec-25; 58.92% Mar-26) |
| Pledge | **NIL** — formally declared to NSE/BSE **09-Apr-2026** under Reg 31(4) SAST |

Per the taxonomy table: for a **founder/family owner-operator**, high holding is **genuine skin in the game (positive)** and zero pledge is a **genuine positive**. This is the one promoter category where these signals mean what they appear to mean. Specific risks to test for this category — *succession, RPT tunneling, key-man* — are addressed below.

**Key-man risk is real and material:** Ratan Srivastava answered essentially every substantive question on the Q1 FY27 call, including detailed client-level commentary. Concentration of institutional knowledge in the founder is high.

### Minority Shareholder Treatment & Governance

**No red flags identified.** Specifically searched and not found: excessive promoter remuneration disclosures, property rented from promoters, opaque multi-layer subsidiary structures (only two, both 100%-owned and both operationally real), auditor qualifications, board resignations, SEBI action. Auditors issued an **unmodified opinion** on Q1 FY27.

⚠️ **Verification gap, disclosed:** I did **not** obtain and read the FY25/FY26 annual-report **related-party transaction schedules** directly. The framework requires direct AR review, and third-party sources routinely omit RPTs. **This is a genuine open item** (see Verification Items) — though its verdict-changing potential is low here, because the verdict does not rest on governance.

### 💚 Capital Allocation — the strongest part of this business, and also its ceiling

**The $1 retained-earnings test, run over two windows as required:**

| Window | Retained earnings | Market value change | Verdict |
|---|---|---|---|
| **Recent (FY23–FY26)** | ₹13 cr retained (10.3% of ₹126.6 cr PAT) | Market cap fell from peak ~₹1,700 cr+ to ₹651 cr | Nominally destructive |
| **Full-cycle (incl. drawdown, FY24–FY26)** | ~₹5 cr | **−62.6% from ATH** | Nominally destructive |

**But the test is close to meaningless here and I will not pretend otherwise.** With only ~10% of earnings retained, the denominator is too small to measure. The market-value decline was driven by **multiple de-rating from euphoric levels**, not by misdeployed retained capital. Applying the $1 test mechanically would produce a false governance indictment. **Correct reading: retention is immaterial; this is a payout vehicle, and the payout policy is sound.**

### Reinvestment Runway vs. Return of Capital — the structural verdict

The framework's four-case test:

| Case | Description | Ksolves? |
|---|---|---|
| (i) | High return + long runway → **compounding machine** | ❌ No |
| (ii) | High return + no runway + **disciplined payout** → **acceptable cash cow** | ✅ **THIS ONE** |
| (iii) | High return + no runway + empire-building/idle cash → red flag | ❌ No |
| (iv) | Moderate return + long runway → accretive but unexciting | ❌ No |

**Ksolves is definitively case (ii).** Dividend payout **~79% (FY26), 107% latest, 83% three-year average.** They pay out essentially everything because a business that needs no capital *cannot* reinvest at 130% ROCE — there is nothing to buy. Growth needs people, and people are funded from revenue, not from retained capital.

**This is the correct capital-allocation decision and management deserves credit for making it** rather than hoarding cash or diworsifying. Note also the **discipline shown in abandoning the products line** rather than subsidising a sub-scale venture.

**But it is also the structural ceiling on the thesis.** A compounder reinvests earnings at high rates and snowballs geometrically. Ksolves hands the cash back. Your return is therefore **dividend yield + linear headcount growth**, which mathematically cannot produce a 5× in five years. **This one fact caps the mandate.**

### M&A / Inorganic Growth Forensics

Two acquisitions, both small and pre-scale:
1. **Kartik Solutions Pvt Ltd** (100%, FY19) — the original founding entity, a housekeeping consolidation.
2. **Ksolves LLC, USA** (100%, effective 11-Jun-2021) — zero debt on acquisition; the US onshore sales vehicle. Currently the faster-growing entity (consolidated +10% vs standalone +6.5% in Q1 FY27), so **accretive**.

**Financing discipline: exemplary.** Zero fresh equity issued since listing. The FY22 equity-capital increase was a **bonus issue capitalising reserves — non-dilutive** (correctly distinguished, per the framework's OFS-vs-fresh-issue rule). No serial acquisitions, no empire-building. **Clean.**

### 🔴 Guidance vs. Delivery — the one real management demerit

| Date | Guidance given | Outcome |
|---|---|---|
| FY25 | Growth + margin sustained | Revenue +27% ✅ but **margin fell 43%→35%** ❌ |
| FY26 (Apr-25) | Growth with margin recovery | Revenue +18.4% ✅ but **margin fell 35%→29.7%** ❌ |
| **30-Apr-2026** | **FY27: 18–20% revenue, 25–30% EBITDA margin; "demand remains intact, execution momentum strong"** | **WITHDRAWN 15-Jul-2026** ❌ |
| Q1 FY27 (15-Jul-26) | No revenue guidance; margin guidance retained | Pending |

**The pattern is unambiguous and matches the framework's diagnostic exactly:** management is **reliable on volume/revenue** and **chronically over-optimistic on price/margin.** Four data points, misses clustered entirely on the margin line.

Per the framework: *"Where the misses cluster on a variable management does not control, that is evidence for Section 1's moat conclusion, not merely a forecasting demerit."* **Margin is precisely the variable they do not control** — because they have no pricing power. **This corroborates the §1 moat verdict independently.**

The **2½-month guidance withdrawal** is the sharpest single credibility event. Reaffirming "demand remains intact" on 30 April and withdrawing on 15 July implies either poor visibility into their own top-10 accounts, or over-promising. Neither is disqualifying; both cap conviction.

### 💚 HARD-GATE CALL — Governance: **PASS**

Honest, aligned, founder-operated, unpledged, non-dilutive, disciplined on payout, no tunneling indicators, no regulatory shadow. **This gate is genuinely clean and should not be muddied by the business-quality failure.** The demerits are competence-of-forecasting, not integrity.

---

## 3. FORENSIC CASH FLOW & OPERATIONAL RISKS — *HARD GATE*

### Accounting Profit vs. Cash Reality

| | FY21 | FY22 | FY23 | FY24 | FY25 | FY26 |
|---|---|---|---|---|---|---|
| **CFO/OP %** | 40% | 64% | 77% | 90% | 95% | 90% |
| **CFO (₹cr)** | 4 | 10 | 20 | 33 | 34 | 31 |
| **FCF (₹cr)** | 4 | 9 | 20 | 31 | 27 | 29 |
| **PAT (₹cr)** | 8 | 15 | 25 | 34 | 34 | 33 |
| **Debtor days** | 53 | 72 | 71 | **54** | 56 | **69** |

**Cumulative FY22–FY26: CFO ₹128 cr vs PAT ₹141 cr = 91% conversion.** Over a five-year window that is **good**, and materially better than the single-year noise suggests.

**Independent flags examined and adjudicated:**
- Third-party **accrual ratio 0.42 (FY25) and 0.24 (FY26)** — FCF meaningfully below statutory profit both years.
- **Debtor days 54 → 69** in one year; **cash fell to ₹7.08 cr** at one point (recovered to ₹17 cr by 30-Jun-26).

**My adjudication: working-capital drift, NOT a working-capital value trap.** The distinction matters and the framework demands it be made explicitly.

- The classic micro-cap trap is **inventory-led or retention-money-led**, with cash structurally trapped in an EPC/project balance sheet. **Ksolves has zero inventory, zero retention money, zero unbilled-revenue construct.**
- The drag is **debtor-led** — a collections/DSO issue on real receivables from real enterprise clients, plus modest office capex.
- 15 debtor-days on ₹163 cr revenue ≈ **₹6.7 cr** of cash — which fully explains the FCF-vs-PAT gap without any accounting suspicion.
- Balance sheet is **net cash ₹17 cr** against borrowings of ₹6 cr.

**However**, the direction is wrong, it coincides exactly with clients cutting spend, and stretched receivables from clients who are ramping down is precisely how a services firm's cash quality deteriorates. **This earns a hard, pre-committed monitoring trigger, not a gate failure.**

### 🔴 Earnings-Quality Direction Check — THIS IS THE MOST IMPORTANT FINDING IN §3

The framework requires establishing whether profit growth came from **operating expansion** or from a **declining cost line**. Q1 FY27:

| Metric | Q1 FY26 | Q1 FY27 | Change |
|---|---|---|---|
| Revenue (consol) | ₹37.67 cr | ₹41.44 cr | **+10.0% YoY, −3.7% QoQ** |
| EBITDA margin | 26.4% | **30.3%** | **+389 bps** |
| PAT | ₹6.43 cr | ₹9.21 cr | **+43.3%** |
| PAT margin | 17.1% | 22.2% | +510 bps |

**Decomposition: the +43.3% PAT growth is overwhelmingly a MARGIN event, not a volume event.** Revenue fell sequentially. Margin did the work.

**And where did the margin come from?** Management's own words: *"cost optimization initiatives"*, plus — asked directly whether there had been layoffs from AI efficiencies — the CEO: *"We are not actively stopping people from leaving unless they have exceptional qualities."* **That is attrition-led cost reduction.** They are letting the workforce shrink and capturing the saving.

**Framework verdict: this is a DECLINING COST LINE, not an earnings engine.** Furthermore:
- The 30.3% EBITDA margin is a **six-quarter high**
- Management's *own* FY27 margin guidance ceiling is **30%** — i.e. **they are already at the top of their guided band**
- The cost line is therefore at or near a **cycle floor with no room left**

Per the framework: *"A profit ramp driven by a cost line that is now at a cycle floor is not an earnings engine — it is a spent tailwind, and it will reverse."* **Named: SPENT TAILWIND.**

This also fires the §5 exit-discipline reason 2(a) leading indicator: *"a cost/provision line at a cycle floor with no room left."*

### Top Structural Risks (quantified where possible)

**1. 🔴 Client concentration — the existential one.** Top 10 > 50% of revenue; **two have already ramped down**, with management stating impact is *"more visible in Q2 and Q3"* and that they *"face challenges in quickly replacing"* the lost revenue.
- *Sensitivity:* if the two clients represented ~10% of revenue, that is **~₹16 cr revenue**, ~₹4.8 cr EBITDA at 30% margin, **~₹3.5 cr PAT ≈ ₹1.48 EPS ≈ 9.5% of TTM EPS.** If they represented 15%, **~₹5.2 EPS impact, ~14%.**

**2. 🔴 Geographic concentration.** 82% overseas, **63% North America**. US enterprise tech-spend cycles and, per management, "geopolitical" factors transmit directly. No natural hedge.

**3. 🟠 AI disruption to the billing model.** Unquantifiable but structural. Ksolves sells hours; AI deflates hours. Currently margin-accretive (they capture the saving); the medium-term risk is competitive transfer of that saving to clients. Management's account of whether client AI adoption caused the ramp-downs was **internally contradictory on the same call** (§1).

**4. 🟠 Attrition / key-man.** CRISIL names attrition as a rating constraint. Ksolves is now *relying* on attrition for margin — a strategy that works until the wrong people leave. Founder-dependence is high.

### The Imperfect-to-Perfect Path — ⚠️ THE FIX IS BEHIND, NOT AHEAD

The framework: *"The imperfect-to-perfect setup requires the fix to be AHEAD of you."*

**Here the margin repair has already largely happened.** EBITDA margin has gone 25.6% (Q4 FY25) → 29.3% (Q4 FY26) → **30.3% (Q1 FY27)**, at the top of management's own 25–30% guided band. The "strategic investment phase" that depressed FY26 is being annualised out **now**, and the market has had two quarters to see it.

Meanwhile the **revenue** problem is entirely ahead: softness guided for 2–3 quarters, worst in Q2/Q3.

**So the setup is inverted:** you are being offered the position **after** the margin repair and **before** the revenue damage. That is the opposite of the imperfect-to-perfect setup, not a version of it.

### 💚 HARD-GATE CALL — Cash Flow: **PASS, with an amber watch**

91% five-year cumulative conversion, net cash, no trap structure. **But** debtor days deteriorating into a client-loss cycle, and the *quality* of current earnings growth is cost-line-derived, not operating.

---

## 4. VALUATION — REVERSE & FORWARD DCF *(LENS, NOT A GATE)*

**Baseline metric.** Ksolves is **not** in hyper-growth (revenue declining sequentially), so standard FCF/Owners' Earnings is appropriate. Maintenance capex is trivial (fixed assets ₹6 cr). **Owners' Earnings base: ₹31 cr** (FY26 FCF ₹29.2 cr; TTM PAT ₹37.1 cr; ₹31 cr is a deliberately conservative midpoint — sensitivity shown below).

### Discount-Rate Policy & Selection

Base personal hurdle 10–12%; 15% reserved for businesses that **genuinely earn it on their own merits.**

**What argues for 15%:** weak and demonstrably **narrowing moat** (OPM −16 pts); **heavy customer concentration** (top-10 >50%, two ramping down); **heavy geographic concentration** (63% NA); margin guidance repeatedly missed then withdrawn; unproven ability to replace lost revenue; small absolute scale (CRISIL BBB).

**What argues for 10–12%:** net cash, zero debt, zero dilution history, ~90% cash conversion, founder-owner with nil pledge, no regulatory shadow, capital-light and therefore genuinely low fixed-obligation risk.

**Selection: 14%** — an intermediate rate, justified from the named characteristics above. This is **not** a micro-cap reflex. It sits above the base band because concentration + proven margin erosion + withdrawn guidance are real structural risks; it sits below 15% because the balance sheet is genuinely pristine and there is no leverage or dilution risk. **All three mandated rates shown for comparability.**

### 4A. Reverse DCF — the primary lens

**Question: what 10-year growth does ₹274.45 require?** (EV ₹634 cr, OE base ₹31 cr, 5% terminal)

| Discount rate | **Implied 10-yr growth** | vs. **achievable ~10–13%** (§1 cap) |
|---|---|---|
| 10% | **4.7%** | Comfortably beatable — large cushion |
| 12% | **9.3%** | Modest cushion |
| **14% (selected)** | **13.2%** | **≈ at the top of achievable — no cushion** |
| 15% | **15.0%** | Above achievable — no cushion |

**Sensitivity to the owners'-earnings base @12%:**

| OE base | ₹27 cr | ₹29 cr | ₹31 cr | ₹34 cr | ₹37 cr |
|---|---|---|---|---|---|
| Implied growth | 11.1% | 10.2% | 9.3% | 8.0% | 6.8% |

**Reading it off.** At my selected 14%, the market requires **13.2%** — which is **at the ceiling of what this business can achieve** (§1: ~12–15% *if* it replaces the lost clients, ~0–5% in FY27). **The re-rating cushion is effectively nil.** You would be relying entirely on the earnings engine, with full downside on a stumble — and the stumble has already been announced.

**⚠️ Asymmetry-applicability test (mandatory before invoking leniency).** The framework's false-reject warning — *"don't kill an A+ business on a high implied-growth number"* — protects businesses with **expanding returns and an undiscovered runway.**

**It does not apply here, and I am stating that explicitly so the clause cannot be used as a universal excuse:**

| Condition for the asymmetry clause | Ksolves |
|---|---|
| Expanding returns | ❌ OPM 45% → 29% |
| Undiscovered register | ❌ 500× shareholder growth already happened; FIIs came and left |
| Positive per-share record | ❌ EPS −1.7% over 2 yrs |

**All three fail. The leniency clause is unavailable.**

### 4B. Forward DCF — intrinsic-value RANGE (sanity check only)

| Scenario | 10-yr growth | @10% | @12% | **@14%** | @15% |
|---|---|---|---|---|---|
| **Bear** (client losses persist, not replaced) | 4% | ₹261 | ₹190 | ~₹160 | ₹136 |
| **Base** (2–3 soft qtrs, then low-teens) | 10% | ₹412 | ₹289 | **₹222** | ₹198 |
| **Bull** (clients replaced, 18% re-established) | 16% | ₹651 | ₹445 | ~₹360 | ₹294 |

**At the selected 14%: base intrinsic value ≈ ₹222 vs price ₹274.45 → the stock trades at a ~19% PREMIUM to base-case fair value.**

**🔴 Model-fragility disclosure (required).** The base case @12% derives **58% of total value from the terminal value** — this model is terminal-heavy and structurally cannot see the AI question that dominates the terminal period. **Do not treat any single figure here as a target price.** The **most robust anchor is not the DCF at all — it is the §7 total-return table combined with the forward P/E path in §5**, both of which work off near-term observable earnings rather than a decade of guessed cash flows.

### 🔴 Double-Counting Flag & Rate-Stability Disclosure (both required)

**Am I double-counting risk?** I use 14% (above the 10–12% base) **and** I note the implied growth has no cushion. Per the framework, I must state this plainly: **yes, there is a partial double-count, and I must re-check at 10–12%.**

**Re-check at 10–12%:** At 10%, implied growth is only **4.7%** and base IV is **₹412** — the stock would look *cheap* with a 50% margin of safety. At 12%, implied 9.3% and IV ₹289 — roughly **fair value**.

**🔴 THE VERDICT IS RATE-DEPENDENT AND I AM DISCLOSING IT AS SUCH:**

| Rate | Implied g | Base IV | vs price | Valuation read |
|---|---|---|---|---|
| 10% | 4.7% | ₹412 | **+50%** | Cheap |
| 12% | 9.3% | ₹289 | +5% | Fair |
| **14%** | **13.2%** | **₹222** | **−19%** | **Expensive** |
| 15% | 15.0% | ₹198 | −28% | Expensive |

**Which do I stand behind, and does it matter?** I stand behind **14%**, justified from named characteristics. But here is the critical point that resolves the whole issue:

> **The verdict does NOT depend on this rate.** Even at the most generous 10% — where the stock looks 50% cheap — the verdict is **still RETIRE**, because the mandate fails on the **return ceiling (§7: bull 2.5×, base 1.34×)** and on **spent discovery (§0.1)**, and business quality fails on **per-share compounding**. Those are **not valuation findings and no discount rate can cure them.**

**This is the framework working exactly as designed: valuation is a lens, not a gate.** The lens is genuinely ambiguous here. The gates are not.

---

## 5. RE-RATING, OPERATING LEVERAGE & CATALYST

### The Valuation Trap — which risk dominates?

**Earnings contraction dominates, not multiple contraction.** At 17.5× TTM the multiple has already de-rated hard (from ~50×+ at the Jan-2024 peak) and has limited further to fall toward an IT mid-tier mean of ~15–20×. But the **earnings base is the thing at risk** — two clients gone, softness guided for 2–3 quarters, margin already at its guided ceiling.

*Structural downside in rupees:* on the Bear case (EPS ₹12.54 FY27, 12× exit) → **~₹150, i.e. −45%.** That is the honest floor if the client losses prove permanent.

### 🔴 Optical Illusion — and the REVERSE (value-trap) check

**Forward P/E path from ₹274.45 (TTM EPS ₹15.65 = 17.5×):**

| FY27 scenario | Revenue | Margin | PAT | EPS | **Forward P/E** |
|---|---|---|---|---|---|
| **Bear** (rev −6%) | ₹152.9 cr | 27% | ₹29.7 cr | ₹12.54 | **21.9× ⬆️** |
| **Base** (rev +2%) | ₹166.0 cr | 29% | ₹34.7 cr | ₹14.61 | **18.8× ⬆️** |
| **Bull** (rev +10%) | ₹179.0 cr | 30% | ₹38.7 cr | ₹16.30 | 16.8× ⬇️ |

**🔴 Read this carefully — the forward P/E goes UP, not down, in two of three cases.** There is **no optical illusion and no stored operating leverage.** This is the framework's **reverse check firing: optically cheap on TTM, but sitting on flattered earnings that are set to mean-revert.**

**Naming the cycle-extreme input, as required:** the extreme is the **cost line** — EBITDA margin at **30.3%, a six-quarter high, at the very top of management's own 25–30% guided band, achieved via attrition and cost optimisation while revenue fell.** Re-run across the range from that extreme to a normalised ~27% mid-band and the forward P/E rises to ~22×.

**A low multiple on unsustainable earnings is not a discount — it is the market correctly pricing earnings it does not believe.**

### 🔴 Operating-Leverage Inflection (the RJ setup) — STRUCTURALLY ABSENT

Running the six-step diagnostic honestly:

1. **Cost structure & contribution margin.** Employee cost is ~55–60% of revenue and is **variable, not fixed** — headcount scales with billable work. There is no meaningful fixed-cost base to absorb. **Contribution-margin economics do not apply.**
2. **Breakeven position.** ⛔ **STOP CONDITION HIT.** The framework: *"If the business is already at or above its own historical PEAK profitability, the setup is absent — say so and stop."* **EBITDA margin at 30.3% is a six-quarter high and at the top of guided range.** The diagnostic looks for *depressed-and-about-to-inflect*; Ksolves is *strong-and-about-to-normalise.*
3. **Why margins are depressed — temporary or structural?** ⚠️ **Margins are not currently depressed at all.** The *five-year* compression (45%→29%) is **structural** (no plant, no commissioning, no CWIP — fixed assets are ₹6 cr; it is competitive/wage-driven realisation loss). There is no capex explanation available because there is no capex.
4. **Utilisation runway.** Not applicable — no installed asset base. And the framework's funding-side check fires negatively: **the input (billable demand) is now shrinking faster than the output** — that is a constraint forming, not headroom.
5. **Quantify the non-linearity.** **There is none.** Ksolves cannot 2× revenue without ~2×-ing engineers. Growth is arithmetically **linear**.
6. **Trigger + guardrails.** Fails the final test outright: *"leverage that needs proportional fresh capital is not true operating leverage"* — here it needs proportional fresh **people**, which is the same thing economically.

**Verdict: the RJ setup is structurally absent from this business model.** Stating this plainly rather than forcing the diagnostic, as the framework instructs.

### 🔴 Spent-Catalyst Inventory

| Catalyst | Status | Evidence |
|---|---|---|
| Margin/profitability normalisation | **🔴 SPENT** | 25.6% (Q4FY25) → 30.3% (Q1FY27), at the **top of guided 25–30%**. The repair is done and visible. |
| Multiple re-rating off a distressed base | **🔴 SPENT — AND REVERSED** | ATH ₹733.83 (Jan-24) → ₹274.45. The re-rating ran fully and round-tripped. |
| Capacity commissioning / order-book conversion | **⛔ N/A** | No capacity, no order book. Services firm. |
| Value unlock (demerger, subsidiary listing, stake sale) | **⛔ N/A** | Two 100% operating subsidiaries; nothing to unlock. |
| Index inclusion | **🔴 SPECULATIVE→DEAD** | ₹651 cr and *falling*; moving away from index thresholds, not toward them. |
| Institutional entry / sell-side initiation | **🔴 SPENT — AND REVERSED** | FII 1.87% (Mar-24) → **0.08%** (Mar-26). Zero MF schemes. Zero broker coverage. Institutions **came and left**. |
| Debt payoff / deleveraging | **⛔ N/A** | Already net cash. |
| Products→scalable IP transition | **🔴 ABANDONED** | *"We are focusing solely on services and plan to be a completely service-based company."* |
| **New client wins replacing lost accounts** | **🟡 LIVE — the only one** | Pipeline described as strong; two senior US/Canada sales hires (Eric Averitt, Najib Saiyed). |

**Seven of nine catalysts are SPENT, REVERSED, ABANDONED, or N/A. Exactly one is live.** Per the framework: *"A name whose catalysts are predominantly SPENT is structurally different from one whose catalysts are LIVE, even at identical valuations. The verdict must reflect this."*

**And the one live catalyst is defensive, not offensive** — replacing lost revenue merely gets you back to flat. It is not a discovery catalyst; it is a repair catalyst. Management themselves called it hard: *"challenges in quickly replacing the revenue."*

### Catalyst Credibility & Dead-Money Diagnosis

**Is the sole live catalyst credible and time-bound?** Partly. New sales leadership is a real, named action within management's control. But enterprise sales cycles run 6–12 months, management guided **2–3 quarters of softness** with the impact *worsening* in Q2/Q3, and they declined to quantify it. **Expected timeline: no visible revenue inflection before H2 FY27 at the earliest, more realistically FY28.**

**🔴 Two-cause dead-money split — naming which applies (mandatory):**

- **(a) Obscurity** — a good cheap business nobody looks at; mispricing real and will close.
- **(b) Correct pricing** — fully discovered, fairly valued; no mispricing left to close.

**This is decisively (b).** The evidence: 59,268 shareholders (not 120); a completed 500× retail discovery cycle; FIIs who entered *and exited*; a −62.6% de-rating from ATH; and a still-elevated **22× P/B**. The market has looked at Ksolves in detail, priced it, and re-priced it downward as margins compressed and growth slowed.

**Per the framework: (a) is a reason to wait; (b) is a reason to leave.**

**Time-cost:** even the Base case delivers **~10.0% total return p.a. over five years (1.34× MoM)**. That is not a mispricing waiting to close — it is roughly a fair return for a fairly-priced small-cap, below the mandate hurdle.

---

## 6. THE MULTIBAGGER TRAITS SCANNER — EXPLICITLY SCORED

### Peter Lynch — **1.5 / 5**

| Test | Result |
|---|---|
| Dull/boring/ignored industry | ✅ PASS — offshore IT services is unglamorous |
| Low institutional ownership | ⚠️ **HALF** — 0.09% combined is low, but it is *vacated*, not virgin. Lynch wanted "not yet found," not "found and rejected." |
| Insider buying or sensible buybacks | ❌ FAIL — promoter stake **static at 58.94% for 12 quarters**. No insider buying despite a 62% drawdown. **Notable: the founder has not bought a single share into a −62% decline.** |
| Inventories growing slower than sales | ⛔ N/A — no inventory. *(Receivables are growing faster than sales: debtor days 54→69. Analogous test FAILS.)* |
| Hidden-asset play | ❌ FAIL — net cash ₹17 cr = **2.6% of market cap**. Real but far below the ~10% thesis-changing threshold. |

### Vijay Kedia — SMILE: **1 clear pass of 4**

- **S (Small in size)** — ⚠️ **HALF PASS.** ₹651 cr = **0.11–0.13× of the ~₹5–6k cr institutional threshold** — i.e. it would need to be **~8–9× larger** to trigger institutional re-rating. Ample headroom *arithmetically*. **But the framework's liquidity sub-test fails in the worst way:** average traded volume ~29,000 shares/day (~₹0.8 cr); Business Standard recorded a day with **639 shares and ₹0.02 cr traded value.** *And*: the reason liquidity is thin is **not** that institutions haven't arrived — it is that **they left**. Per the framework's own note, that is a **fail, not a pass.**
- **M (Medium in experience)** — ✅ **PASS.** Founded 2012; founder has ~20 years' industry experience; company has traded through the 2022–24 IT downcycle, the SME→main-board transition, and is now navigating a client-loss cycle without balance-sheet stress. Genuinely battle-tested.
- **L (Large in aspiration)** — ❌ **FAIL.** The framework: *"Check the direction of guidance: guidance being lowered is evidence against aspiration, whatever the commentary says."* **Guidance was not lowered — it was WITHDRAWN**, 2½ months after being issued. Simultaneously, management **narrowed** scope (exiting products entirely). Narrowing + withdrawing is the opposite of large aspiration.
- **E (Extra-large market potential)** — ❌ **FAIL on the fish, not the pond.** The pond is vast (global IT services). **But test the fish, as the framework demands:** at management's own *pre-withdrawal* best-case 18–20%, revenue compounds to only **~5–6× over a decade**; at realistic 10–13%, **~2.6–3.4×**. And per-share earnings have gone **backwards** for two years. **A vast TAM is irrelevant when the company's own arithmetic caps it at ~3×.**

### Buffett & Munger — **0 of 3 economic tests**

| Test | Result |
|---|---|
| Undeniable pricing power | ❌ **FAIL** — the single clearest fail in this analysis. **OPM 45%→29%. Revenue/employee flat at ~2.7% CAGR.** A firm with pricing power does not surrender 16 margin points while growing. |
| Sustained ROE/ROCE >20% *without* heavy leverage | ⚠️ **TECHNICAL PASS, ECONOMICALLY MEANINGLESS.** ROE 132%, ROCE 127%, **leverage multiple ~1.2× (essentially none)** — so it is not a leverage illusion. **But** it is a *denominator* illusion: near-zero capital employed. It signals "capital-light," not "durable advantage." **Scored as FAIL on the spirit of the test.** |
| Economic engine driven by high-quality owner earnings, not a falling cost line | ❌ **FAIL** — §3 established that current profit growth is **attrition-and-cost-optimisation-driven while revenue declines sequentially.** This is the falling-cost-line case the test is designed to catch. |

### 🔴 **SCANNER SCORE: Lynch 1.5/5 · SMILE 1 clear pass of 4 · Buffett-Munger 0 of 3**

### Micro-to-Mid-Cap Migration Roadmap

Applicable (₹651 cr = genuine micro-cap). Required milestones: (1) replace the two lost accounts and restore sequential revenue growth; (2) hold ~30% margin *while* growing — i.e. prove the margin gain is structural, not attrition-borrowed; (3) reduce top-10 concentration below ~40%; (4) restore per-share EPS growth; (5) re-attract at least one institutional holder.

**What could permanently halt it:** AI-driven deflation of billable-hour pricing (the structural risk); founder key-man event; concentration shock if a third large client leaves.

**Honest assessment:** to reach the ~₹5–6k cr institutional threshold requires **~8–9× the current market cap**. On the base case (~1.34× in five years), that is **not reachable this decade.**

---

## 7. THE "NAPKIN MATH" CHECK

### Bear / Base / Bull — 5-Year Total Return (from ₹274.45, TTM EPS ₹15.65)

| Case | Driver | EPS CAGR | FY31 EPS | Exit P/E | Price | **MoM** | Price CAGR | **Total (incl. 4.0% div)** |
|---|---|---|---|---|---|---|---|---|
| **Bear** | Client losses permanent; margin normalises to 27% | −2% | ₹14.15 | 12× | ₹170 | **0.62×** | −9.2% | **−5.2%** |
| **Base** | Softness 2–3 qtrs, clients replaced, ~8% EPS growth | +8% | ₹23.00 | 16× | ₹368 | **1.34×** | +6.0% | **+10.0%** |
| **Bull** | Full replacement + AI services scale, 30% margin holds | +15% | ₹31.48 | 22× | ₹693 | **2.52×** | +20.3% | **+24.3%** |

### 🔴 **PLAUSIBLE RETURN CEILING: ~2.5× over five years in the BULL case; ~1.34× in the base case.**

**This single line decides the mandate.** A mandate targeting **5×+ over five years** cannot be served by an asset whose *best realistic outcome* is 2.5× — and that bull case requires client replacement, margin retention at a six-quarter high, **and** multiple expansion from 17.5× to 22× on a business whose institutions have left. Three things must go right for 2.5×.

**Note also: dividend yield contributes ~4 points of the ~10% base return.** Nearly **40% of the base-case return is the dividend.** That is the return profile of a **bond substitute with equity risk**, not a growth compounder.

### The Simplicity Trap — in both directions

The thesis is **simple**: *"Margins recovered; if they replace two lost clients and grow low-teens, you get ~10%/yr plus a 4% dividend."* No 10-tab model needed. ✅

**But the framework warns simplicity is not virtue:** *"a two-variable thesis can be perfectly honest and still describe a bond substitute."* **That is exactly what this is.** The simplicity here is not the elegant simplicity of a compounder — it is the simplicity of an asset with no compounding engine to model.

### 🔴 The 10-Year-Old Test

> *"There's a small Indian company that rents out computer programmers to businesses in America. It's run honestly by the man who started it, it has no debt, and it gives almost all its profit back to shareholders every year as a dividend. But two of its biggest customers just decided to use it less, and the company says the next six to nine months will be slow. It makes money the same way it did three years ago — not more. It used to be a stock market darling and has since fallen by more than half, and the big investment funds that once owned it have all sold. To grow, it has to keep hiring more programmers, and computers are getting better at writing programs themselves."*

**Per the framework's instruction: the plain-language version reads as the bear case. That is itself the finding.**

---

## 8. ULTIMATE VERDICT & ACTIONABLE ALLOCATION MATRIX

### Step 0 — Mandate verdict carried forward

**FAIL.** Not on size (₹651 cr is squarely in-band) but on the two things size is a proxy for:
- **Return ceiling:** bull 2.5×, base 1.34× vs a 5×+ mandate. **Structural, arithmetic, incurable by price.**
- **Spent discovery:** the re-rating leg ran fully (120 → 62,190 shareholders; ATH ₹733.83) and reversed (−62.6%; FII 1.87% → 0.08%). **Magnitude of breach: total — this is a completed round-trip, not a pending discovery.**

### Step 1 — Hard gates

| Gate | Verdict | Basis |
|---|---|---|
| **Business quality** | 🔴 **FAIL — "not a compounder"** | EPS −1.7% (FY24→FY26); OPM 45%→29%; rev/employee flat; only IP asset abandoned; top-10 >50% with two ramping down |
| **Governance & forensic integrity** | 💚 **PASS** | Founder-operator 58.92%, nil pledge (declared 09-Apr-26), zero dilution ever, disciplined ~85% payout, no RPT/regulatory/auditor flags |
| **Cash-backed earnings** | 💚 **PASS (amber watch)** | 91% cumulative 5-yr CFO/PAT, net cash ₹17cr, no trap structure — but debtor days 54→69 and earnings growth is cost-line-derived |

**Naming the failure type explicitly, as the framework demands:** this is **"NOT A COMPOUNDER," not "NOT A VIABLE BUSINESS."** Ksolves is profitable, cash-generative, debt-free, honestly run, and still growing revenue year-on-year. It has no fraud, no dilution, no structural demand collapse. **It simply does not compound per share.** Per Step 1, that routes to **RETIRE**, not AVOID.

### Step 2 — Discount rate

**14%**, justified from named business characteristics (narrowing moat, top-10 >50%, 63% NA concentration, withdrawn guidance, repeated margin misses), moderated below 15% by a pristine balance sheet and zero dilution history. **Verdict is NOT stable across the rate range on the valuation axis** (cheap at 10%, fair at 12%, ~19% premium at 14%) — **fully disclosed.** There is a **partial double-count** at 14%, and I have re-checked at 10–12%. **The verdict is nonetheless stable across ALL rates**, because it is driven by the mandate and per-share gates, not by valuation.

### Step 3 — Price discipline

Base IV range **₹190–₹289** (12–15% band), **₹222 at the selected 14%**. Price ₹274.45. **No margin of safety at the selected rate; ~5% discount at best (12%).** A Graham-style 30% MoS would require **~₹155–₹200**.

### Step 4 — 🔴 VERDICT COHERENCE CHECK (mandatory)

| Check | Answer | Permitted actions |
|---|---|---|
| Did either hard gate fail as "not a viable business"? | **No** | — |
| Did business quality fail as "not a compounder" only? | **YES** | **RETIRE or HOLD — never Buy** |
| Did the mandate screen fail on quality/governance? | Governance no; **quality yes (partially)** | Satellite lane compromised |
| Did the mandate fail ONLY on growth-ceiling/size, gates clean, per-share compounding real? | **NO — per-share compounding is NOT real (EPS −1.7%)** | **Satellite lane CLOSED** |
| Calling OWN — Quality Compounder at fair value? | No — not calling OWN at all | Coherent |
| Is portfolio-fit NO for the core sleeve? | **YES** | Must pair with RETIRE / OWN / TRIM / EXIT — **pairing with RETIRE** ✅ |
| Are catalysts predominantly SPENT? | **YES — 7 of 9** | Buy would require explicit justification; **not calling Buy** ✅ |
| Does the verdict flip with the discount rate? | **Valuation flips; VERDICT does not** | **Disclosed** ✅ |
| Is the recommendation influenced by cost basis / unrealised P&L? | **No position held** | N/A — analysed as open-from-zero ✅ |

**No row violated. Verdict is coherent.**

### Satellite (OWN) Gate — tested and CLOSED

| # | Condition | Result |
|---|---|---|
| 1 | Both hard gates pass cleanly | ❌ Business quality fails |
| 2 | **Real per-share compounding in current regime** | ❌ **EPS FY24 ₹14.44 → FY26 ₹13.95 = −1.7%** |
| 3 | Fails core *only* on ceiling/size/discovery | ❌ Also fails on quality and per-share |
| 4 | Genuine ≥25–30% discount | ❌ ~19% *premium* at 14%; passes only at a 10% rate not justifiable here |
| 5 | Base total return ≥13–15%, bear survivable | ❌ **Base 10.0%; bear −5.2%** |
| 6 | Beats the lazy alternative (index) | ❌ 10% base with single-client shock risk |

**0 of 6 conditions met. The satellite lane is closed at any price currently on offer.**

**🔴 Value-trap guard — noted and applied.** Three of the guard's named symptoms are present: **eroding moat** (OPM −16 pts), **deteriorating cash conversion** (accrual ratio 0.42→0.24, debtor days 54→69), and **a spent tailwind masquerading as an earnings base** (attrition-led margin at a cycle high while revenue falls). Under the guard, a discount driven by these is **AVOID, not OWN.**

**However, I stop short of AVOID, for a specific and honest reason: the stock is not actually cheap.** At 17.5× TTM (rising to ~19–22× forward on normalised margin) and **22× book**, this is not a value trap — a value trap requires the appearance of cheapness. Ksolves is **fairly-to-fully priced for what it is.** The correct verdict is therefore the mandate verdict, not the fraud/decay verdict.

---

## ⚖️ THE FINAL VERDICT

### 1. Tactical Action: **🔴 RETIRE / PASS — DO NOT BUY**

Since no position is held, the operative instruction is **PASS**. This is a **mandate exit, not a quality indictment.** There is **no thesis break and no urgency** — it is a sound, honestly-run, cash-generative small-cap that simply cannot do the job this portfolio exists to do.

**Explicitly NOT the following, and why:**
- ❌ **Not AVOID** — no structural decline, no governance failure, no fraud, no dilution, no working-capital trap. Labelling it AVOID would be the exact conflation the framework warns against.
- ❌ **Not WAIT/WATCH** — Watch is for names where gates pass, mandate passes, and only price is the obstacle. Here the **mandate fails structurally** and per-share compounding fails. Waiting for a better price does not fix a 2.5× ceiling.
- ❌ **Not HOLD** — invalid where the mandate screen fails. (And no position is held.)
- ❌ **Not OWN — Quality Compounder** — the satellite gate fails 0 of 6, most decisively on per-share compounding and on there being **no discount at all**.

### 2. Discount rate: **14%**, justified from narrowing moat + concentration + withdrawn guidance, moderated by a pristine balance sheet. The call **partially double-counts** risk at this rate; re-checked at 10–12%, where valuation looks cheap-to-fair. **The verdict is stable across the entire 10–15% range** because it rests on the mandate and per-share gates, not on the DCF.

### 3. Intrinsic-value RANGE: **₹190 – ₹289** (base case, 12–15%); **₹222 at 14%.** Price ₹274.45 = **~19% premium to base IV at the selected rate.** Margin of safety required for a *different* mandate to buy: **~₹155–₹200.**

### 4. Re-rating catalyst & discovery runway: **🔴 THE RUNWAY HAS ALREADY BEEN RUN.**

Stating this explicitly as the framework requires: Ksolves completed its discovery cycle between 2021 and 2024 (120 → 46,302 shareholders; ATH ₹733.83; FII peak 1.87%) and has since **round-tripped** it (−62.6%; FII 0.08%; zero MF schemes; zero sell-side coverage). **Seven of nine catalysts are spent, reversed, abandoned or N/A.** The single live catalyst — replacing two lost clients — is **defensive repair, not discovery**, and management themselves flagged difficulty executing it.

### 5. Portfolio fit: **🔴 NO (core GARP sleeve) · 🔴 NO (satellite sleeve)**

- **Core sleeve: NO.** Return ceiling ~2.5× bull / 1.34× base vs a 5×+ mandate. Discovery spent. Per-share compounding negative. Catalysts spent.
- **Satellite sleeve: NO.** Fails all six OWN conditions, decisively on per-share compounding (condition 2) and on the absence of any discount (condition 4). **The discount is the entire difference between OWN and pass — and there is no discount.**
- **Where it WOULD suit:** a **dividend-income or small-cap-quality-yield sleeve** run by a different investor — 4% yield, net cash, no dilution, honest management, ~10% base total return with a survivable-but-real −5% bear. That is a legitimate asset for a ~10–12% hurdle. **It is not an asset for a 5×-in-5-years hurdle.** This keeps the judgement about *fit*, not about *quality*.

### 6. Conviction Rating: **N/A** *(reserved for Buy calls only)*

**Calibration counterfactual, as permitted:** *Had this been forced to a Buy, it would cap at **2–3/10** — gated by the weakest hard-gate pillar (per-share compounding, which is outright negative), compounded by a spent catalyst inventory and zero margin of safety. Per the rubric, 0–2 is "inconsistent with a Buy" and 3–4 is "probably should be Watch or Retire." That the counterfactual lands there confirms the RETIRE call rather than contradicting it.*

---

## 📋 EXIT & SELL DISCIPLINE

**No position held → no exit sequencing required.** For completeness, the reference bands and the triggers that would force a re-underwrite:

### Reference price bands (NOT an accumulation plan — no Buy is issued)

| Band | Level | Meaning |
|---|---|---|
| Genuine value for a **different** (income/value) mandate | **< ₹200** | ~30% MoS to base IV at 14% |
| Fair value zone | **₹222 – ₹289** | Current price ₹274.45 sits **inside** this — nothing to do |
| Bear-case floor if client losses prove permanent | **~₹150–₹170** | −45% from here |

### 🔍 What would force a full re-underwrite (upgrade watch)

The verdict is a **mandate** verdict, so only a change to the *mandate arithmetic* can overturn it. Specifically, **all** of the following would need to appear together:

1. **Two consecutive quarters of sequential revenue GROWTH** with the two lost accounts demonstrably replaced (not just "pipeline is strong")
2. **EBITDA margin held ≥28% WHILE revenue grows** — proving the margin gain is structural, not attrition-borrowed
3. **EPS exceeding the FY24 peak of ₹14.44 on a full-year basis** — i.e. per-share compounding actually restored after four flat years
4. **Top-10 client concentration falling below ~40%**
5. **At least one institutional holder (MF or FII >1%) re-entering** — evidence the discovery leg has some life left

**Items 3 and 5 are the load-bearing ones.** Without restored per-share compounding and some evidence of a live re-rating engine, a better price alone does not make this a mandate fit.

### 🚨 What would harden RETIRE → AVOID

- A **third** large client ramping down, or top-10 concentration rising
- EBITDA margin **below 25%** for two consecutive quarters (guided floor breached)
- **Debtor days above 85**, or cumulative CFO/PAT below 70% for two quarters (the amber watch turning red)
- Explicit management acknowledgement that **client AI insourcing** is displacing billable work (would convert the structural overhang into confirmed structural decline)
- Any **promoter pledge appearing**, stake falling below ~55%, or an auditor qualification/resignation
- Revenue declining year-on-year for two consecutive quarters

---

## 📌 VERIFICATION ITEMS OUTSTANDING (rank-ordered)

| # | Item | How to resolve | Verdict impact |
|---|---|---|---|
| **1** | **🔴 The two ramped-down clients' actual % of revenue.** Not disclosed. My ~10–15% estimate drives the entire Bear case. | Q2 FY27 result (Oct-2026) — the first quarter to fully reflect it; press management on the call | **HIGHEST — this is the single item most capable of changing the verdict.** If the two clients were >20% of revenue, the Bear case (−45%) becomes the base case and the verdict hardens toward **AVOID**. If <7%, the Base case firms and the name becomes a legitimate income-sleeve candidate — **but still not a mandate fit**, because the 2.5× ceiling is untouched by it. |
| 2 | **FY25/FY26 annual-report related-party transaction schedules** — not read directly (framework requires direct AR review) | BSE AR PDFs / company IR page | Moderate. Would confirm or overturn the clean governance gate. Low prior probability of an issue given founder-operator profile and nil pledge. |
| 3 | **Precise top-10 and top-5 client concentration %** (Screener's disclosure is paywalled) | FY26 annual report; concall Q&A | Moderate — sizes risk #1 |
| 4 | **Employee headcount and attrition rate, FY26 and Q1 FY27** | FY26 AR; concall | Moderate. Directly tests whether the 30.3% margin is *structural* or *attrition-borrowed*. If attrition is elevated, margin is borrowed and will reverse. |
| 5 | **Q1 FY27 cash-flow statement** (debtor days, CFO) — quarterly CF not published in detail | H1 FY27 results (Oct-2026) | Moderate — tests the amber cash-flow watch |
| 6 | **CRISIL Dec-2025 rationale full text** (site returned 406; summary obtained via search) | Direct crisilratings.com retrieval or company intimation PDF | Low — rating reaffirmed BBB/Stable, key weaknesses already captured |
| 7 | **Reconciliation of the CEO's contradictory statements on whether AI drove the client ramp-downs** | Q2 FY27 concall — ask directly | Moderate on *credibility*, high on *thesis* if AI is confirmed as the cause |

---

## Appendix A — Reconciliation vs. the Prior Pass
*(placed after the verdict, per protocol, to avoid anchoring the analysis)*

| Dimension | Prior pass | This re-run | What changed |
|---|---|---|---|
| **Reference price** | ~₹295 | **₹274.45** | Live re-verification; screener cache was stale in both runs |
| **Tactical verdict** | **WAIT / WATCH** | **🔴 RETIRE / PASS** | **UPGRADE IN SEVERITY** |
| **Mandate read** | "Portfolio fit NO," but discovery treated as *dormant* | Discovery **spent and round-tripped** — the 500× shareholder-count history and the FII round-trip were the decisive new lens | **Materially different** |
| **Per-share test** | Noted "flat 3-yr profits" narratively | **Quantified: EPS −1.7% CAGR FY24→FY26**, run as a hard gate | **Newly decisive** |
| **Moat direction** | Asserted "weak moat" | **Proven with the OPM trail 45%→29% and rev/employee ~flat** | Evidence upgraded from assertion to metric trail |
| **Valuation** | Reverse DCF read as *benign*, "leans Buy on price alone" | **Rate-dependent: cheap@10%, fair@12%, 19% premium@14%** — and shown to be **irrelevant to the verdict** | Prior pass over-weighted a lens |
| **Operating leverage** | "Linear-with-a-kicker" | **Structurally absent — stop condition hit** (margin at a six-quarter high) | Diagnostic run to its stopping rule |
| **Earnings quality** | Not run as a direction check | **SPENT TAILWIND — attrition/cost-led margin while revenue falls** | **New finding** |
| **Q1 FY27 data** | Not available | **Two clients ramped down; guidance WITHDRAWN; −3.7% QoQ; softness worse in Q2/Q3** | **The single largest new fact** |
| **Products** | Treated as minor IP optionality | **Explicitly abandoned by management** | New disclosure |
| **Governance** | Pass | **Pass (unchanged)** — plus nil-encumbrance filing verified | Confirmed |
| **Return ceiling** | "~2.5–3× / 5 yr, not a 10-bagger" | **Bull 2.52×, Base 1.34×, Bear 0.62×** — tabulated | Quantified, and made the mandate-deciding input |

**Why the two passes diverged.** Three reasons, in order of weight: (1) **new information** — the 15-Jul-2026 Q1 FY27 disclosure (client ramp-downs, withdrawn guidance, first sequential decline) post-dated the prior pass's evidence base; (2) **the prior pass under-weighted the shareholder-count and FII round-trip history**, reading 0.08% FII as "undiscovered" rather than "vacated" — the v2.3 ownership-over-size rule, applied properly, reverses that read; (3) **the prior pass let a benign valuation lens hold the verdict at Watch**, when the mandate and per-share gates had already failed. This re-run applies the hierarchy strictly: **gates and mandate decide; valuation only sizes.**

---

## Appendix B — Framework Application Log

**Adapter substitutions made: NONE.** Standard industrial/services framework applied in full. (Two *calibrations* noted in §0.2: ROCE/ROE read as capital-lightness not moat; depreciation/capex analysis skipped as immaterial.) Per the framework's rule, fewer than three substitutions were required, so this is **not** an adapted-form run — all conclusions come from the framework as designed.

**Diagnostics run to an explicit stopping rule:** §5 operating-leverage inflection (stop condition hit at step 2 — business at peak profitability, not depressed).

**Clauses explicitly tested and found NOT to apply:** §4 reverse-DCF asymmetry/false-reject leniency (fails all three applicability conditions); §3 imperfect-to-perfect setup (fix is behind, not ahead); §8 satellite OWN lane (0 of 6 conditions).

**Base-year artefacts discarded:** Screener 10-yr sales CAGR 58% and 10-yr profit CAGR 74% (near-zero FY16 base); 5-yr EPS CAGR 33.3% flagged as compounding off a FY21 step-change and superseded by the FY24→FY26 window.

---

*This is a research and due-diligence framework output, not investment advice, and I am not a licensed financial or investment advisor. Every figure should be cross-verified against primary sources — BSE/NSE filings, the FY26 annual report, and the Q1 FY27 concall transcript — before any action. Micro-caps carry high volatility and liquidity risk: Ksolves has traded as few as 639 shares in a session, so position entry and exit costs may be material and a quoted price may not be an achievable price. Prices, market cap, and shareholding data as of 24–26 August 2026.*

**Framework version:** v2.3 | **Run type:** Independent re-run (clean slate) | **Analyst date:** 26 August 2026
