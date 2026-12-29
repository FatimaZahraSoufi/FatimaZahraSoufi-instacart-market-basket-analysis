 ## instacart-market-basket-analysis

 # Beyond Bananas: Which Grocery Associations Are Actually Useful?
 
Market basket analysis of the Instacart dataset: which products are bought together,
and which associations are useful for recommendations?
![The Grocery Graph](visuals/05_network.png)

## Question
If an online grocer wants to suggest add-ons, which association rules are useful,
and which are just obvious?

## Data
Instacart Online Grocery Basket Analysis (Kaggle): 3.4M orders. One row = one product in one order.

- Read the 32M-row `order_products__prior.csv` in 1M-row chunks (memory-safe)
- Kept 10% of orders using `order_id % 10 == 0`, which keeps every basket complete
- Kept the 500 most frequent products, then sampled 50,000 baskets
- Final table: 50,000 baskets x 500 products (True/False)

## Method
FP-Growth (same itemsets as Apriori, but faster) with minimum support 0.3% and itemsets of up to
3 products. Rules were kept at lift >= 1.2. Result: 871 itemsets, 700 rules, 320 unique product pairs.
Each pair was labeled same aisle, same department or cross-department using the Instacart
aisle and department tables.

## Findings
1. **The strongest links are same-shelf pairs.** 7 of the top 10 pairs by lift share an aisle,
   led by Greek yogurt flavors (lift 40.4) and sparkling water flavors (10.5 to 17.2).
2. **Cross-aisle links look like recipes.** Limes go with cilantro and jalapeno (lift 5.1 to 5.5),
   consistent with salsa or guacamole. This is an interpretation: the data shows co-purchase, not intent.
3. **Associations stay close to home.** 266 of 320 pairs (83%) are within one department.
4. **Organic and regular versions replace each other.** Banana and Bag of Organic Bananas have a lift of 0.0.
5. **The rules hold up.** Mean confidence was 12.2% on 40,000 training baskets and 12.1% on
   10,000 unseen ones; 88% of rules kept at least 80% of their confidence.

![Top rules](visuals/03_top_rules_lift.png)
![Rule types](visuals/04_rule_types.png)
![Validation](visuals/09_validation.png)

## Recommender prototype
A cart goes in, and suggestions come out of the rules. For example,
`recommend(['Limes'])` suggests cilantro, jalapeno peppers and red onion.

## Limitations
- Only the top 500 products and a 50,000-basket sample were analyzed
- Association is not causation
- Product versions (`Bunched Cilantro`, `Organic Cilantro`) count as separate items
- The recommender was checked by hand on example carts, not scored with a hit-rate test
- Weekday labels in the order-time chart assume 0 = Sunday (undocumented in the dataset)

## Run it
1. Download the [Instacart dataset]((https://www.kaggle.com/datasets/yasserh/instacart-online-grocery-basket-analysis-dataset)) from Kaggle.
2. Put `orders.csv`, `order_products__prior.csv`, `products.csv`, `aisles.csv` and
   `departments.csv` in `data/raw/`.
3. Install the libraries: `pip install -r requirements.txt`
4. Open `notebooks/market_basket_analysis.ipynb` and run all cells from top to bottom.
   The data is read in chunks, so about 8 GB of RAM is enough.

## Author
Fatima Zahra Soufi 
