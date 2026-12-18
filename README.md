# Zomato Bangalore Restaurants: Data Cleaning and Exploratory Data Analysis

An end-to-end data cleaning and exploratory analysis of Zomato restaurant listings in Bangalore, using Python.

## Objective
Clean the raw Zomato restaurant data and analyze which factors (location, cuisine, price, online ordering and table booking) influence restaurant ratings and popularity in Bangalore.

## Business Questions
1. Which areas have the most restaurants?
2. Which cuisines are most common?
3. How are ratings distributed?
4. Do online ordering and table booking affect ratings?
5. How does cost relate to ratings?
6. Which areas have the best-rated restaurants?

## Dataset
- Source: Zomato Bangalore Restaurants dataset on Kaggle https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants
- Columns used: name, online_order, book_table, rate, votes, location, rest_type, cuisines, approx_cost (for two people)
- Rows after cleaning: 12,121 rows and 13 columns, and the unrated percentage line should say 25.6%.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Google Colab

## Data Cleaning Summary
| Issue | Fix |
|---|---|
| Exact duplicate rows | Removed |
| Same restaurant repeated across listing categories | Kept one row per restaurant name and location |
| `rate` stored as text (4.1/5, NEW, -) | Converted to numeric; NEW and "-" set to null |
| `cost_for_two` stored as text with commas | Converted to numeric |
| Nulls in cost, rest_type, cuisines, location | Median fill, "Unknown" label, row drop |
| Unrated restaurants | Kept in the data, excluded from rating analysis |
| Long column names | Renamed (for example, cost_for_two) |

## Feature Engineering
- `main_cuisine`: first cuisine listed for each restaurant
- `cuisine_count`: number of cuisines offered
- `price_category`: Budget, Mid-range, Premium, Luxury
- `rating_category`: Poor, Average, Good, Excellent

## Key Insights
1. **Location:** Whitefield has the most restaurants (820), followed by BTM (699). Restaurant activity is concentrated in a few hubs.
2. **Cuisine:** North Indian  is the most common main cuisine (2958 restaurants), well ahead of South Indian and Biryani.
3. **Ratings:** Ratings range from 1.8 to 4.9, and the middle 50% of rated restaurants score between 3.3 and 3.9 (median 3.7). A rating above 4.2 is high for this dataset.
4. **Table booking:** Restaurants with table booking have a clearly higher median rating (4.1) than those without (3.6). Online ordering shows only a small difference.
5. **Cost:** Cost and rating have a weak-to-moderate positive correlation (0.33). Expensive restaurants tend to rate somewhat higher, but many low-cost places also score well. Votes correlate slightly more strongly with rating (0.40), so more popular restaurants tend to rate higher.
6. **Best-rated areas:** Lavelle Road (4.07), St. Marks Road (3.93) and Koramangala 5th Block (3.91) have the highest average ratings among areas with 30 or more restaurants.

### Top Locations
![Top locations](image/top_locations.png)

### Top Cuisines
![Top cuisines](image/top_cuisines.png)

### Rating Distribution
![Top cuisines](image/rating_distribution.png)

### Online Order and Table Booking vs Rating
![Online order and table booking vs rating](image/online_order_table_booking_vs_rating.png)

### Cost vs Rating
![Cost vs rating](image/cost_vs_rating.png)

## Business Recommendations
- New restaurants should consider offering table booking, since it goes with higher ratings (median 4.1 vs 3.6).
- Lavelle Road (52 restaurants) and St. Marks Road (34 restaurants) combine high average ratings with far fewer competitors than the busiest areas like Whitefield (820).
- Koramangala 5th Block combines a high average rating (3.91) with a large number of restaurants (237), so it is a proven but competitive area.
- Price alone does not guarantee a good rating, since the correlation between cost and rating is only 0.33. Quality and consistency matter more than a premium price.

## Limitations
- About 25.6% of restaurants have no rating (mostly new listings), so rating insights cover only rated restaurants.
- The dataset is a snapshot from Kaggle and may not reflect current ratings or prices.

## Repository Contents
- `zomato_cleaning_eda.ipynb`: full cleaning and analysis notebook
- `zomato_cleaned.csv`: cleaned dataset
- `image/`: chart images used in this README

## How to Run
1. Download `zomato_cleaning_eda.ipynb` from this repository.
2. Open it in Google Colab or Jupyter Notebook.
3. Upload the original Kaggle file and run all cells.

## Author
**Elamparithi**
Computer Science student, SASTRA Deemed to be University
GitHub: [nambielamparithi-prog](https://github.com/nambielamparithi-prog)
LinkedIn: https://www.linkedin.com/in/elamparithi-k-0b4a3631a/
