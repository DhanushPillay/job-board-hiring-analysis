# Job board applications: three questions

Data analyst work sample for the Priberry Data Analyst Intern role. It analyses synthetic job-board applications from July to September 2026. The manager-facing answers are in `manager_note.md`; the notebook has the full working.

## What is here

| File | What it is |
|---|---|
| `analysis.ipynb` | Cleaning, validation, all three answers, statistical checks and the chart. Runs top to bottom. |
| `data/job-board-applications.csv` | Original dataset, unchanged (1,206 rows). |
| `data/cleaned_applications.csv` | Output of the cleaning steps (1,200 rows). |
| `charts/shortlist_by_steps.png` | The one chart: shortlist rate by steps completed, with 95% confidence intervals. |
| `manager_note.md` | The ~200-word note to the manager. |
| `requirements.txt` | Pinned library versions used. |

## Run it again

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace analysis.ipynb
```

If `jupyter` is not on your PATH, run `python -m nbconvert --to notebook --execute --inplace analysis.ipynb`. Or open `analysis.ipynb` in Jupyter or Colab and run all cells from the top. Tested with Python 3.13.5.

Run from the repository root. The notebook reads the CSV from `data/` and rewrites the cleaned CSV and the chart in place, with no manual steps. The final cell checks the headline calculations against the cleaned data. Those checks are tied to this dataset; if the input changes, the manager note and this file have to be reconciled by hand.

## Cleaning

| Issue found | Rows | What was done |
|---|---:|---|
| Exact duplicate rows (same `application_id` twice) | 6 | Dropped, leaving 1,200 unique applications |
| `work_mode` with capitals or a hyphen (`On-site`, `Hybrid`, `Remote`) | 9 | Lowercased; `-` replaced with `_` |
| Blank `source` | 15 | Kept as `unknown`; not guessed |
| Blank `days_to_first_reply` | 234 cleaned (236 in raw) | Kept as missing: no reply recorded, not 0 days |

Dates (1 July to 30 September 2026), stipends (0 to 40,000), steps (0 to 4), yes/no flags and funnel order were otherwise clean; reply times run from 1 to 32 days, so there are no negative values.

Two of the six duplicate rows had blank reply times, which is why the raw file has 236 blanks and the cleaned file has 234. Rows `A100474` and `A101027` match on every field except `application_id`; they are kept as two applications (dropping one moves no headline number).

## Definitions

| Term | Meaning |
|---|---|
| Paid / unpaid | `stipend_inr_month` above 0 / equal to 0 |
| All four steps | `steps_done` = 4 |
| No reply recorded | `days_to_first_reply` is blank |
| Hire rate | hires / applications, per 100 applications |
| Recorded reply | `days_to_first_reply` is not blank |

## Headline answers

1. **Source.** Referral has the highest observed hire rate: 10.74 per 100 (13 of 121; 95% CI 6.4–17.5), ahead of email 8.12, search 5.69, college 3.37 and social 2.33. Search brings the most total hires (25). Referral's lead over email is not statistically clear (pairwise p = 0.45). Role leaders vary: referral in Design (3/13) and Marketing (4/18); email in Software (5/44); search in Data (6/81) and Finance (1/34); college in Operations (3/15). 7 of the 30 known role-source cells have under 20 applications.
2. **Steps.** Applications with all four steps recorded are shortlisted 48.39% of the time (195 of 403) versus 9.28% (74 of 797) with fewer: a gap of 39.10 percentage points (95% CI 33.8–44.4; about 5.2x). This is an association; the data does not show whether steps come before or after screening.
3. **Paid vs unpaid.** Among applications with a recorded reply, paid roles average 3.22 days (median 3) versus 7.62 days (median 7) for unpaid. No reply is recorded for 13.08% of paid applications (96 of 734) versus 29.61% of unpaid ones (138 of 466), a gap of 16.5 percentage points. The gap holds in each month and each role, and is large enough to act on: 59.0% of unpaid applications were not answered within seven days, against 16.3% of paid ones. The recommendation is a pilot seven-day first-reply target for unpaid roles, reviewed weekly.

## Limitations

- Synthetic data and observational comparisons: associations, not causes.
- Blank reply times (236 in raw, 234 cleaned) mean no reply was recorded, not that the applicant never heard back. The extract date and follow-up window are not supplied, so late applications may still be pending; applications from 23 September onward are not much more likely to be blank.
- Reply-time averages use only recorded replies; no-reply shares use all applications.
- 15 missing sources are kept as `unknown` (0 hires). If all 15 were referral and none hired, referral would still lead email (9.56 vs 8.12 per 100).
- 7 of the 30 known role-source cells have under 20 applications (all 6 `unknown` cells are also under 20, one empty); Finance has one hire in total, so single role-level rates are noisy.
- 74 applicants were shortlisted with fewer than 4 steps (14 hired), so steps are a strong marker, not a strict rule.
- Source mix is similar across roles (chi-square p = 0.57), and the paid/unpaid gap holds within every role category, so those mixes do not explain the headline patterns.

## Tools and AI disclosure

Built with Python 3.13 (pandas, numpy, matplotlib, scipy) in Jupyter. An AI coding assistant drafted the code and text. The author reviewed the final notebook, ran it end to end, and checked every number against the cleaned data.
