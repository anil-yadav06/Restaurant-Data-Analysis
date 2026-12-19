# Restaurant Data Analysis

Exploratory analysis of 9,551 restaurant listings across 15 countries using Python, pandas, Matplotlib, and Seaborn. The [analysis notebook](Restaurant_Data_Analysis.ipynb) examines cuisine availability, city coverage, price bands, delivery, ratings, votes, and table booking.

## Run the project

```bash
git clone https://github.com/anil-yadav06/Restaurant-Data-Analysis.git
cd Restaurant-Data-Analysis
python -m pip install -r requirements.txt
jupyter notebook Restaurant_Data_Analysis.ipynb
```

Run the notebook from top to bottom in the cloned project folder. It reads [Dataset.csv](Dataset.csv) and overwrites the local copy of [Cleaned_Dataset.csv](Cleaned_Dataset.csv) and any existing charts it generates under `images/`.

The cleaned file retains all 9,551 listings and fills nine missing cuisine values with `Unknown`. The **2,148** zero ratings mark unrated listings and remain in the CSV. Rating averages and comparisons use the **7,403** listings with a positive rating; listing counts and delivery shares still use all rows.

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
