# Screener.in Playbook: How to Dissect a Company's Financials

> Educational framework, not investment advice. No checklist guarantees a
> multibagger. Examples use DDev Plastiks (DDEVPLSTIK) and Eternal (ETERNAL)
> data as seen on Screener on 12 Dec 2026. Figures are in Rs. Crores unless noted.

---

## 1. Master framework: five questions, in order

1. **What business is it, and how big can it get?** (About, Key Points, Peers)
2. **Is it a good business?** High ROCE, stable or rising margins, profits that
   turn into cash. (Profit & Loss, Ratios, Cash Flow)
3. **Is the balance sheet safe?** (Borrowings, interest coverage, working capital)
4. **Is growth real and accelerating?** (Quarterly Results, compounded growth boxes)
5. **Is the price reasonable for that growth?** (P/E, PEG, EV/EBITDA, P/E chart)

Apply the filters in this order. Most companies fail at step 2 or 3, so you
rarely need to get to valuation.

---

## 2. Map of the Screener page

| Section | What it gives you | Key lines |
|---|---|---|
| Top ratios box | Snapshot | ROCE, ROE, Debt to equity, Interest Coverage, Asset Turnover, OPM, PEG, ROCE 5Yr, Promoter holding, Pledged % |
| Quarterly Results | Recent trend, most important for inflections | Sales, YoY growth, Expenses (+), OPM %, Interest, Depreciation, PBT, Net Profit |
| Profit & Loss (annual) | Multi-year trend | Same lines, plus compounded growth boxes |
| Balance Sheet | Capital structure and assets | Borrowings, Other Liabilities (+), Fixed Assets, CWIP, Investments, Other Assets (+) |
| Cash Flow | Quality of earnings | Cash from Operating (+), Investing, Financing, Free Cash Flow, CFO/EBITDA |
| Ratios | Efficiency | Debtor, Inventory and Payable days, Cash Conversion Cycle, Working Capital Days, ROCE % |
| Insights (partly locked) | Operating KPIs | Capacity utilization, installed capacity, EBITDA per ton, revenue per ton |
| Shareholding | Who owns it | Promoters, FIIs, DIIs, number of shareholders |
| Documents | Primary sources | Concalls (Transcript, AI Summary, PPT, REC), Annual Reports, Credit ratings |

**Tip:** Click the **+** next to Expenses, Other Assets, Other Liabilities and
Cash from Operating Activity to open the hidden breakdowns. The useful detail is
in those.

---

## 3. Operating inflection plays (operating leverage about to kick in)

**The idea:** Sales grow while fixed costs are already covered, so incremental
revenue falls to the bottom line. Profit grows much faster than sales.

### Three conditions
1. Fixed costs are a meaningful share of total costs.
2. Those costs are already paid for (capacity built and running, not still being added).
3. Sales grow faster than costs, so OPM and profit rise faster than revenue.

### Where to look (Quarterly Results first)
- **OPM %** over the last 6–8 quarters. It should be rising.
- **Operating Profit vs Sales growth.** Profit should grow faster.
- **Employee Cost % and Other Expenses %** (open the Expenses +). These should
  fall as a share of sales.
- **Depreciation and Interest.** Flat or slower growth than sales means PBT grows
  faster than operating profit.
- **Balance Sheet:** CWIP shrinking and Fixed Assets rising means capacity is
  commissioned.
- **Cash Flow:** capex tapering after a heavy phase.
- **Insights:** capacity utilization (low utilization with capacity already built
  is the ideal setup) and EBITDA per ton.

### Tests
- **Incremental margin** = change in operating profit / change in sales over the
  year. It should be well above current OPM (ideally 1.5–2× or more).
- **Profit growth > sales growth** for at least 3–4 consecutive quarters.
- **Break-even crossing** (operating profit moving from negative to positive) is
  the strongest inflection.
- **ROCE rises while asset turnover is stable and OPM rises.**

### Quality checks
- Share of **Other Income in PBT.** (Eternal TTM: Other Income 1,416 vs PBT 993.
  The core business is loss-making after depreciation.)
- ROCE lags a margin inflection. Ask whether the margin can reach a level that
  gives an attractive ROCE.
- Sudden step changes in sales (Eternal: 7,167 to 13,590 in one quarter) often
  come from a business or accounting model change. Confirm in the concall.

### Worked example: Eternal (operating leverage visible)
- OPM rose from 1.2% (Mar 2025) to 3.1% (Sep 2026).
- Sep 2026 sales are up 78% YoY, and operating profit went from 239 to 752 (~3×).
- Incremental margin is about 4.9% (513 / 10,548), above the 3.1% OPM.
- But ROCE is still 2.5% because of the large capital base.

### Worked example: DDev Plastiks (no operating leverage)
- Sales growth accelerated: +4% (Mar 2026), +29% (Jun 2026), +44% (Sep 2026).
- OPM did **not** improve: 10%, 9%, 8%.
- Sep 2026: sales 978 vs 680 (+44%), but operating profit 80 vs 64 (~+25%), and net
  profit only ~+10%.
- Cost structure: material cost 82–84% of sales, employee ~2%, other expenses
  5–7%, depreciation ~0.5%. More than 90% of costs are variable, so there is
  little fixed cost to leverage.
- Interest rose from 7 to 12 per quarter, and Fixed Assets rose 304 to 379 in six
  months. Capacity was added recently, so fixed costs are going up.
- Any upside is more likely to come from **mix shift to higher-value products**
  (e.g. XLPE, HFFR) than from fixed-cost absorption.

---

## 4. Working capital: how to tell growth is absorbing cash

Do not rely only on the days ratios. Cross-check these three places.

**Balance Sheet (expand Other Assets and Other Liabilities)**

| DDev | Mar 2023 | Mar 2024 | Mar 2025 | Mar 2026 | Sep 2026 |
|---|---|---|---|---|---|
| Trade receivables | 363 | 398 | 466 | 554 | 668 |
| Inventories | 218 | 205 | 242 | 392 | 373 |
| Trade payables | 291 | 181 | 202 | 283 | 316 |

FY26: sales +13%, receivables ~+19%, inventory ~+62%.

**Cash Flow (expand Cash from Operating Activity)**, FY26 column:
Receivables -88, Inventory -150, Payables +81, **Working capital changes -170**.
Profit from operations was 315, but operating cash flow was only 85. CFO/EBITDA
fell to 51%, and Free Cash Flow was -11.

**Ratios:** Debtor Days 53 to 69, Inventory Days 37 to 59, Cash Conversion Cycle
**41 (FY23) to 72 (FY25) to 85 (FY26)**.

**Caveat:** this shows cash being absorbed. It does not prove the cause. Higher
raw material prices, looser credit terms or stocking up can also explain it.
Check the concall.

---

## 5. Asset turnover and ROCE

**Where to see it:** the top ratios box shows Asset Turnover (DDev 2.27). There
is no time series, so compute it yourself:

> Asset Turnover = Sales (P&L) / Average Total Assets (Balance Sheet)

| DDev | Sales | Avg. total assets | Asset turnover |
|---|---|---|---|
| FY24 | 2,431 | (912+995)/2 = 953 | 2.55 |
| FY25 | 2,603 | (995+1,155)/2 = 1,075 | 2.42 |
| FY26 | 2,948 | (1,155+1,444)/2 = 1,300 | 2.27 |

DDev's turnover is **falling**, driven by swelling receivables and inventory.
This matches ROCE falling from 42% to 31%.

**ROCE logic:** ROCE is roughly operating margin x capital turnover (Screener
uses capital employed, but the logic is the same).
- Turnover flat and ROCE up means margin is rising (operating leverage).
- ROCE up because turnover is up means better asset efficiency (different story).
- Turnover down and ROCE down means a working capital or capacity problem.

The cleaner operating-leverage test is **ROCE up, asset turnover flat, OPM up.**

---

## 6. Cyclical companies: where in the cycle?

First identify cyclicals: wild swings in sales growth, OPM and ROCE over 10
years (metals, sugar, chemicals, shipping, auto ancillaries).

| Signal | Trough | Peak |
|---|---|---|
| OPM vs 10-year median | Far below | Far above |
| ROCE vs 10-year average | Depressed | Elevated |
| Quarterly YoY sales growth | Negative, turning up | Very high, starting to slow |
| Inventory and debtor days | Low or falling | Rising sharply |
| Capex and CWIP | Low | Heavy, industry-wide expansion |
| P/E | Looks very high (earnings depressed) | Looks very low (earnings at peak) |
| Profit growth | Turning from negative to positive | At record highs |

**Counterintuitive rule:** a cyclical looks cheapest at the peak and most
expensive at the trough. Judge it on **normalized earnings**: average OPM over a
full cycle x current sales, compared with today's profit.

**Where to look:** P&L (10 years of OPM and sales growth), the Max P/E chart,
Capex in Cash Flow, and concall comments on industry pricing and capacity.

---

## 7. Strong secular compounders

- **Consistent growth:** Compounded Sales and Profit Growth (10, 5, 3 years)
  similar and not falling. Sales CAGR above 15% with profit CAGR equal or higher.
- **High, stable ROCE:** roughly 20% or more every year (Ratios; "ROCE 5Yr" in
  the top box). It should hold as the company grows.
- **Stable or expanding OPM** with no big dips.
- **Cash conversion:** CFO/EBITDA 70–100%+, mostly positive Free Cash Flow.
- **No dilution:** Equity Capital roughly flat.
- **Controlled working capital days.**
- **Stable promoter holding, no pledging, steady institutional interest.**

**Examples**
- DDev: strong ROCE history (36.8% over 5 years) but quality slipping. ROCE is
  down from 45% to 31%, CFO/EBITDA is down, working capital days are up, and sales
  were flat from FY22 to FY25.
- Eternal: strong growth (5-year sales CAGR 94%), but ROCE is 2.5% and 5-year ROCE
  is -2.4%. It is a growth and optionality story, not yet a proven compounder.

---

## 8. Asset-light vs asset-heavy

| Check | Asset-light | Asset-heavy |
|---|---|---|
| Fixed Assets / Total Assets | Under ~15–20% | 40–70%+ |
| Asset Turnover | High (above 2–3) | Low (below 1) |
| Depreciation / Sales | Under 2% | 5–15% |
| Capex / Operating Cash Flow | Low | High, recurring |
| Free Cash Flow / Net Profit | High | Low or volatile |

Check **both** fixed assets and working capital. DDev: fixed assets are only ~21%
of total assets (asset-light in plant), but it is working-capital heavy. Eternal:
31% fixed assets, 36% investments, and a negative working capital model (large
Days Payable).

---

## 9. Debt and interest burden

| Check | Where | Comfortable |
|---|---|---|
| Borrowings and trend | Balance Sheet (+ for short/long term and leases) | Flat or falling |
| Debt to equity | Top box | Under ~0.5 |
| Interest Coverage (op. profit / interest) | Top box | Above 4–5x; below 2x is risky |
| Interest / Operating Profit | P&L | Under ~25–30% |
| Net debt / EBITDA | Compute | Under ~2x conservative; above 4x stretched |
| Cash from Operations vs interest and repayments | Cash Flow | Covered comfortably |
| Repeated fund raising | Cash from Financing | Absent |
| Credit rating | Documents, Credit ratings (Crisil updates) | Stable or upgraded |
| Pledged % | Top box | 0% |

- DDev: debt to equity 0.07, interest coverage 8.6, but borrowings are inching up
  (46 to 76) and quarterly interest rose from 7 to 12.
- Eternal: coverage 2.8 looks thin, but it holds 14,662 in investments, so net
  position matters. Borrowings of 5,757 are rising and include leases.

---

## 10. Growth at a Reasonable Price (GARP) and the Kedia / Jhunjhunwala style

Public characterizations (not their private analysis):
- **Vijay Kedia: "SMILE"** = Small size, Medium experience, Large aspiration,
  Extra-large market potential, with heavy emphasis on management quality.
- **Rakesh Jhunjhunwala:** long-term India growth, a mix of cyclicals and
  compounders, buying when sentiment was poor.
- **Common thread:** a long runway, good management, and earnings growth that the
  market has not fully priced in.

**Translate to Screener numbers**
- **Runway:** market large relative to company sales (Peers, concall).
- **Earnings growth:** profit CAGR above 20% with an accelerating quarterly trend.
- **Quality:** ROCE above 18–20%, debt to equity under 0.5, CFO/EBITDA above 70%.
- **Valuation:** PEG under 1–1.5, P/E vs own history (chart) and peers, EV/EBITDA.
  PEG is unreliable on a very low or very high earnings base (DDev PEG 0.44;
  Eternal PEG 25).
- **Management:** promoter holding stable or rising, no pledging, no heavy
  dilution, conservative capital allocation.
- **Discovery stage:** few institutions, low but rising FII/DII holding
  (Shareholding). Eternal is the opposite, widely held (FII 33%, DII 36%).

A low P/E is not a bargain by itself. DDev's P/E of 10.9 coexists with falling
ROCE and weak cash flow, so ask why the market applies that discount.

**Starter screen** (Screens, then Create new screen; adjust to taste):

```
Market Capitalization > 500 AND Sales growth 3Years > 15 AND Profit growth 3Years > 20 AND Return on capital employed > 20 AND Debt to equity < 0.5 AND PEG Ratio < 1.5
```

---

## 11. How to read concalls and annual reports

**On Screener:** Documents, then Concalls. Each call has Transcript, AI Summary,
PPT and REC (recording).

1. **Read the PPT first.** Segment numbers, capex, guidance and KPIs.
2. **Skim opening remarks** for narrative and tone changes.
3. **Spend most time on the Q&A.** Evasive answers are informative.
4. **Check the same items every call:**
   - Volume growth separate from price growth
   - Capacity and utilization, and when new capacity starts
   - Margin guidance and its reasons
   - Working capital and receivable commentary
   - Capex plans and funding
   - Customer concentration and raw material exposure
5. **Track promises against delivery** across the last 6–8 calls. Consistent
   delivery is a quality signal. Moving goalposts are a red flag.
6. **Red flags:** changing KPIs, unexplained other income, large related-party
   transactions (P&L, Related Party), auditor qualifications, frequent management
   exits (Announcements).

**Annual report:** read the Management Discussion & Analysis, the related-party
note, contingent liabilities, the auditor's report and key audit matters, and
the capex plan and utilization figures.

---

## 12. One-page checklist

| # | Question | Where | Good sign |
|---|---|---|---|
| 1 | Is growth real? | Compounded Sales/Profit Growth, Quarterly YoY | 15%+ CAGR, accelerating |
| 2 | Is the business good? | Ratios (ROCE), ROCE 5Yr | ROCE above 20%, stable |
| 3 | Do profits become cash? | Cash Flow (CFO/EBITDA, FCF) | Above 70%, FCF positive |
| 4 | Is operating leverage building? | Quarterly OPM, Expense %, incremental margin | Profit growth above sales growth |
| 5 | Is the balance sheet safe? | Borrowings, Interest Coverage, Pledge | D/E under 0.5, coverage above 4 |
| 6 | Is capital used efficiently? | Asset Turnover, Working capital days | Stable or improving |
| 7 | Where in the cycle? | 10-year OPM, ROCE, capex, P/E chart | Near trough OPM for cyclicals |
| 8 | Is the price reasonable? | P/E, PEG, EV/EBITDA, P/E chart | PEG under 1.5, below own history |
| 9 | Is management credible? | Concalls, Shareholding, Annual Report | Guidance met, no pledging |
| 10 | Is it under-owned? | Shareholding | Low and rising institutional stake |

---

## 13. Verdict snapshots from the two examples (as of 12 Dec 2026)

| Test | DDev Plastiks | Eternal |
|---|---|---|
| Operating leverage visible | No (OPM flat to down) | Yes, but from a very low base |
| ROCE | 31%, falling | 2.5% |
| Asset turnover | 2.27, falling | 1.42 |
| Cash conversion | Weak in FY26 | Mixed (CFO/EBITDA 83% in FY26) |
| Debt | Low, rising slightly | Rising, coverage 2.8 |
| Valuation | P/E 10.9, PEG 0.44 | P/E ~799, PEG 25 |
| Profile | Thin-margin, working-capital-heavy volume grower | High-growth, early-stage profitability |

*Data is as displayed on Screener at the time of reading. Verify against the
source and the latest filings before relying on it.*