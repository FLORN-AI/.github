# FLORN AI

FLORN AI explores data tables, proposes hypotheses and has an independent judge check each one against the source data: **CERTIFIED**, **REJECTED** or **ABSTAIN**.

You upload a table, with or without a question. FLORN AI chooses what to investigate and formulates hypotheses. A separate judge then compares each hypothesis under review with the data. The judge is independent because the language models that propose a hypothesis cannot decide its verdict. This implies neither an external audit nor regulatory certification.

[Website](https://florn.ai/) · [About FLORN AI](https://florn.ai/about) · [Public results](https://florn.ai/results) · [YouTube](https://www.youtube.com/@FLORN-AI) · [Français](https://florn.ai/fr/)

## Start from your question

| Your question | Where to look |
| --- | --- |
| Do the numbers in a paper match its Excel workbook? | [Check a paper against its spreadsheet](https://florn.ai/guides/verify-paper-spreadsheet) |
| Is there a Simpson’s paradox in my CSV? | [Detect it group by group](https://florn.ai/use-cases/simpsons-paradox-hospital-example), or [replay it with the penguins](https://github.com/FLORN-AI/palmer-penguins-demo) |
| Can I trust an AI-generated data analysis? Leakage, duplicates, misleading correlations | [Test your AI on one file with six known traps](https://huggingface.co/datasets/FLORNAI/six-traps-one-file) |
| Can a tool find a formula in one CSV and test it on a second file? | [A worked example with the files](https://huggingface.co/datasets/FLORNAI/qcg-blind-prediction) |

## Four fields, one tool

| Field | What FLORN found | What it does not show |
| --- | --- | --- |
| **Cancer research** | In 61 pancreatic organoids, sensitivity to gemcitabine and to SN-38 remained linked after adjustment for three other drugs. The slope fell from 0.756 to 0.528. [See the study](https://florn.ai/results/pancreatic-organoids) | These are laboratory observations. The link still has to be tested in an independent group. |
| **Materials** | FLORN received 61 coded columns with no element names and ranked one pair first. Decoded afterwards: copper and oxygen. [See the test](https://florn.ai/videos/blind-rule-superconductors) | The rule was already known. This is a blind rediscovery, with no new material. |
| **Finance** | In 100,241 synthetic transactions, FLORN certified 8 of 11 added patterns. [See the outcome](https://florn.ai/results/financial-flow-patterns) | Two patterns went undetected and one was not submitted to the judge. The test does not estimate performance on real cases. |
| **Cities** | In London's 2025 collision data, Westminster has the most serious collisions, Hackney and Newham the most fatal ones. [See the example](https://florn.ai/) | These are counts, not rates. |

## Check a report against its source data

FLORN can also compare the figures in a PDF report with the spreadsheet behind them. In Figure 3a of a *Nature Communications* paper by Broz and colleagues, two published means, 45,027 and 68,194, match the values recalculated from the authors' workbook. The public result points to the exact cells. [See the verification](https://florn.ai/results/sarcoma-figure-3a)

## What the verdicts mean

| Verdict | Meaning |
| --- | --- |
| **CERTIFIED** | The data confirm the claim under the conditions tested. |
| **REJECTED** | The data contradict the claim under the conditions tested. |
| **ABSTAIN** | The available data are insufficient to settle the claim. |

## About these repositories

They contain public examples and the files needed to replay them. The source code of the FLORN service is not published here.

## Access

Public results need no account. A [free account](https://florn.ai/signup?lang=en) includes three analyses, then pricing is quoted individually.

## En français

FLORN AI explore des tableaux de données, propose des hypothèses et les fait vérifier une à une par un juge indépendant : CERTIFIED, REJECTED ou ABSTAIN. [À propos de FLORN AI](https://florn.ai/fr/a-propos)

---

FLORN AI is operated by **H INNOV LLC**. Contact: [contact@florn.ai](mailto:contact@florn.ai)

<sub>Data. Cancer: Tiriac et al., 2018. Materials: SuperBand (CC BY 4.0) and K. Hamidieh, UCI (CC BY 4.0). Finance: IBM AML, synthetic data. Cities: Powered by TfL Open Data. Contains OS data © Crown copyright and database rights 2016 and Geomni UK Map data © and database rights [2019].</sub>
