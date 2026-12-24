---
name: recurring-draft-problems
description: Failure patterns found in golden-dataset drafts (cross-year and cross-section duplicates, filing-vs-fiscal year, stuffed gold answers, false "unique" notes, forecasts restated as facts, cross-company boilerplate, AI-topic clustering); check every new batch
metadata:
  type: project
---

Patterns found reviewing tier1_batch01 (2026-12-16) and tier1_batch02 (2026-12-17). The validator passes all of these, so they need a manual check on every batch.

1. **Text repeats near-verbatim across years AND across sections of the same filing.** Confirmed: GOOGL DMA sentence (FY2022/FY2023 risk_factors), META metaverse definition (FY2022/FY2023 risk_factors), MSFT "costs will reduce the operating margins" (FY2023 cloud only, FY2024 cloud and AI). Batch 2: META FY2023 announces the Feb 1 2024 dividend in BOTH mdna and risk_factors (draft cited only mdna); META FY2023 legal-basis/consent passage in both sections (risk_factors twice).
**Why:** an item citing one cell is then answerable from another, so retrieval scoring marks a correct answer as a miss.
**How to apply:** for every item, run `corpus_search` on a distinctive evidence phrase with no filters at all. Any other cell that answers it goes into `gold_sources`, or the scored fact must be made cell-specific.

2. **Later filings restate the prior year, earlier filings forecast the next.** META FY2023 mdna restates 2022 restructuring by segment. GOOGL FY2022 mdna gives *expected* Jan-2023 charges that differ from FY2023 actuals. GOOGL FY2022 says DeepMind "will be reported" in corporate costs from Jan 2023; FY2023 never confirms it, yet the batch-2 draft gold answer said it "began to be reported".
**How to apply:** search X+1 and X-1 filings for "in year X" questions; keep forward-looking verbs ("will", "expects") in the gold answer and anchor the question to the filing that makes the forecast.

3. **"Alphabet's 2022 risk factors" is ambiguous**: filing year or fiscal year? Ask drafters to write "fiscal year 2022 10-K", or drop the year when text is identical across years.

4. **Gold answers stuffed with unrequested content**: exact figures (batch 1) and, in batch 2, extra qualitative facts (MSFT Pillar Two "no material impact", GOOGL AI Act GPAI requirements, GOOGL capex "in support of AI"). The judge sees `gold_answer`, not `notes`, so "supporting" extras become completeness requirements.
**How to apply:** gold_answer = only what the question asks; extras go in notes. Flag any note that says "X is supporting, not scored" while X sits in gold_answer.

5. **Leading questions** that state the direction of the answer. Rewrite so the scored fact isn't implied.

6. **Open "how does X describe/characterize Y" questions** when Y recurs in the section. Use "define" or name the specific aspect.

7. **Drafter notes make false uniqueness claims.** Batch 2 q018 note said GOOGL FY2022 had "no equivalent outlook sentence"; it has "expect to continue to invest in our technical infrastructure ... in particular in support of AI".
**How to apply:** treat every negative claim in `notes` ("appears nowhere else", "FY2022 has no...") as unverified until an unfiltered search confirms it.

8. **Cross-company boilerplate makes the gold answer non-discriminating.** GOOGL FY2023 "AI technology and services are highly competitive, rapidly evolving, and require significant investment, including development and operational costs" matches MSFT FY2023 AND FY2024 risk_factors almost word for word. An answer grounded in the wrong company still matches gold, so only retrieval/citation scoring can catch it.
**How to apply:** when the scored content also appears in another company's filing, steer the gold answer to a company-specific clause (e.g. GOOGL's "availability and pricing of third-party equipment and technical infrastructure").

9. **AI-topic clustering.** Batch 2 had 3 of 12 items on AI regulation/AI market (plus 3 more AI-adjacent), the exact language behind the README's tracked cross-company retrieval miss. Correlated items overweight one failure mode in tier-1 scores.
**How to apply:** count AI-regulation/AI-market items per tier; push drafters toward under-covered cells (META FY2022 and GOOGL FY2022 risk_factors had little coverage after batch 2).

Related: [[golden-review-process]]
