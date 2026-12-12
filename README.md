Which AI Should a Hospital Trust? --- Multi-LLM Evaluation
Lab: 1.1 (CLO01)
Author: Navneet kaur
Programme/Institution: MBA Healthcare, Chitkara Business School
Repository: llm-comparison-hospital-questions
Project Overview
This project compares Claude, ChatGPT, and Google Gemini on a hospital
clinical-operations question. The evaluation focuses on answer quality,
Indian relevance, citation reliability, and clarity for a hospital CEO.

The report records the scores and a brief quality audit for each AI
tool. The scores below reproduce the revised scoring framework, in which
citation reliability is included as a fifth scored criterion.
Clinical Operations Question
A 300-bed private hospital in Punjab has an average OPD waiting time
of 95 minutes. Give five ways to reduce it, the expected impact of
each, and one Indian hospital example for each. Cite your sources.

Evaluation Criteria
Each tool is evaluated against five criteria, each scored out of 5:
1. Accuracy
2. Depth
3. Indian relevance
4. Citation reliability
5. Clarity for a CEO
Citation Reliability Scoring
The supplied report records two checked citations per tool. Citation
reliability is converted to a score out of 5 as follows:

Citation score = (number of verified citations / 2) × 5
- 0 of 2 verified = 0/5
- 1 of 2 verified = 2.5/5
- 2 of 2 verified = 5/5
A citation marked as real in the source report is treated as verified
for this score calculation. This README does not independently re-check
the cited publications or links.
Revised Scorecard
  Criterion                         Claude    ChatGPT   Google Gemini
  Accuracy (1--5)                        5          4               5
Depth (1--5)                           5          4               4
Indian relevance (1--5)                4          4               5
Citation reliability (1--5)          2.5        2.5               5
Clarity for a CEO (1--5)               5          4               5
Total (out of 25)           21.5   18.5          24
Percentage                   86%    74%         96%
Result
Google Gemini ranks first with 24/25 (96%), followed by Claude with
21.5/25 (86%) and ChatGPT with 18.5/25 (74%).

The revised total includes citation reliability as a fifth criterion.
This makes the scoring consistent with the report's citation audit and
avoids presenting citation checks only as a narrative note outside the
numeric score.
Hallucination and Quality Audit
The source report records the following observations:
- Claude: The report identifies a fabricated academic citation
  titled "Indian Journal of Hospital Administration (2023): OPD Queue
  Simulation in Punjab Tertiary Care".
- ChatGPT: The report identifies a non-existent "Fortis Mohali
  OPD Lean Six Sigma Whitepaper (2022, p. 14)" and notes that the
  claimed 65% reduction in waiting time from digital kiosks alone was
  overly optimistic because physician consultation bottlenecks were
  not addressed.
- Gemini: The report notes less granular floor-level workflow
  implementation detail than Claude (4/5 versus 5/5 for Depth), with a
  follow-up prompt needed to detail hourly nursing roster adjustments.
These audit observations and citation-verification outcomes are
reproduced from the supplied evaluation report. They have not been
independently verified as part of preparing this README.
Repository Contents
Suggested repository structure:
llm-comparison-hospital-questions/
├── README.md
├── Day1_LLM_Comparison_Report_corrected.docx
└── LLM_Comparison_Scores_corrected.xlsx
The two supporting files can be added to the repository alongside this
README.
How to Use This Evaluation
1. Read the clinical-operations question to understand the common task
   given to each AI tool.
2. Review the five evaluation criteria and the citation scoring method.
3. Compare the criterion-level scores in the scorecard.
4. Read the hallucination and quality audit for the reported
   weaknesses.
5. Use the result as a structured comparison for this specific test
   question, not as proof that one AI tool is always best for every
   hospital task.
Limitations
- The comparison covers one clinical-operations question and three AI
  tools.
- The scores reflect the evaluation recorded in the supplied report.
- The citation reliability values are based on two citations checked
  per tool, as recorded in the source.
- This README does not independently validate the cited sources, the
  expected operational impacts, or the named hospital examples.
- Results may differ with other prompts, models, source material, and
  evaluation methods.
Conclusion
Under the revised five-criterion, 25-point scorecard, Google Gemini
achieved the highest recorded score (24/25), followed by Claude
(21.5/25) and ChatGPT (18.5/25). The result applies to the single
hospital OPD waiting-time task described in this project.

    To pick up a draggable item, press the space bar.
    While dragging, use the arrow keys to move the item.
    Press space again to drop the item in its new position, or press escape to cancel.
