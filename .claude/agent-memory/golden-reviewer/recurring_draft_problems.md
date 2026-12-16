---
name: recurring-draft-problems
description: Failure patterns found in golden-dataset drafts (cross-year duplicate passages, "2022 risk factors" ambiguity, figure-stuffed gold answers); check every new batch for them
metadata:
  type: project
---

Patterns found reviewing tier1_batch01 (2026-12-16). The validator passes all of these, so they need a manual check on every batch.

1. **Risk-factor text repeats near-verbatim across years.** Confirmed duplicates: GOOGL DMA sentence (FY2022 and FY2023 risk_factors, identical), META metaverse definition (FY2022 and FY2023 risk_factors, identical), MSFT "costs will reduce the operating margins" (FY2023 says cloud only, FY2024 says cloud and AI).
**Why:** an item citing one year is then answerable from the other, so retrieval scoring marks a correct answer as a miss.
**How to apply:** for every item, run `corpus_search` on a distinctive phrase from the evidence with no `--year`/`--company` filter. If it appears in another cell, either list both cells in `gold_sources` (identical text) or make the scored fact year-specific.

2. **Later filings restate the prior year, earlier filings forecast the next.** META FY2023 mdna restates 2022 restructuring charges by segment ($4.10B FoA + $515M RL). GOOGL FY2022 mdna gives *expected* Jan-2023 layoff and office charges ($1.9-2.3B, ~$0.5B) that differ from the actuals in FY2023.
**How to apply:** for any "in year X" question, also search the X+1 and X-1 filings for the same company.

3. **"Alphabet's 2022 risk factors" is ambiguous**: filing year or fiscal year? The FY2022 10-K was filed in 2023. Ask drafters to write "fiscal year 2022 10-K", or drop the year when the text is identical across years.

4. **Gold answers stuffed with unrequested exact figures** (deal price, headcount, dates). This inflates what a judge expects for completeness. Prefer the scored fact in `gold_answer` and put the extras in `notes`.

5. **Leading questions** that state the direction of the answer ("how will spending affect margins" → "reduce"). Rewrite so the scored fact isn't implied by the question.

6. **Open "how does X describe Y" questions** when Y is discussed many times in the section (metaverse appears 13+ times in META FY2022 risk_factors). Use "define" or name the specific aspect.

Related: [[golden-review-process]]
