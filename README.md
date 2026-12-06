# Student Performance EDA and Duka Board Visual Report

Week 4 assignment: Exploratory Data Analysis and data storytelling.

## Two engagements

1. **County education office (`student_eda.ipynb`).** Which learners are most at risk, and what is associated with better results? 1,200 synthetic students (seed 55). Five EDA steps (Structure, Univariate, Bivariate, Multivariate, Hypotheses) followed by Findings, Recommendations and Limitations.
2. **Duka Electronics board (`board_report.ipynb`).** A one-page visual report and a live dashboard for the H1 2026 review. 1,000 synthetic orders (seed 2026).

## Repository contents

| Path | What it is |
|---|---|
| `generate_data.py` | Both dataset generators, unchanged (seed 55 and seed 2026) |
| `student_eda.ipynb` | Engagement 1 analysis |
| `board_report.ipynb` | Engagement 2: storyboard, chart code, makeover, Board Summary |
| `figures/` | EDA charts, `before.png`, `after.png`, dashboard screenshots |
| `reports/duka_board_report.png` | The one-page board report |
| `dashboard.md` | Looker Studio link and screenshots |
| `requirements.txt` | Libraries used |

## How to run

```bash
pip install -r requirements.txt jupyter
python generate_data.py          # writes student_performance.csv and duka_sales.csv
jupyter nbconvert --to notebook --execute --inplace student_eda.ipynb board_report.ipynb
```

Each notebook also regenerates the data itself if the CSV is missing. Restart the kernel and run all cells to reproduce every output.

## Five key EDA insights

1. **99 of 1,200 students (8.2%) are At Risk** (average score below 60); 56% are Meeting and 36% are Exceeding.
2. **Study time is the strongest driver of results** (r = 0.70). Each extra weekly hour is associated with about 2.1 more marks (R² = 0.50). 21% of the lowest study-hours quartile are At Risk, against 0.3% of the top quartile.
3. **Attendance matters, but less** (r = 0.36). 24% of Low-attendance students (70% or below) are At Risk against 2.6% of High-attendance students.
4. **Private-school students score 5.5 marks higher** (76.0 vs 70.5). The gap holds in every attendance band and study-hour quartile, although both groups attend and study almost equally, so it is associated with school type but the data cannot say why.
5. **County and gender explain very little.** Nairobi has the highest At Risk share (9.2%) and Nakuru the lowest (6.4%), a difference within sampling noise; girls average 72.1 and boys 71.9.

**Recommendations:** target learners by behaviour (low study time, attendance of 70% or less) rather than by county or gender, and pilot supervised study support for public-school learners with a comparison group so its effect can be measured.

## One-page board report

![Duka Electronics H1 2026 board report](reports/duka_board_report.png)

Chart makeover: `figures/before.png` (default Matplotlib) and `figures/after.png` (redesigned). The reasons for each change are in `board_report.ipynb`.

## Board Summary

Duka Electronics earned KES 71.8 million in the first half of 2026 from 1,000 orders. Nairobi is our anchor, bringing in 36% of revenue, and laptops are our biggest product at 58%. Monthly revenue peaked in April at KES 13.5 million and was 19% lower in June, although June's figure stops at 29 June. The slowdown is concentrated: Mombasa and Nakuru each lost about a quarter of their revenue between the first and second quarters, while Eldoret grew by 50%, Kisumu by 17% and Nairobi by 9%. The typical order is worth KES 45,000, while a few big orders lift the average to KES 71,792. Online orders are worth about the same as in-store orders, so growing online sales adds revenue without shrinking the basket. We recommend that the second-half budget first goes to recovering Mombasa and Nakuru, then to growing online sales, after we find out why those two branches slowed.

## Dashboard

See [dashboard.md](dashboard.md) for the public Looker Studio link and screenshots.
