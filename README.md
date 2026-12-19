# Restaurant Data Analysis

Exploratory analysis of 9,551 restaurant listings across 15 countries using Python, pandas, Matplotlib, and Seaborn. The notebook examines cuisine availability, city coverage, price bands, delivery, ratings, votes, and table booking.

## Run the project

```bash
git clone https://github.com/anil-yadav06/Restaurant-Data-Analysis.git
cd Restaurant-Data-Analysis
python -m pip install -r requirements.txt
jupyter notebook Restaurant_Data_Analysis.ipynb
```

Run the notebook from top to bottom. It reads [Dataset.csv](Dataset.csv), regenerates [Cleaned_Dataset.csv](Cleaned_Dataset.csv), and saves charts under `images/`. The cleaned file keeps all 9,551 rows and replaces nine missing cuisine values with `Unknown`. Zero ratings are kept in the CSV but excluded from rating averages and rating-based comparisons.

## Key findings

| Question | Finding |
| --- | --- |
| Which cuisines are most listed? | North Indian (3,960), Chinese (2,735), and Fast Food (1,986). A listing can count toward multiple cuisines. |
| Where are listings concentrated? | New Delhi has the most listings by city. India accounts for 8,652 of the 9,551 rows, so pooled results are not representative of the global restaurant market. |
| What is the most common price band? | Band 1, with 4,444 listings (46.53%). |
| How many offer online delivery? | 2,451 listings (25.66%). |
| How do ratings compare by delivery status? | Among rated listings, delivery averages **3.38** (n=2,355) vs. **3.47** without delivery (n=5,048) across all countries. In India, the figures are **3.37** (n=2,327) vs. **3.34** (n=4,186). |
| How does table booking vary by price band? | Fewer than 1% of listings in band 1 offer table booking, compared with about 47% in band 4. |

The notebook also examines repeat restaurant names as a proxy for chain presence, and the association between votes and ratings. These comparisons describe the listings in the dataset; they do not show that delivery, price, or booking availability causes different ratings or vote counts.

## Chart previews

| Cuisine availability | Restaurant count by city |
| --- | --- |
| ![Top three cuisines by listing count](images/top_cuisines.png) | ![Top cities by listing count](images/city_analysis.png) |
| **Price bands** | **Online delivery availability** |
| ![Distribution of listings by price band](images/price_range_distribution.png) | ![Share of listings with online delivery](images/online_delivery_analysis.png) |

## Author

[Anil Yadav](https://github.com/anil-yadav06) · B.E. Artificial Intelligence & Data Science, Mumbai University
