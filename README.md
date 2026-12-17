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
- Rows after cleaning: 12,121 rows and 13 columns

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
1. **Location:** Whitefield has the most restaurants (820), followed by BTM (700). Restaurant activity is concentrated in a few hubs.
2. **Cuisine:** North Indian  is the most common main cuisine (4,000 restaurants), well ahead of South Indian and Briyani.
3. **Ratings:** Most rated restaurants score between about 4.0 and 4.5+, so ratings are generally favorable.
4. **Table booking:** Restaurants with table booking have a clearly higher median rating (about 4.1) than those without (about 3.7). Online ordering shows only a small difference.
5. **Cost:** Cost and rating have a moderate positive correlation (0.40). Expensive restaurants tend to rate higher, but many low-cost places also score well.
6. **Best-rated areas:** Lavelle Road (4.17), St. Marks Road (4.08) and Koramangala 5th Block (4.07) have the highest average ratings among areas with 50 or more restaurants.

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
- New restaurants should consider offering table booking, since it goes with higher ratings.
- Lavelle Road and St. Marks Road combine high ratings with fewer competitors than the busiest areas.
- Koramangala 5th Block is a proven high-rating area, but it is crowded.
- Price alone does not guarantee a good rating, so quality and consistency matter more than a premium price.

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
