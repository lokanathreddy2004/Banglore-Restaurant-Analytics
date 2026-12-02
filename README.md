# Food Delivery & Restaurant Analytics: Bangalore

An analytics project for a client planning to open a new restaurant in Bangalore. It uses restaurant data to answer one question: **which cuisine, price point and services give a new restaurant the best chance of a high rating?**

**Live dashboard:** https://YOUR-USERNAME.github.io/food-delivery-restaurant-bangalore/

## Business questions

1. Which cuisines are most common, and which are rated highest?
2. Does a higher cost for two mean a better rating?
3. Do restaurants with online ordering rate higher than those without?
4. Does table booking improve ratings?
5. Which areas are the most crowded?

## Dataset

- Source: [Zomato Bangalore Restaurants](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants) on Kaggle
- Key columns: `name`, `location`, `rate`, `approx_cost(for two people)`, `online_order`, `book_table`, `cuisines`

> **Note:** The dashboard in this repository uses 900 synthetic restaurants shaped like this dataset, so its numbers are for demonstration only. The notebook workflow below produces the real findings.

## Approach

1. **Load and inspect:** check shape, data types and missing values.
2. **Clean:**
   - Convert `rate` from text such as "4.1/5" to a number.
   - Remove "NEW" and "-" ratings.
   - Remove commas from costs and convert them to numbers.
   - Drop duplicate restaurants.
3. **Engineer features:** take the primary cuisine and create cost bands (under 250, 250-499, 500-799, 800+).
4. **Analyse:** group by cuisine, area, cost band, online ordering and table booking, then compare average ratings.
5. **Visualise:** build the charts and dashboard.
6. **Recommend:** summarise the best cuisine, price band and services for the client.

## Dashboard

An interactive page built with HTML, JavaScript and Chart.js:

- Summary cards: restaurants, average rating, average cost, share taking online orders
- Charts: common cuisines, rating by cuisine, rating by cost band, effect of online ordering and table booking
- Area filter and an auto-written recommendation

## Tools

Python, Pandas, NumPy, Matplotlib, Excel, Git, Chart.js

## Run locally

```bash
git clone https://github.com/YOUR-USERNAME/food-delivery-restaurant-bangalore.git
cd food-delivery-restaurant-bangalore
```

Open `index.html` in any browser.

## Next steps

- Add the Pandas notebook with the real Kaggle analysis
- Replace the synthetic data in the dashboard with the cleaned CSV results
- Add review text analysis for the most popular dishes

## Author

Lokanath Reddy
