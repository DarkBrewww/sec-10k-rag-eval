---
name: recurring-draft-problems
description: Failure patterns found in golden-dataset drafts (tier 2 incomplete golds and inferred links, cross-year and cross-section duplicates, filing-vs-fiscal year, stuffed gold answers, false or keyword-narrow "unique" notes, forecasts restated as facts, cross-company boilerplate, tautological/binary questions, topic clustering, cell coverage, wrong-period evidence quotes); check every new batch
metadata:
  type: project
---

Patterns found reviewing tier1_batch01 (2026-12-16), tier1_batch02 (2026-12-17), tier1_batch03 (2026-12-24) and tier1_batch04 (2026-12-26). The validator passes all of these, so they need a manual check on every batch.

1. **Text repeats near-verbatim across years AND across sections of the same filing.** Confirmed: GOOGL DMA sentence (FY2022/FY2023 risk_factors), META metaverse definition (FY2022/FY2023 risk_factors), MSFT "costs will reduce the operating margins" (FY2023 cloud only, FY2024 cloud and AI). Batch 2: META FY2023 announces the Feb 1 2024 dividend in BOTH mdna and risk_factors (draft cited only mdna); META FY2023 legal-basis/consent passage in both sections (risk_factors twice).
**Why:** an item citing one cell is then answerable from another, so retrieval scoring marks a correct answer as a miss.
**How to apply:** for every item, run `corpus_search` on a distinctive evidence phrase with no filters at all. Any other cell that answers it goes into `gold_sources`, or the scored fact must be made cell-specific.

2. **Later filings restate the prior year, earlier filings forecast the next.** META FY2023 mdna restates 2022 restructuring by segment. GOOGL FY2022 mdna gives *expected* Jan-2023 charges that differ from FY2023 actuals. GOOGL FY2022 says DeepMind "will be reported" in corporate costs from Jan 2023; FY2023 never confirms it, yet the batch-2 draft gold answer said it "began to be reported".
**How to apply:** search X+1 and X-1 filings for "in year X" questions; keep forward-looking verbs ("will", "expects") in the gold answer and anchor the question to the filing that makes the forecast.

3. **"Alphabet's 2022 risk factors" is ambiguous**: filing year or fiscal year? Ask drafters to write "fiscal year 2022 10-K", or drop the year when text is identical across years.

4. **Gold answers stuffed with unrequested content**: exact figures (batch 1) and, in batch 2, extra qualitative facts (MSFT Pillar Two "no material impact", GOOGL AI Act GPAI requirements, GOOGL capex "in support of AI"). The judge sees `gold_answer`, not `notes`, so "supporting" extras become completeness requirements.
**How to apply:** gold_answer = only what the question asks; extras go in notes. Flag any note that says "X is supporting, not scored" while X sits in gold_answer.

5. **Leading questions** that state the direction of the answer. Rewrite so the scored fact isn't implied. Batch 3 variant: **tautological context**. q027 asked why Meta's reported revenue fell "even though it grew on a constant currency basis"; reported-below-constant-currency means FX by definition, so the question entailed the answer.
**How to apply:** ask whether a model with zero retrieval could derive the gold from the question's own wording. If yes, drop the context clause and ask about the effect directly.

6. **Open "how does X describe/characterize Y" questions** when Y recurs in the section. Use "define" or name the specific aspect.

7. **Drafter notes make false uniqueness claims.** Batch 2 q018 note said GOOGL FY2022 had "no equivalent outlook sentence"; it has "expect to continue to invest in our technical infrastructure ... in particular in support of AI".
Batch 3 q036: note said NOPAs appear "nowhere in MSFT FY2023", true for the keyword, but the scored fact ("transfer pricing" as the primary IRS issue) is in both MSFT FY2023 sections.
**How to apply:** treat every negative claim in `notes` ("appears nowhere else", "FY2022 has no...") as unverified until an unfiltered search confirms it. Search the *scored answer's* words, not only the question's keyword.

8. **Cross-company boilerplate makes the gold answer non-discriminating.** GOOGL FY2023 "AI technology and services are highly competitive, rapidly evolving, and require significant investment, including development and operational costs" matches MSFT FY2023 AND FY2024 risk_factors almost word for word. An answer grounded in the wrong company still matches gold, so only retrieval/citation scoring can catch it.
**How to apply:** when the scored content also appears in another company's filing, steer the gold answer to a company-specific clause (e.g. GOOGL's "availability and pricing of third-party equipment and technical infrastructure").

9. **AI-topic clustering.** Batch 2 had 3 of 12 items on AI regulation/AI market (plus 3 more AI-adjacent), the exact language behind the README's tracked cross-company retrieval miss. Correlated items overweight one failure mode in tier-1 scores.
**How to apply:** count AI-regulation/AI-market items per tier; push drafters toward under-covered cells. Batch 3 had zero AI items and filled META/GOOGL FY2022 risk_factors. After batch 3 (36 items) the thin cells are MSFT FY2023 risk_factors (1 item) and GOOGL FY2023 mdna (2); MSFT FY2024 risk_factors already has 5. Batch 3 drifted to tax/regulatory enforcement instead (CMA, IRA, DMA, Irish DPC, IRS); watch that next.

10. **Binary-direction questions are disguised yes/no.** Batch 3 q028 "How did Meta change the useful lives of its servers?" has two possible answers (extend/shorten) and industry priors favor "extended". Rewrite to score a non-binary detail (here, the effective quarters) and let the direction sit in the question.

11. **Single filing-rounded figures as year discriminators are acceptable.** Batch 3 q030 (GOOGL international revenue ~51% FY2022 vs ~53% FY2023, near-identical surrounding text) was kept: one integer the filing itself states as "approximately", precedent q001, and the near-duplicate chunk makes it a real retrieval test. Still reject multi-figure or decimal-precision golds.

12. **Evidence quote from the wrong comparison period.** Batch 4 q040 asked about 2022 to 2023 but its second quote came from the next paragraph of the same section, which covers 2021 to 2022. The validator passes it because the quote is verbatim in the cited section. GOOGL FY2023 mdna restates the 2021-to-2022 change for "Google subscriptions, platforms, and devices" (renamed line) and for other cost of revenues.
**How to apply:** read the sentence BEFORE every evidence quote that lacks its own dates, and confirm the period.

13. **Notes that diagnose wrong answers ("an answer naming X was grounded in filing Y") are often overclaims.** Batch 4: AdMob and Pixel were blamed on GOOGL FY2022, but both also appear in GOOGL FY2023 mdna. Search X in the cited cell too.

14. **"Or other activities that violate X such as A or B"** makes the earlier list items arguably X violations as well (batch 4 q038). Exclude them in the question, not just in notes the judge never sees.

Batch 4 (reviewed 2026-12-26) added one item to MSFT FY2023 risk_factors and two to GOOGL FY2023 mdna, the thin cells named in item 9.

## Tier 4 (abstention) patterns

First seen in tier4_batch01 (q041-q050, reviewed 2026-12-28; 9 accept, 1 notes-only revise, no answerable items found).

15. **"A search for X finds nothing" can be false for short acronyms.** `corpus_search` is a case-insensitive substring match, so 'AWS' returns 386 hits inside "laws"/"flaws". The absence was real, the note was not reproducible.
**How to apply:** rerun every search term named in a note with the actual tool. For acronyms the note should cite `--regex "\bAWS\b"`.

16. **Extraction splits words ("T able of Contents", "aver age"), so a zero-hit search is weak proof of absence.** Strip all whitespace from the section text and search again before accepting a 4a/4c item. (Batch 1: still zero for Waymo, Threads, Nvidia, Amazon, quantum, interview.)

17. **Tier 4 distractor notes name one cell when the text is in two or more** (GOOGL "Other Bets ... transportation" and "continue hiring talented employees" are in FY2022 and FY2023; GPU text is in MSFT mdna as well as risk_factors). True but incomplete, so treated as an optional note fix, not a revise.

18. **Correlated 4b templates.** All three batch-1 4b items were "What drove ... change/growth", two of them "from 2023 to 2024", all MD&A. Push later 4b items to risk_factors and to mixed questions where one half is answerable (README's Microsoft and Meta FY2024 example), the hardest abstention case.

Batch 2 (q051-q060, reviewed 2026-12-28): 9 accept, 1 notes-only revise (q055), no answerable items found. Drafts had applied items 15-18. New things to check:

19. **A regex described as "whole-word" may only anchor one end.** q052 called `\bsnap` whole-word; it is a word-start search (it would also match "snapshot"). Check the pattern against the label.

20. **Look for a real event that could be mistaken for the absent one.** For q056 (CrowdStrike outage) the note cited generic outage text, but MSFT FY2024 risk factors describe an actual nation-state incident that "has and may continue to result in harm to our reputation", which is a likelier wrong answer.

21. **q055 is deliberately half-answerable.** Adwait decided on 2026-12-28 to keep it, accepting that a Microsoft-only answer scores as a miss. Don't recommend rejecting it on that ground.

22. **Notes that predict how an answer will be scored need checking against `src/rag.py`.** Batch 2 review found `abstained` was a substring test, not the equality CLAUDE.md describes. Fixed on 2026-12-28 to `text == config.ABSTENTION_RESPONSE`, so any extra text now makes an answer a miss.

**How to apply for 4c premises:** the raw 10-Ks are in data/raw, so check whether the topic exists outside Items 1A and 7.

## Tier 2 (synthesis) patterns

First seen in tier2_batch01 (q061-q066, reviewed 2026-12-30; 1 accept, 4 revise, 1 reject). The items were already in questions.jsonl when the review finished, so check whether the revisions were applied before citing them as precedent.

23. **Gold answer picks two points from a longer list.** "What could hurt...", "what risks..." and "what does X say about Y" questions had golds covering only the passages the drafter joined (q065 left out four or more hardware cost risks; q063 left out the filing's positive Reels statement; q066 left out Zuckerberg's control as CEO).
**How to apply:** search the whole section for the topic and list every point, then either narrow the question to the joined points or widen the gold.

24. **The joining sentence is the drafter's inference.** q061 "hid weaker underlying results" is not in the filing; q066 merged "carry the risk of serious injury and death" and "unavailable for any reason" into one causal claim.
**How to apply:** check connective claims separately from the quoted halves.

25. **A coarser summary passage answers the question at a different granularity.** q062 asked for "categories"; the GOOGL FY2023 overview says just "cost of revenues" and "operating expenses". Q061's bare "gross margin percentage" is covered by one company-level chunk (with Microsoft Cloud instead of the gold's Intelligent Cloud).
**How to apply:** read the executive overview and the summary results for each tier 2 MD&A item. Run `src.index.chunk_text` (in .venv) to see which chunks hold each evidence quote; it costs nothing.

26. **GOOGL mdna repeats the risk-factor line "pressures on pricing and higher cost of sales"** in FY2022 and FY2023, so an item on it has four candidate cells.

Related: [[golden-review-process]]
