# Data portfolio

I’d start with the [Olist order funnel](./Project1%20%28E-commerce%20Funnel%2C%20Cohorts%20%26%20KPI%20Dashboard%29/insights_report.md). Of 99,441 orders placed, 96,478 reached delivery. That’s about 97%. In the [customer analysis](./Project2%20%28Customer%20Segmentation%29/segmentation_report.md), roughly 97% of customers bought only once during the observation period.

The same percentage tells two different stories. Most orders made it to the customer. Far fewer customers came back. That’s why I look at fulfillment by order and retention by customer.

## E-commerce and recommendations

| Question | Where I worked through it |
| --- | --- |
| Where do orders drop out, and when do customers return? | [Order funnel and cohort analysis](./Project1%20%28E-commerce%20Funnel%2C%20Cohorts%20%26%20KPI%20Dashboard%29/) · [SQL queries](./Project1%20%28E-commerce%20Funnel%2C%20Cohorts%20%26%20KPI%20Dashboard%29/queries/) |
| How do customer groups change when I switch from scoring rules to clustering? | [Recency, frequency and monetary value vs. K-means](./Project2%20%28Customer%20Segmentation%29/) |
| How should a movie with a few high ratings rank against one with thousands of reviews? | [MovieLens weighted-rating baseline](./Project3%20%28MovieLens%20Recommender%29/movielens_analysis.ipynb) |
| Can purchase history identify similar products? | [Olist popularity baseline and sparse matrix factorization](./Project3%20%28Olist%20Recommender%20-%20Bonus%29/recommendation_engine.ipynb) |
| What do customers mention in low-rated reviews? | [Portuguese review text and topic modeling](./Project4%20%28Sentiment%20Analysis%29/sentiment_analysis.ipynb) |

## Experiments and causal inference

I keep these three projects in separate repositories so each has its own data setup, analysis and reports.

- [Experiment Lab](https://github.com/yyzquwu/experiment-lab) asks whether I’d trust an A/B test result. I check assignment balance, estimate detectable effects and compare rules for stopping early.
- [Job training and earnings](https://github.com/yyzquwu/causal-inference-jobs-training) uses the LaLonde data to compare matching, weighting and doubly robust estimates. I check how much the treated and comparison groups overlap.
- [Uplift modeling](https://github.com/yyzquwu/uplift-modeling-criteo) looks at who benefits from an intervention. I compare targeting policies at different budgets and check how stable the rankings are across splits.

## Running the notebooks

For the Olist projects, download the [Brazilian e-commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), set `DATA_PATH` in the [SQLite loader](./Project1%20%28E-commerce%20Funnel%2C%20Cohorts%20%26%20KPI%20Dashboard%29/load_to_sqlite.py) to the folder containing the CSV files, and run `python load_to_sqlite.py` from that project’s folder. Point the notebooks at the resulting `olist.db`. Some paths still use an earlier folder name.

For [MovieLens](https://grouplens.org/datasets/movielens/), put `movies.csv` and `ratings.csv` in a `data/` folder beside the notebook. Keep any local credentials out of Git.
