# Economic Growth and Urban Air Quality in Mainland China: Testing the Environmental Kuznets Curve at Two Scales

**Revised Project Proposal · Pair Work · Assignment 02**

Pair Number: 10
Member 1: Cui Hengming (MC651144)
Member 2: Peng Longrui (MC649641)
Course Code: CISC7204
Course Title: Data Science and Data Visualization
Coursework Item: Assignment 02 — Revised Pair Project Proposal
Region of Study: Mainland China, 31 provincial-level divisions
Domain Category: Environmental economics and public health (PM2.5)
Date: 24 October 2026

1   Project Title and Research Question

2   Project Purpose

3   Project Tasks

4   Criteria for Success

5   Project Collaboration

6   Preliminary Evidence and Final Visual

7   References and Data Availability

## 1  Project Title and Research Question

Project title. Economic Growth and Urban Air Quality in Mainland China: Testing the Environmental Kuznets Curve at Two Scales, 1990–2024.

Research question. In Mainland China between 1990 and 2024, does urban PM2.5 exposure first rise and then fall as GDP per capita grows — does an environmental Kuznets curve hold — and does the relationship that appears over time also appear across the 31 provincial-level divisions?

Region and domain. Mainland China: 31 provincial-level divisions, and at city level the 342 prefecture-level-or-above cities covered by the national monitoring network. Hong Kong, China; Macao, China; and Taiwan, China are outside the scope. The domain is environmental economics and public health, specifically urban air quality measured as fine particulate matter (PM2.5).

The answer decides something practical. If the curve holds, growth eventually cleans the air and a city can wait; if it does not, waiting keeps people exposed. Published work tests one scale at a time — Grossman and Krueger (1991), Selden and Song (1994) and Stern (2004) survey a literature that is almost always national — so a national hump and a flat provincial scatter are rarely put side by side. This puts them side by side in one measurement framework. The two scales are not a robustness check added at the end; they are the design.

Relation to the individual proposal. The question is the one tested in the Assignment 01 proposal, and this version keeps it rather than replacing it. What changes is the division of labour and the burden of proof: the individual pass ended on a disagreement — an inverted U over time and a flat cross-section — and the pair project treats that disagreement as the thing to explain, with one member owning each scale and both owning the reconciliation.

## 2  Project Purpose

### 2.1  Outcomes

For the course, the project runs the whole CISC7204 sequence on government-sourced data — retrieval, wrangling, exploratory analysis, modelling, evaluation, refinement — ending with one figure and one table that answer the question at both scales. For career planning it builds what such posts ask for: deciding whether a relationship survives a change of scale and an added control. For the pair it adds what individual coursework does not test — agreeing the specification before either member fits a model, then defending one set of numbers that two people produced separately.

### 2.2  Skills

- Retrieving from an open API and a daily archive, with every URL, date and row count logged.
- Cleaning sentinel blanks and impossible zeros, aggregating hourly readings into city-month means, and joining provincial income to the capital city.
- Regression from simple OLS to a quadratic with controls, read through standard errors and adjusted R².
- Reporting a turning point only when the quadratic term is significant and the peak is inside the data.
- Putting two scales in one figure whose captions state sample, units and n, and checking a series against a second provider when the two disagree.
### 2.3  Knowledge

The project builds familiarity with the environmental Kuznets curve as a testable hypothesis rather than a slogan; with the Chinese air-quality record, where exposure is population-weighted and coverage changes over the period; with the northern heating zone as a driver of a north-south gradient unrelated to income; and with the diagnostics that separate a real quadratic from a sample artefact.

## 3  Project Tasks

The work is organised as two workstreams of equal weight, one per scale, and a joint strand that depends on both.

### 3.1  Workstreams and ownership

W1, national series (Cui Hengming). The annual series 1990–2023, 34 points: the quadratic fit, the turning point with its interval, a calendar-year control, a split at the observed peak and a check against constant-price GDP. Reviewed by Peng Longrui.

W2, provincial cross-section (Peng Longrui). The 31 divisions: capital-city PM2.5 against provincial income, the central-heating dummy, industry and urbanisation controls, and the same cross-section repeated for 2015 and 2019. Reviewed by Cui Hengming.

W3, joint. The specification is fixed before either workstream fits anything; the results go into one table and one figure; the interpretation and limitations are written together.

### 3.2  Steps

W1 — national series

- A1  Retrieve D1–D3 programmatically; log URL, date, row count and checksum.
- A2  Build the annual panel; name the interpolated years and the years dropped.
- A3  Fit the quadratic, reporting coefficients, standard errors, t, R², adjusted R² and the turning point.
- A4  Add the calendar year and show whether the quadratic term survives.
- A5  Split at the 2011 peak and compare the two sub-sample correlations.
- A6  Sensitivity: constant-price GDP, 2020 excluded, and the two PM2.5 series compared.
W2 — cross-section

- B1  Assemble the 31 divisions: capital-city PM2.5, provincial income, industry and urban shares.
- B2  Fit the same quadratic, and report it even where the term is insignificant.
- B3  Add the heating-zone dummy and the controls; report the change in R².
- B4  Repeat for 2015 and 2019, to separate a stable result from a single-year artefact.
- B5  Compare the capital city with the provincial mean where several cities are monitored.
W3 — joint

- J1  Fix the sample window, income measure, controls and degree in writing before coding.
- J2  Merge into one table and one figure, keeping the rows that do not support the hypothesis.
- J3  Write the interpretation and limits jointly, and run the Section 4 checklist.
### 3.3  Deliverables

- One reproducible Jupyter notebook (.ipynb) covering W1–W3, run from a clean kernel with outputs kept.
- The tidy city-month panel, the national annual panel and the provincial panel, with the retrieval log.
- A two-panel figure and a results table, plus a written analysis of about 1,500 words.
- A self-assessment rubric, applied by each member to the other's workstream and signed by both.
- A one-page specification sheet, signed by both members before coding starts.
### 3.4  Guides, worksheets and requirements

Three working documents live in the shared folder. The data dictionary lists every variable with its source, unit, missing-value convention and cleaning rule. The retrieval log records the URL, date, row count and checksum of each file. The specification sheet fixes the sample window, income measure, controls and the rule for reporting a turning point before any code is written.

## 4  Criteria for Success

A successful deliverable has five characteristics. It is reproducible: a clean-kernel run regenerates every number and both panels. It is analytically correct: errors, R² and adjusted R² come from the fitted model, and a turning point is reported only when the quadratic term is significant and the peak lies inside the data. It is honest: a null cross-section is written as one, and interpolated years are named. It is interpretable: both figures can be read unaided. It is compliant: 2–5 A4 pages with the required cover fields.

### 4.1  How success will be judged

Judgement uses a weighted rubric, a pass-or-fail checklist and Figure 1 together; each member applies it to the other's workstream first, then both apply it to the merged notebook.

| Criterion | Weight | Evidence used |
|---|---|---|
| Reproducibility | 25% | Clean-kernel run log; retrieval log with checksums |
| Analytical correctness | 30% | Coefficients, errors and t at both scales |
| Honesty of inference | 20% | Null results kept; interpolated years named |
| Interpretability | 15% | Figure 1 read unaided; captions carry n |
| Compliance | 10% | Page count, cover fields, naming, deadline |

The checklist marks each criterion pass or fail, with the line of evidence that settles it.

## 5  Project Collaboration

### 5.1  Division of work

| Activity | Cui Hengming (MC651144) | Peng Longrui (MC649641) |
|---|---|---|
| Question and data sources | Leads; drafts the specification sheet | Reviews; challenges the income measure |
| Data acquisition | National series from D1–D3; keeps the log | Provincial panels 2015/2019/2024; controls |
| Analysis | W1 quadratic, year control, sensitivity | W2 cross-section, controls, stability |
| Figure and table | Drafts panel A and the results table | Drafts panel B and the cross-section rows |
| Writing | Sections 1–2 and the W1 reading | Sections 3.4, 4 and the W2 reading |
| Documentation | Data dictionary and specification sheet | Retrieval log and figure checklist |
| Final check | Runs the checklist; posts the thread | Clean-kernel re-run; signs the rubric |

### 5.2  Ground rules

- The specification is written before the first model is fitted, and every later change is dated.
- No city or year is dropped without a log line saying how many and why.
- Every number comes from the notebook, and every transformation lives in code.
- A result that contradicts the hypothesis stays in the table beside the ones that support it.
- Neither member changes the sample window, the income measure or the degree of the polynomial alone.
- The figure is checked against the checklist before it is shown to anyone else.
### 5.3  Roles

| Role | Holder | Responsibility |
|---|---|---|
| Project coordinator | Cui Hengming (MC651144) | Sets the agenda, keeps both workstreams on one specification, decides when a section is closed |
| Project scribe | Peng Longrui (MC649641) | Maintains the shared log, the data dictionary and the retrieval record; owns the version history |
| Progress tracker | Cui Hengming (MC651144) | Keeps the checklist and the rubric current, flags slips against the weekly cycle in Section 5.4 |
| Project liaison | Peng Longrui (MC649641) | Handles questions to the instructor and the forum postings, and confirms submission requirements |

### 5.4  Working rhythm

One thirty-minute meeting each week with an agenda sent the day before; a written update from each member every Friday on what moved, what is blocked and any change to the specification.

## 6  Preliminary Evidence and Final Visual

### 6.1  How the visual answers the question

The two panels are the two halves of the question, drawn in the same measurement so the answer is visible before any coefficient is read. Panel A turns the hypothesis into a question about the shape of a scatter: the fit rises through the 1990s, peaks near US$5,000 and falls afterwards, and an R² of 0.861 says the quadratic describes most of the annual variation. The shaded band is the 95% interval around the fit, and the bar at the foot puts the turning point between US$4,686 and US$5,313 rather than at one number. The colour is the calendar year, which is why the points march along the curve, and also the weakness: a time-ordered cloud can produce a hump from a common trend.

Panel B drops the time axis: if income ordered pollution across provinces the points would trace the same hump; they do not, and the correlation is −0.05. What separates them is the northern central-heating zone: group means of 62.4 against 46.9 µg/m³, a gap of 15.48 (t = 2.39) explaining about 16% of the cross-sectional variance. A quadratic in income, the same form that bends so sharply over time, explains 3% of it. Read together, the hump describes China's own history and does not order the provinces today.

![Figure 1](fig1_ekc_pair.png)

Figure 1. Economic growth and urban air quality in Mainland China. Panel (A): national annual series 1990–2023 against GDP per capita, with the quadratic fit and its 95% band; the bar at the foot is the 95% interval of the turning point, US$4,686–5,313. Panel (B): provincial cross-section, January 2024 PM2.5 against 2023 income, coloured by heating zone; the dashed rules are the group means.

### 6.2  How stable the turning point is

The peak survives a change of sample: refitting on 1998–2023 and 2005–2023 gives US$4,885 and US$4,323, and on constant 2015 prices US$5,397. Only 2010–2023 fails, because it starts after the peak and leaves the curvature unidentified. Figure 2 puts all six side by side.

![Figure 2](fig2_stability.png)

Figure 2. The turning point under six specifications. Points are the estimated peak, bars the 95% interval from the delta method, the dotted rule US$5,000. Red keeps |t| > 2 on the quadratic term; grey is the window that starts after the peak, where the interval runs past both ends of the axis.

The full project adds what these fits cannot settle: the year control, the split-sample test and two earlier cross-sections.

## 7  References and Data Availability

| ID | Dataset | Provider and link |
|---|---|---|
| D1 | Daily city-level air quality of China since 2014 (PM2.5, PM10, SO2, NO2, O3, CO) | China National Environmental Monitoring Centre, compiled by quotsoft.net: https://quotsoft.net/air/ |
| D2 | PM2.5 air pollution, mean annual exposure | World Bank Open Data: https://data.worldbank.org/indicator/EN.ATM.PM25.MC.M3 |
| D3 | GDP per capita, energy use, urban population share, industry share of GDP | World Bank Open Data: https://data.worldbank.org/indicator/NY.GDP.PCAP.CD |
| D4 | China Statistical Yearbook, Tables 8-17 (city air quality) and 8-13 (regional emissions) | National Bureau of Statistics of China: https://www.stats.gov.cn/sj/ndsj/2024/indexch.htm |
| D5 | Provincial GDP per capita, 2023 (ranking table) | Wikipedia — https://en.wikipedia.org/wiki/List_of_Chinese_administrative_divisions_by_GDP_per_capita |

D1 and D2 are the two required dataset links; D3–D5 are supporting. D1 is redistributed under an open licence, D2 and D3 come from the World Bank under CC BY 4.0, D4 is the statistics yearbook and D5 a Wikipedia table used only for the 2023 ranking.

Grossman, G. M., and Krueger, A. B. (1991). Environmental impacts of a North American Free Trade Agreement. NBER Working Paper 3914. Selden, T. M., and Song, D. (1994). Environmental quality and development: is there a Kuznets curve for air pollution emissions? Journal of Environmental Economics and Management, 27(2), 147–162. Stern, D. I. (2004). The rise and fall of the environmental Kuznets curve. World Development, 32(8), 1419–1439.
