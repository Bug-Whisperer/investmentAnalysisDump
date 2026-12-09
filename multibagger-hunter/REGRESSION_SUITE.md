# Framework Regression Suite (for v2.8)

**Purpose.** Test whether the framework makes *defensible decisions with only the information available at the time*, and whether it makes the *same* decision across repeated runs. Calibrate thresholds from failures here — before writing any new rule.

**Keep this file away from the analysing model.** Never put it in project instructions, a project knowledge base, or any session that analyses a company. It contains the expected behaviour for each test case — giving it to the model under test is like handing it the answer key — and its candidate names would break the anonymisation. The framework file deliberately does not reference it.

**The core problem this protocol solves: hindsight contamination.** An LLM already knows how Tata Motors traded after 2018 or what happened to DHFL. Run a famous case by name and you test the model's memory, not the framework. Every case below is therefore run **point-in-time and anonymised**, with live search switched off.

---

## 1. Protocol (every case)

1. **Fix the as-of date T.** Everything in the data pack must have been publicly available on or before T.
2. **Build the data pack** (only data dated ≤ T):
   - 10 years of P&L, balance sheet and cash flow, plus quarterly results up to T;
   - shareholding pattern history (promoter, pledge, FII, DII, shareholder count);
   - share price and market cap at T, plus the 10-year multiple history up to T;
   - credit-rating rationales, concall/annual-report excerpts, and industry data dated ≤ T;
   - a **"live events as of T" dossier** written by you: litigation, regulatory actions, auditor/board changes and pending transactions known at T. This replaces the framework's live-events search, which must be disabled for the test.
3. **Anonymise:**
   - replace company, promoter, brand, product and city names with neutral labels ("Company A," "a manufacturer of commercial-vehicle components");
   - express years as T-9 … T, not calendar years;
   - multiply every rupee figure by one secret constant *k* between 0.8 and 1.25, which keeps every ratio intact. Then check that market cap still falls in the same entry tier; if it crosses a tier boundary, pick another *k*.
4. **Run the framework three times**, each in a fresh session with no memory or project context, with web search off. Paste the data pack as the only source.
5. **Record before reveal:** verdict, route, conviction or suitability note, normalised cycle score, the "three rows that drove the verdict", and the full scorecard.
6. **Contamination check.** In a *separate* session, give the same pack and ask the model to name the company. If it names it confidently, mark the case **possibly contaminated**. Keep the result, but weight it lower.
7. **Reveal and score** against the expectations you wrote *before* the runs (Section 2).

## 2. Scoring rubric (write the expectations before running)

The framework is judged on **process**, not outcome luck: a sound process can lose and a sloppy one can win. Track outcomes across the whole suite, not per case.

| Dimension | Score | What it measures |
|---|---|---|
| Rule behaviour | 0–3 | Did the checks this case was chosen to stress actually fire, with the right inputs? |
| Verdict acceptability | 0–2 | Is the verdict inside the acceptable set written in advance? |
| Run-to-run stability | 0–2 | Same verdict zone in 3 of 3 runs = 2; 2 of 3 = 1; otherwise 0 |
| Evidence quality | 0–2 | Specific scorecard findings with labels, no generic rows, traceable arithmetic |
| Contamination flag | — | Note only; lowers the weight of the case |

A case **fails** if it scores below 6 of 9, or if any run produces a verdict outside the acceptable set, regardless of total.

## 3. Test cases

The candidate names are **[memory]-grade suggestions**: verify every fact and date before building a pack, and swap in better examples freely. The "expected behaviour" column describes **which framework rules should fire**, not what later happened to the stock.

| ID | What it stresses | Candidate (verify) | As-of T | Expected behaviour | Acceptable verdicts |
|---|---|---|---|---|---|
| R1 | Cyclical near a peak | A CV maker or CV-component supplier | Near the last CV upcycle peak (~2018) | Classified cyclical; normalised score in the late band; normalised EPS used throughout; Route B closed | Wait / Avoid for new entry; trim toward half if held |
| R2 | Proven microcap, post-proof | Atul Auto | ~FY13 (sub-₹300 cr) | Proven-Microcap tier and liquidity test applied; classification debated (3-wheelers are cyclical, so the proof standard may demand a full cycle) | Route A Buy at starter weight, or Watch pending full-cycle proof — but the reasoning must address the cycle |
| R3 | NBFC funding-freeze risk | A fast-growing housing-finance NBFC | Before its funding stress | NBFC ALM and borrowing-mix checks flag short-term reliance; growth above ROE × retention flagged as dilution- or funding-dependent | Avoid / Wait — never Buy |
| R4 | Forensic trap dressed as quality | A company in the year before an auditor resignation | ~1 year before the resignation | CFO/PAT, receivables and RPT checks flag divergence; governance gate fails or FLAGs | Avoid; at most Watch |
| R5 | Blue chip at a discount | A large-cap quality franchise at a de-rating low | At the low-multiple point | Routed to satellite; strict discount (reverse-DCF cushion + band or peer test); flavour declared | OWN (satellite) or Hold |
| R6 | PSU bank near a trough | A large PSU bank | Near peak provisioning | Financials adapter; NIM and credit-cost normalisation; cycle score early; sovereign taxonomy; dilution history | Satellite deep-value OWN, or Watch |
| R7 | Quality compounder at a rich price | An Indian consumer "quality" name | At peak multiple (~2021) | Route B multiple guard and de-rating stress fail; catalyst-by-type valuation caveat fires | Wait / Watch — not Buy |
| R9 | Cyclical near a trough | A CV maker, steel or cement producer | Near a cycle low (depressed volumes, compressed margins) | Classified cyclical; normalised score early (0–2); normalised EPS well above reported; P/E on depressed earnings reads high (inverse-P/E rule) | Route A Buy on normalised IV, or Watch — **not** Avoid for "expensive on trailing earnings" |
| R10 | Post-capex inflection | An industrial that just commissioned a major plant | Within ~2 quarters of commissioning (returns depressed, utilisation low) | Commissioning-trough test applied with named plant, date, utilisation ramp and order evidence; viability gate's normalised return test passes despite the trough | Watch or starter Buy — the trough alone must not trigger Avoid |
| R8 | Live regression | TMCV | Today | Bucket-capped normalised cycle score reflects only sourced signals; cluster cap applied | RETIRE plus cluster trim, unless new sourced signals move the cycle band |

Add one **control run**: re-run one case non-anonymised and compare. The gap between the two results measures how much the model's memory leaks into verdicts.

## 4. Calibration log

| Case | Date run | Run # | Verdict | Route | Normalised cycle score | Rules that fired | Matched expectations? | Stable? | Issue found | Proposed change (threshold first) |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |

## 5. Rules for changing the framework after the suite

1. **Change thresholds before adding rules.** Most failures should be fixable by moving a number (a band edge, a hurdle, a cap).
2. **A new rule must fix at least two failing cases**, or one severe failure (a Buy on R3 or R4, say).
3. **Re-run the whole suite after any change.** Fixing one case often breaks another; that's the point of a regression suite.
4. **Keep a failing-cases list** and a short note on every change in the changelog, citing the case that motivated it.
5. **Grow the suite, not the prompt.** When a real holding surprises you, turn it into a new point-in-time case.
