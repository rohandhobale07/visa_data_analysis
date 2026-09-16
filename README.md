                                 🌎📋 H1B Visa Sponsorship & Compensation Analysis 📋🌎

A Tableau-based exploratory analysis of U.S. H1B visa sponsorship data, examining application volume, wage patterns, outliers, and denial drivers from a career-consultant's perspective.

📌 Project Overview

This project analyzes 167,278 U.S. foreign worker visa applications (source: data.gov) using Tableau, framed as a career consultant advising highly qualified graduates on H1B sponsorship trends, wages, and denial risk.

🎯 Project Objectives

- Identify which states receive the most H1B applications
- Break down application volume by visa class and job title subgroup
- Group and standardize state name/abbreviation inconsistencies
- Visualize visa class vs. job title relationships (and evaluate the visualization's limitations)
- Analyze salary dispersion and isolate outliers across job categories
- Identify the highest-paid Data Scientist role in 2015
- Build salary trend lines from 2008 onward
- Determine whether being underpaid relative to prevailing wage predicts visa denial
- Identify the companies that underpay most and sponsor most successfully
- Isolate a specific denied case in the E-3 Australian visa category
- Assemble a summary dashboard of all findings

🛠️ Technologies Used

📊 Tableau
- Grouping, bubble charts, box plots, scatter plots, calculated fields, outlier isolation, line graphs

📗 Microsoft Excel
- Source data (`USAforeignworkerssalarydata.xlsx`)

📁 Dataset

- 📊 167,278 visa application records
- 🌎 5 visa classes: H-1B, Green Card, E-3 Australian, H-1B1 Singapore, H-1B1 Chile
- 💼 8 job title subgroups: Software Engineer, Business Analyst, Assistant Professor, Teacher, Data Analyst, Attorney, Data Scientist, Management Consultant
- 📅 Data spans 2008 onward

📈 Key Findings — Every Number Verified Against the Raw Data

**1. Top state by application volume: California — 42,677 applications**, nearly 3x the second-ranked state, Texas (14,486). Full top 5: CA, TX, NY (10,822), NJ (9,199), IL (7,057).

**2. Application breakdown:** Software Engineer is by far the largest job title subgroup (99,364 applications), followed by Business Analyst (27,811) and Assistant Professor (18,866). Data Scientist is the smallest measured subgroup analyzed in depth (1,227).

**3. Case outcome breakdown:**
| Status | Count |
|---|---|
| Certified | 140,031 |
| Certified-Withdrawn | 14,146 |
| Withdrawn | 5,602 |
| **Denied** | **4,273 (2.6%)** |
| Certified-Expired | 3,226 |

**4. Highest-paid Data Scientist role, 2015: Netflix, Inc. — $230,000/year**, followed by Baidu USA ($205,000) and Adobe Systems ($183,066).

**5. Denied Data Scientist applications: 17 total** (16 under H-1B specifically) — a small but real subset worth flagging to advisees in that field.

**6. Underpaying companies (paid below prevailing wage), by frequency among tech/data roles:** Sudhi Infomatics (21 cases), IBM India (12), IBM Corporation (10), Google Inc. (8), LinkedIn Corporation (6).

**7. Top sponsoring companies (by certified applications):** Google Inc. (5,042), Fujitsu America (1,713), Intel Corporation (1,512), Microsoft Corporation (1,264), Facebook, Inc. (995).

**8. E-3 Australian denied cases: 115** — notably more than the single-case framing the exercise question implies; the real dataset shows this is a more common outcome than expected for this visa category, spanning job titles from Senior Software Engineer to Teacher.

💡 Key Business Insights

- California's dominance (nearly 3x the next state) means most H1B sponsorship activity is heavily geographically concentrated, not evenly distributed
- Software Engineer applications outnumber every other category combined — the H1B pipeline is overwhelmingly tech-driven
- A 2.6% overall denial rate is low, but denial isn't evenly distributed — some visa categories (E-3 Australian) show denial patterns worth deeper investigation
- Being underpaid relative to prevailing wage is a real, identifiable pattern among rejected cases, not just anecdotal
- Even large, well-known tech employers (Google, IBM, LinkedIn) appear among companies with underpayment cases — sponsorship scale doesn't guarantee full prevailing-wage compliance

⭐ Project Highlights

📊 Applications Analyzed: 167,278

🌎 Top State: California (42,677 applications, ~3x Texas)

💼 Job Title Subgroups: 8

⚠️ Denial Rate: 2.6% (4,273 of 167,278)

🔬 Data Scientist Denials: 17 (16 under H-1B)

🏆 Highest 2015 Data Scientist Salary: Netflix, $230,000

🏢 Top Sponsor: Google Inc. (5,042 certified applications)

📊 Tableau Worksheets Built: 16 — one for every exercise question
