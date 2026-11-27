# Cyber Breach Risk: What Should a Cyber Underwriter Ask About First?

**Tools:** Python (pandas, matplotlib), nested JSON processing, Jupyter

## The question

Cyber insurance applications are short, and underwriters have limited time per account. I wanted to know:

> Based on real reported breaches, which risks show up most often, which ones cause the biggest losses, and what does that mean for the questions an underwriter should weigh most?

## The data

The [VERIS Community Database (VCDB)](https://github.com/vz-risk/VCDB), an open collection of about 11,000 publicly reported security incidents. Each incident is coded in the VERIS framework: who did it (actor), how (action), what was hit (asset), and what was exposed (attribute). It is the same framework behind the Verizon Data Breach Investigations Report.

It arrives as one large nested JSON file, not a tidy table.

## What was messy, and what I did about it

| Problem | What I found | Decision |
|---|---|---|
| Nested JSON | One incident can have several actions and actors | Flattened to one row per incident, kept lists where needed, then grouped each incident into one primary cause |
| One victim dominates | The U.S. Department of Veterans Affairs is 873 incidents (7.9% of the file) from bulk coded logs | Removed from comparisons so it would not distort the public sector numbers |
| Two size scales mixed together | Some rows say "1001 to 10000," others just say "Large" or "Small" | Mapped both onto Small (under 1,000 employees), Large, or Unknown |
| Uneven coverage by year | Volunteers code incidents in batches, so yearly counts swing wildly | Never compared raw counts across years. Only compared shares within a year |
| A batch import hiding in the trend | 2023 shows ransomware in 98% of incidents | Traced it: 641 of the 764 incidents for 2023 cite one article listing ransomware victims. Excluded 2023 from the trend line |
| Extreme skew in records exposed | Median 2,584 records, mean 15.7 million | Used medians and the 90th percentile instead of averages |

The 2023 issue is the one I am most glad I caught. Plotted without checking, the chart would have said ransomware is behind almost every breach.

## What I found

**1. Attacks lead, but employee error is a close second.**

![Incident causes](images/incident_causes.png)

Of 10,115 confirmed incidents, 47% were external attacks (hacking, malware, phishing). But 19% were plain employee mistakes like misdelivered email, publishing errors, and misconfigured systems. Another 16% were insiders misusing access. An application that only asks about firewalls and antivirus misses a big piece of the picture.

**2. Ransomware grew from almost nothing to a major threat.**

![Ransomware trend](images/ransomware_trend.png)

Ransomware went from under 1% of coded incidents in 2013 to 23% in 2020 and 36% in 2021. (The 2021 figure rests on only 118 coded incidents, so I treat it as directional.)

**3. Every industry fails differently.**

![Industry mix](images/industry_mix.png)

* **Education and Information:** over 70% external attacks.
* **Healthcare:** the most evenly split. Errors, insiders, and physical loss each make up about a quarter. One caution: U.S. healthcare organizations are legally required to report breaches of patient data, so more of their incidents become public. Some of healthcare's high volume is reporting, not just risk.
* **Retail:** physical theft and loss is 37%, the highest of any industry.

**4. A small number of breaches create almost all the exposure.**

![Records by cause](images/records_by_cause.png)

The largest 1% of incidents account for 89% of all records exposed. External attacks have a median of 22,000 records per incident, compared with about 1,900 for employee error and 120 for insider misuse. That is the classic insurance pattern of frequent small losses and rare catastrophic ones.

**5. Most breaches are found by someone else.** About 77% of external attacks and 78% of employee errors were discovered by an outside party, not the victim. Physical loss is the exception: 69% are found internally, because people notice when a laptop is missing.

## What this means for underwriting

1. **Weight attack controls most heavily for severity.** Multifactor authentication, patching, and backups address the cause that drives the largest losses.
2. **Do not skip the "boring" questions.** Email data loss prevention, access reviews, and employee training address a third of incidents (errors plus insider misuse).
3. **Ask industry specific questions.** Retail should be asked about point of sale and device security. Healthcare should be asked about access controls and staff error.
4. **Ask how they would know.** Since most breaches are found by outsiders, logging and monitoring questions tell you how long a breach might run before anyone notices.
5. **Price for the tail.** With 1% of events driving almost all records exposed, limits and aggregation matter more than average loss.

## Limitations

* VCDB contains **publicly reported** incidents only. It overrepresents industries with disclosure laws and undercounts small businesses that never make the news.
* Records exposed stands in for cost. The file has dollar loss figures for fewer than 400 incidents, too few to analyze reliably.
* Grouping each incident into one primary cause simplifies multi step attacks.

## Repo contents

```
cyber_breach_analysis.ipynb     full walkthrough with code and output
data/vcdb_raw.json              original VCDB export
data/vcdb_incidents_flat.csv    flattened, cleaned table
data/summary.csv                headline numbers
images/                         charts used above
```

## How to run

```
pip install pandas numpy matplotlib jupyter
jupyter notebook cyber_breach_analysis.ipynb
```

Data source: VERIS Community Database, vz-risk/VCDB on GitHub.

## About me

I'm Kimberly Dugger, a licensed P&C and personal lines insurance professional finishing a B.S. in Information Technology (Cybersecurity concentration, Data Analytics minor) at Southern New Hampshire University. I'm especially interested in cyber insurance, where underwriting meets security. [LinkedIn](https://www.linkedin.com/in/kimberlydugger)
