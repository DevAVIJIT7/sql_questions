# 100 Intermediate & Advanced PostgreSQL Practice Questions — Olist

Each exercise includes a question, a runnable PostgreSQL solution, and a short explanation. Try the question before reading its answer.

## Assumed schema

The queries use the common Olist table names below (rename them if your installation differs):

- `orders`: order_id, customer_id, order_status, order_purchase_timestamp, order_approved_at, order_delivered_carrier_date, order_delivered_customer_date, order_estimated_delivery_date
- `customers`: customer_id, customer_unique_id, customer_zip_code_prefix, customer_city, customer_state
- `order_items`: order_id, order_item_id, product_id, seller_id, shipping_limit_date, price, freight_value
- `order_payments`: order_id, payment_sequential, payment_type, payment_installments, payment_value
- `order_reviews`: review_id, order_id, review_score, review_creation_date, review_answer_timestamp
- `products`: product_id, product_category_name, product_weight_g, product_length_cm, product_height_cm, product_width_cm
- `sellers`: seller_id, seller_zip_code_prefix, seller_city, seller_state
- `category_translation`: product_category_name, product_category_name_english

## Conventions

Revenue means item price excluding freight, on delivered orders unless stated otherwise. Customer identity is `customer_unique_id`, not `customer_id`. Dates are interpreted in the stored timestamp timezone. Use `NULLIF` to protect divisions. Order items, payments and reviews can each have multiple rows per order; aggregate before joining them to avoid fan-out. Results depend on the data loaded. No fixed date range is assumed.

## Contents

- Questions 1–52: Intermediate
- Questions 53–100: Advanced

## Intermediate

### 1. Find monthly delivered merchandise revenue.

**SQL answer**

```sql
SELECT date_trunc('month', o.order_purchase_timestamp) AS month, sum(i.price) AS revenue
FROM orders o JOIN order_items i USING (order_id)
WHERE o.order_status = 'delivered' GROUP BY 1 ORDER BY 1;
```

**Explanation:** Group item prices by purchase month; freight is excluded.

### 2. Segment customers by delivered spending: Platinum >5000, Gold 2000–5000, Silver 500–<2000, Bronze <500.

**SQL answer**

```sql
WITH spend AS (
 SELECT c.customer_unique_id, sum(i.price) AS total_spending
 FROM customers c JOIN orders o USING (customer_id)
 JOIN order_items i USING (order_id)
 WHERE o.order_status='delivered' GROUP BY 1
)
SELECT *, CASE WHEN total_spending>5000 THEN 'Platinum'
 WHEN total_spending>=2000 THEN 'Gold' WHEN total_spending>=500 THEN 'Silver'
 ELSE 'Bronze' END AS category FROM spend;
```

**Explanation:** Aggregate at unique-customer level before applying thresholds.

### 3. Find monthly delivered order count and average merchandise value per order.

**SQL answer**

```sql
WITH v AS (
 SELECT o.order_id, date_trunc('month',o.order_purchase_timestamp) AS month, sum(i.price) AS amount
 FROM orders o JOIN order_items i USING(order_id)
 WHERE o.order_status='delivered' GROUP BY 1,2
)
SELECT month,count(*) AS orders,avg(amount) AS aov FROM v GROUP BY 1 ORDER BY 1;
```

**Explanation:** Calculate each order's value first so multi-item orders are not overcounted.

### 4. Find the top five product categories by delivered revenue.

**SQL answer**

```sql
SELECT p.product_category_name,sum(i.price) AS revenue
FROM orders o JOIN order_items i USING(order_id) JOIN products p USING(product_id)
WHERE o.order_status='delivered' GROUP BY 1 ORDER BY revenue DESC LIMIT 5;
```

**Explanation:** Rank category totals, not individual item prices.

### 5. Find customers with at least three delivered orders.

**SQL answer**

```sql
SELECT c.customer_unique_id,count(*) AS orders
FROM customers c JOIN orders o USING(customer_id)
WHERE o.order_status='delivered' GROUP BY 1 HAVING count(*)>=3 ORDER BY orders DESC;
```

**Explanation:** Use the stable customer identifier across orders.

### 6. Find orders whose merchandise total exceeds 1000.

**SQL answer**

```sql
SELECT order_id,sum(price) AS merchandise
FROM order_items GROUP BY 1 HAVING sum(price)>1000;
```

**Explanation:** Filter grouped order totals with HAVING.

### 7. Find monthly revenue growth percentage.

**SQL answer**

```sql
WITH m AS (
 SELECT date_trunc('month',o.order_purchase_timestamp) AS month,sum(i.price) AS revenue
 FROM orders o JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1
), x AS (SELECT *,lag(revenue) OVER(ORDER BY month) AS prev FROM m)
SELECT *,100.0*(revenue-prev)/nullif(prev,0) AS growth_pct FROM x ORDER BY month;
```

**Explanation:** LAG compares the previous observed month; missing months are not filled.

### 8. Find the highest-revenue seller in each state, including ties.

**SQL answer**

```sql
WITH s AS (
 SELECT s.seller_state,i.seller_id,sum(i.price) AS revenue
 FROM sellers s JOIN order_items i USING(seller_id) JOIN orders o USING(order_id)
 WHERE o.order_status='delivered' GROUP BY 1,2
), r AS (SELECT *,dense_rank() OVER(PARTITION BY seller_state ORDER BY revenue DESC) AS rk FROM s)
SELECT * FROM r WHERE rk=1;
```

**Explanation:** DENSE_RANK preserves ties within each seller state.

### 9. Find the three most expensive items in each category.

**SQL answer**

```sql
WITH r AS (
 SELECT p.product_category_name,i.order_id,i.order_item_id,i.price,
 row_number() OVER(PARTITION BY p.product_category_name ORDER BY i.price DESC,i.order_id,i.order_item_id) AS rn
 FROM order_items i JOIN products p USING(product_id)
)
SELECT * FROM r WHERE rn<=3;
```

**Explanation:** ROW_NUMBER gives exactly three rows per category where available.

### 10. Find customers whose first order was delivered.

**SQL answer**

```sql
WITH r AS (
 SELECT c.customer_unique_id,o.order_id,o.order_status,
 row_number() OVER(PARTITION BY c.customer_unique_id ORDER BY o.order_purchase_timestamp,o.order_id) AS rn
 FROM customers c JOIN orders o USING(customer_id)
)
SELECT * FROM r WHERE rn=1 AND order_status='delivered';
```

**Explanation:** Rank all orders before filtering the first order's status.

### 11. Find the time between consecutive purchases per customer.

**SQL answer**

```sql
SELECT c.customer_unique_id,o.order_id,o.order_purchase_timestamp,
 o.order_purchase_timestamp-lag(o.order_purchase_timestamp) OVER(
 PARTITION BY c.customer_unique_id ORDER BY o.order_purchase_timestamp,o.order_id) AS gap
FROM customers c JOIN orders o USING(customer_id) WHERE o.order_status='delivered';
```

**Explanation:** LAG retrieves the previous delivered purchase timestamp.

### 12. Find the next order date for each customer.

**SQL answer**

```sql
SELECT c.customer_unique_id,o.order_id,o.order_purchase_timestamp,
 lead(o.order_purchase_timestamp) OVER(PARTITION BY c.customer_unique_id ORDER BY o.order_purchase_timestamp,o.order_id) AS next_purchase
FROM customers c JOIN orders o USING(customer_id);
```

**Explanation:** LEAD returns the next row's timestamp, or NULL for the last.

### 13. Calculate cumulative monthly delivered revenue.

**SQL answer**

```sql
WITH m AS (
 SELECT date_trunc('month',o.order_purchase_timestamp) AS month,sum(i.price) AS revenue
 FROM orders o JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1
)
SELECT *,sum(revenue) OVER(ORDER BY month ROWS UNBOUNDED PRECEDING) AS running_revenue FROM m ORDER BY month;
```

**Explanation:** A cumulative window adds each month's revenue to prior months.

### 14. Find each category's percentage of total delivered revenue.

**SQL answer**

```sql
WITH c AS (
 SELECT p.product_category_name,sum(i.price) AS revenue
 FROM orders o JOIN order_items i USING(order_id) JOIN products p USING(product_id)
 WHERE o.order_status='delivered' GROUP BY 1
)
SELECT *,100.0*revenue/nullif(sum(revenue) OVER(),0) AS pct FROM c ORDER BY revenue DESC;
```

**Explanation:** The window total provides the denominator across categories.

### 15. Find customers whose spending exceeds the average customer spending.

**SQL answer**

```sql
WITH c AS (
 SELECT c.customer_unique_id,sum(i.price) AS spend FROM customers c
 JOIN orders o USING(customer_id) JOIN order_items i USING(order_id)
 WHERE o.order_status='delivered' GROUP BY 1
)
SELECT * FROM c WHERE spend>(SELECT avg(spend) FROM c);
```

**Explanation:** Compare customer-level totals with their mean.

### 16. Find orders with more than one distinct seller.

**SQL answer**

```sql
SELECT order_id,count(DISTINCT seller_id) AS sellers
FROM order_items GROUP BY 1 HAVING count(DISTINCT seller_id)>1;
```

**Explanation:** Count distinct sellers rather than item rows.

### 17. Find the average number of items per delivered order by month.

**SQL answer**

```sql
WITH x AS (
 SELECT o.order_id,date_trunc('month',o.order_purchase_timestamp) AS month,count(*) AS items
 FROM orders o JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1,2
)
SELECT month,avg(items) AS avg_items FROM x GROUP BY 1 ORDER BY 1;
```

**Explanation:** Average item counts at order grain.

### 18. Find sellers with revenue above their state's average seller revenue.

**SQL answer**

```sql
WITH s AS (
 SELECT s.seller_state,i.seller_id,sum(i.price) AS revenue
 FROM sellers s JOIN order_items i USING(seller_id) JOIN orders o USING(order_id)
 WHERE o.order_status='delivered' GROUP BY 1,2
), x AS (SELECT *,avg(revenue) OVER(PARTITION BY seller_state) AS state_avg FROM s)
SELECT * FROM x WHERE revenue>state_avg;
```

**Explanation:** Compare sellers to active sellers in the same state.

### 19. Find the median delivered order merchandise value.

**SQL answer**

```sql
WITH x AS (
 SELECT o.order_id,sum(i.price) AS amount FROM orders o JOIN order_items i USING(order_id)
 WHERE o.order_status='delivered' GROUP BY 1
)
SELECT percentile_cont(0.5) WITHIN GROUP(ORDER BY amount) AS median_order_value FROM x;
```

**Explanation:** The continuous percentile interpolates the median.

### 20. Find the 90th percentile delivery duration in days by month.

**SQL answer**

```sql
SELECT date_trunc('month',order_purchase_timestamp) AS month,
 percentile_cont(0.9) WITHIN GROUP(ORDER BY extract(epoch FROM
 (order_delivered_customer_date-order_purchase_timestamp))/86400.0) AS p90_days
FROM orders WHERE order_status='delivered' AND order_delivered_customer_date IS NOT NULL
GROUP BY 1 ORDER BY 1;
```

**Explanation:** Convert intervals to days before calculating a percentile.

### 21. Find monthly late-delivery rate.

**SQL answer**

```sql
SELECT date_trunc('month',order_purchase_timestamp) AS month,
 count(*) FILTER(WHERE order_delivered_customer_date>order_estimated_delivery_date) AS late,
 100.0*count(*) FILTER(WHERE order_delivered_customer_date>order_estimated_delivery_date)/nullif(count(*),0) AS late_pct
FROM orders WHERE order_status='delivered' AND order_delivered_customer_date IS NOT NULL
 AND order_estimated_delivery_date IS NOT NULL GROUP BY 1 ORDER BY 1;
```

**Explanation:** Exclude missing delivery dates from the denominator.

### 22. Find average review score for each order.

**SQL answer**

```sql
SELECT order_id,avg(review_score) AS avg_score,count(*) AS review_rows
FROM order_reviews GROUP BY 1;
```

**Explanation:** Aggregate review rows before joining to orders.

### 23. Find the share of delivered orders with a low review score (average score <=2).

**SQL answer**

```sql
WITH r AS (SELECT order_id,avg(review_score) AS score FROM order_reviews GROUP BY 1)
SELECT 100.0*count(*) FILTER(WHERE r.score<=2)/nullif(count(*),0) AS low_score_pct
FROM orders o JOIN r USING(order_id) WHERE o.order_status='delivered' AND r.score IS NOT NULL;
```

**Explanation:** The denominator is delivered orders with a score.

### 24. Compare average review scores for late versus on-time deliveries.

**SQL answer**

```sql
WITH r AS (SELECT order_id,avg(review_score) AS score FROM order_reviews GROUP BY 1)
SELECT CASE WHEN o.order_delivered_customer_date>o.order_estimated_delivery_date THEN 'late' ELSE 'on_time' END AS delivery,
 avg(r.score) AS avg_score,count(*) AS orders
FROM orders o JOIN r USING(order_id) WHERE o.order_status='delivered'
 AND o.order_delivered_customer_date IS NOT NULL AND o.order_estimated_delivery_date IS NOT NULL
GROUP BY 1;
```

**Explanation:** Use one average review score per order.

### 25. Find payment methods by total paid value.

**SQL answer**

```sql
SELECT payment_type,sum(payment_value) AS paid
FROM order_payments GROUP BY 1 ORDER BY paid DESC;
```

**Explanation:** Payments may be split across methods; this measures payment rows, not merchandise revenue.

### 26. Find orders paid using multiple payment types.

**SQL answer**

```sql
SELECT order_id,count(DISTINCT payment_type) AS types
FROM order_payments GROUP BY 1 HAVING count(DISTINCT payment_type)>1;
```

**Explanation:** Distinct payment types identify split-method orders.

### 27. Find average installments for credit-card payments by month.

**SQL answer**

```sql
SELECT date_trunc('month',o.order_purchase_timestamp) AS month,avg(p.payment_installments) AS avg_installments
FROM orders o JOIN order_payments p USING(order_id)
WHERE p.payment_type='credit_card' GROUP BY 1 ORDER BY 1;
```

**Explanation:** The average is per credit-card payment row.

### 28. Find orders where payment total differs from item price plus freight by more than one cent.

**SQL answer**

```sql
WITH p AS (SELECT order_id,sum(payment_value) AS paid FROM order_payments GROUP BY 1),
 i AS (SELECT order_id,sum(price+freight_value) AS billed FROM order_items GROUP BY 1)
SELECT order_id,paid,billed,paid-billed AS difference
FROM p JOIN i USING(order_id) WHERE abs(paid-billed)>0.01;
```

**Explanation:** Pre-aggregate both sides to avoid multiplying payment and item rows.

### 29. Find monthly delivered orders by customer state.

**SQL answer**

```sql
SELECT date_trunc('month',o.order_purchase_timestamp) AS month,c.customer_state,count(*) AS orders
FROM orders o JOIN customers c USING(customer_id) WHERE o.order_status='delivered'
GROUP BY 1,2 ORDER BY 1,2;
```

**Explanation:** Orders are counted once at order grain.

### 30. Find states with above-average delivered order value.

**SQL answer**

```sql
WITH x AS (
 SELECT o.order_id,c.customer_state,sum(i.price) AS amount FROM orders o
 JOIN customers c USING(customer_id) JOIN order_items i USING(order_id)
 WHERE o.order_status='delivered' GROUP BY 1,2
), s AS (SELECT customer_state,avg(amount) AS aov FROM x GROUP BY 1)
SELECT * FROM s WHERE aov>(SELECT avg(amount) FROM x);
```

**Explanation:** Compare state AOV to the overall order-weighted AOV.

### 31. Find customers who bought from at least three categories.

**SQL answer**

```sql
SELECT c.customer_unique_id,count(DISTINCT p.product_category_name) AS categories
FROM customers c JOIN orders o USING(customer_id) JOIN order_items i USING(order_id)
JOIN products p USING(product_id) WHERE o.order_status='delivered'
GROUP BY 1 HAVING count(DISTINCT p.product_category_name)>=3;
```

**Explanation:** COUNT DISTINCT ignores null categories.

### 32. Find products never sold in a delivered order.

**SQL answer**

```sql
SELECT p.product_id FROM products p WHERE NOT EXISTS (
 SELECT 1 FROM order_items i JOIN orders o USING(order_id)
 WHERE i.product_id=p.product_id AND o.order_status='delivered');
```

**Explanation:** An anti-join includes products with no items at all.

### 33. Find sellers with no delivered orders.

**SQL answer**

```sql
SELECT s.seller_id FROM sellers s WHERE NOT EXISTS (
 SELECT 1 FROM order_items i JOIN orders o USING(order_id)
 WHERE i.seller_id=s.seller_id AND o.order_status='delivered');
```

**Explanation:** NOT EXISTS avoids NULL-sensitive NOT IN behavior.

### 34. Find customers who ordered in both January and February 2018.

**SQL answer**

```sql
SELECT c.customer_unique_id FROM customers c JOIN orders o USING(customer_id)
WHERE o.order_status='delivered' AND o.order_purchase_timestamp>='2018-01-01'
 AND o.order_purchase_timestamp<'2018-03-01'
GROUP BY 1 HAVING count(DISTINCT date_trunc('month',o.order_purchase_timestamp))=2;
```

**Explanation:** Conditional date filtering plus distinct months finds the intersection.

### 35. Find customers who purchased only once across all orders.

**SQL answer**

```sql
SELECT c.customer_unique_id FROM customers c JOIN orders o USING(customer_id)
GROUP BY 1 HAVING count(*)=1;
```

**Explanation:** Group by stable customer identity across all statuses.

### 36. Find customers with delivered orders but no canceled orders.

**SQL answer**

```sql
SELECT c.customer_unique_id FROM customers c JOIN orders o USING(customer_id)
GROUP BY 1 HAVING count(*) FILTER(WHERE o.order_status='delivered')>0
 AND count(*) FILTER(WHERE o.order_status='canceled')=0;
```

**Explanation:** Conditional aggregation expresses both existence and absence.

### 37. Find the most frequently purchased product in each category.

**SQL answer**

```sql
WITH x AS (
 SELECT p.product_category_name,i.product_id,count(*) AS units FROM order_items i
 JOIN orders o USING(order_id) JOIN products p USING(product_id)
 WHERE o.order_status='delivered' GROUP BY 1,2
), r AS (SELECT *,dense_rank() OVER(PARTITION BY product_category_name ORDER BY units DESC) AS rk FROM x)
SELECT * FROM r WHERE rk=1;
```

**Explanation:** Each item row represents one unit; ties are retained.

### 38. Find each customer's first and last delivered purchase dates.

**SQL answer**

```sql
SELECT c.customer_unique_id,min(o.order_purchase_timestamp) AS first_purchase,
 max(o.order_purchase_timestamp) AS last_purchase FROM customers c JOIN orders o USING(customer_id)
WHERE o.order_status='delivered' GROUP BY 1;
```

**Explanation:** MIN and MAX summarize the delivered purchase span.

### 39. Find repeat customers whose second delivered order was within 30 days of the first.

**SQL answer**

```sql
WITH r AS (
 SELECT c.customer_unique_id,o.order_purchase_timestamp,
 row_number() OVER(PARTITION BY c.customer_unique_id ORDER BY o.order_purchase_timestamp,o.order_id) AS rn
 FROM customers c JOIN orders o USING(customer_id) WHERE o.order_status='delivered'
), x AS (SELECT customer_unique_id,min(order_purchase_timestamp) FILTER(WHERE rn=1) AS first_at,
 min(order_purchase_timestamp) FILTER(WHERE rn=2) AS second_at FROM r GROUP BY 1)
SELECT * FROM x WHERE second_at-first_at<=interval '30 days';
```

**Explanation:** Rank first, then compare the first two timestamps.

### 40. Find daily delivered revenue with a seven-observed-day moving average.

**SQL answer**

```sql
WITH d AS (
 SELECT o.order_purchase_timestamp::date AS day,sum(i.price) AS revenue FROM orders o
 JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1
)
SELECT *,avg(revenue) OVER(ORDER BY day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS ma7 FROM d ORDER BY day;
```

**Explanation:** ROWS uses observed dates, not necessarily seven calendar days.

### 41. Find monthly revenue change from the same month one year earlier.

**SQL answer**

```sql
WITH m AS (
 SELECT date_trunc('month',o.order_purchase_timestamp) AS month,sum(i.price) AS revenue
 FROM orders o JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1
)
SELECT a.month,a.revenue,b.revenue AS prior_year,100.0*(a.revenue-b.revenue)/nullif(b.revenue,0) AS yoy_pct
FROM m a LEFT JOIN m b ON b.month=a.month-interval '1 year' ORDER BY a.month;
```

**Explanation:** A date join handles missing months better than a fixed row offset.

### 42. Find the top 10 percent of customers by delivered spending using percentile rank.

**SQL answer**

```sql
WITH c AS (
 SELECT c.customer_unique_id,sum(i.price) AS spend FROM customers c JOIN orders o USING(customer_id)
 JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1
), r AS (SELECT *,percent_rank() OVER(ORDER BY spend DESC) AS pr FROM c)
SELECT * FROM r WHERE pr<=0.1;
```

**Explanation:** Percent rank is relative to the population; ties may change the fraction.

### 43. Find monthly revenue contribution of the top three sellers.

**SQL answer**

```sql
WITH s AS (
 SELECT date_trunc('month',o.order_purchase_timestamp) AS month,i.seller_id,sum(i.price) AS revenue
 FROM orders o JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1,2
), r AS (SELECT *,row_number() OVER(PARTITION BY month ORDER BY revenue DESC,seller_id) AS rn FROM s)
SELECT month,100.0*sum(revenue) FILTER(WHERE rn<=3)/nullif(sum(revenue),0) AS top3_pct FROM r GROUP BY 1 ORDER BY 1;
```

**Explanation:** Rank within month, then divide top-three revenue by total.

### 44. Find monthly new versus returning delivered customers.

**SQL answer**

```sql
WITH x AS (
 SELECT c.customer_unique_id,o.order_id,date_trunc('month',o.order_purchase_timestamp) AS month,
 row_number() OVER(PARTITION BY c.customer_unique_id ORDER BY o.order_purchase_timestamp,o.order_id) AS rn
 FROM customers c JOIN orders o USING(customer_id) WHERE o.order_status='delivered'
), y AS (SELECT month,customer_unique_id,bool_or(rn=1) AS new_customer FROM x GROUP BY 1,2)
SELECT month,count(*) FILTER(WHERE new_customer) AS new_customers,
 count(*) FILTER(WHERE NOT new_customer) AS returning_customers FROM y GROUP BY 1 ORDER BY 1;
```

**Explanation:** A customer is new in their first delivered purchase month.

### 45. Find the most common payment type per month by payment value.

**SQL answer**

```sql
WITH x AS (
 SELECT date_trunc('month',o.order_purchase_timestamp) AS month,p.payment_type,sum(p.payment_value) AS paid
 FROM orders o JOIN order_payments p USING(order_id) GROUP BY 1,2
), r AS (SELECT *,dense_rank() OVER(PARTITION BY month ORDER BY paid DESC) AS rk FROM x)
SELECT * FROM r WHERE rk=1;
```

**Explanation:** Rank payment methods by paid value, retaining ties.

### 46. Find the difference between each seller's revenue and the state total.

**SQL answer**

```sql
WITH x AS (
 SELECT s.seller_state,i.seller_id,sum(i.price) AS revenue FROM sellers s JOIN order_items i USING(seller_id)
 JOIN orders o USING(order_id) WHERE o.order_status='delivered' GROUP BY 1,2
)
SELECT *,sum(revenue) OVER(PARTITION BY seller_state)-revenue AS other_sellers_revenue FROM x;
```

**Explanation:** A partitioned sum gives the state total.

### 47. Find monthly cancellation rate by customer state.

**SQL answer**

```sql
SELECT date_trunc('month',o.order_purchase_timestamp) AS month,c.customer_state,
 100.0*count(*) FILTER(WHERE o.order_status='canceled')/nullif(count(*),0) AS canceled_pct
FROM orders o JOIN customers c USING(customer_id) GROUP BY 1,2 ORDER BY 1,2;
```

**Explanation:** All order statuses form the denominator.

### 48. Find the most expensive delivered order for each customer.

**SQL answer**

```sql
WITH x AS (
 SELECT c.customer_unique_id,o.order_id,sum(i.price) AS amount FROM customers c JOIN orders o USING(customer_id)
 JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1,2
), r AS (SELECT *,dense_rank() OVER(PARTITION BY customer_unique_id ORDER BY amount DESC) AS rk FROM x)
SELECT * FROM r WHERE rk=1;
```

**Explanation:** Rank order totals per customer, preserving ties.

### 49. Find customers whose last delivered order was over 90 days before the dataset's latest purchase.

**SQL answer**

```sql
WITH x AS (
 SELECT c.customer_unique_id,max(o.order_purchase_timestamp) AS last_at FROM customers c JOIN orders o USING(customer_id)
 WHERE o.order_status='delivered' GROUP BY 1
)
SELECT * FROM x WHERE last_at<(SELECT max(order_purchase_timestamp) FROM orders)-interval '90 days';
```

**Explanation:** Use the dataset maximum as the reference date rather than today's date.

### 50. Find sellers with at least 100 delivered orders and average review score below 3.

**SQL answer**

```sql
WITH r AS (SELECT order_id,avg(review_score) AS score FROM order_reviews GROUP BY 1),
 s AS (SELECT DISTINCT i.seller_id,i.order_id FROM order_items i JOIN orders o USING(order_id) WHERE o.order_status='delivered')
SELECT s.seller_id,count(*) AS reviewed_orders,avg(r.score) AS avg_score FROM s JOIN r USING(order_id)
GROUP BY 1 HAVING count(*)>=100 AND avg(r.score)<3;
```

**Explanation:** Count reviewed orders once per seller; reviews are order-level, not seller-specific.

### 51. Find the share of orders containing multiple distinct products.

**SQL answer**

```sql
WITH x AS (SELECT order_id,count(DISTINCT product_id) AS products FROM order_items GROUP BY 1)
SELECT 100.0*count(*) FILTER(WHERE products>1)/nullif(count(*),0) AS pct FROM x;
```

**Explanation:** The denominator is orders with item rows.

### 52. Find categories with at least 100 sold items and average price above 200.

**SQL answer**

```sql
SELECT p.product_category_name,count(*) AS units,avg(i.price) AS avg_price
FROM products p JOIN order_items i USING(product_id) JOIN orders o USING(order_id)
WHERE o.order_status='delivered' GROUP BY 1 HAVING count(*)>=100 AND avg(i.price)>200;
```

**Explanation:** HAVING filters category-level aggregates.

## Advanced

### 53. Find customers who bought in month one but not the following month, by cohort.

**SQL answer**

```sql
WITH a AS (
 SELECT DISTINCT c.customer_unique_id,date_trunc('month',o.order_purchase_timestamp)::date AS month
 FROM customers c JOIN orders o USING(customer_id) WHERE o.order_status='delivered'
), c AS (SELECT customer_unique_id,min(month) AS cohort FROM a GROUP BY 1)
SELECT c.cohort,count(*) AS not_retained FROM c WHERE c.cohort+interval '1 month'<=(SELECT max(month) FROM a)
 AND NOT EXISTS(SELECT 1 FROM a WHERE a.customer_unique_id=c.customer_unique_id AND a.month=c.cohort+interval '1 month')
GROUP BY 1 ORDER BY 1;
```

**Explanation:** An anti-join identifies cohort members absent in the next month.

### 54. Find monthly customer acquisition and cumulative acquired customers.

**SQL answer**

```sql
WITH c AS (
 SELECT c.customer_unique_id,min(date_trunc('month',o.order_purchase_timestamp)) AS month
 FROM customers c JOIN orders o USING(customer_id) WHERE o.order_status='delivered' GROUP BY 1
), m AS (SELECT month,count(*) AS acquired FROM c GROUP BY 1)
SELECT *,sum(acquired) OVER(ORDER BY month) AS cumulative FROM m ORDER BY month;
```

**Explanation:** Count each customer once in their first delivered purchase month.

### 55. Find the percentage of revenue from the top 20 percent of customers by spend.

**SQL answer**

```sql
WITH c AS (
 SELECT c.customer_unique_id,sum(i.price) AS spend FROM customers c JOIN orders o USING(customer_id)
 JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1
), r AS (SELECT *,ntile(5) OVER(ORDER BY spend DESC,customer_unique_id) AS quintile FROM c)
SELECT 100.0*sum(spend) FILTER(WHERE quintile=1)/nullif(sum(spend),0) AS pct FROM r;
```

**Explanation:** NTILE creates approximately equal-sized customer groups.

### 56. Find seller concentration by month using the Herfindahl index.

**SQL answer**

```sql
WITH s AS (
 SELECT date_trunc('month',o.order_purchase_timestamp) AS month,i.seller_id,sum(i.price) AS revenue
 FROM orders o JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1,2
), x AS (SELECT *,revenue/nullif(sum(revenue) OVER(PARTITION BY month),0) AS share FROM s)
SELECT month,sum(share*share) AS hhi FROM x GROUP BY 1 ORDER BY 1;
```

**Explanation:** Sum squared seller revenue shares; larger values indicate concentration.

### 57. Find categories whose monthly revenue exceeds their previous observed month.

**SQL answer**

```sql
WITH m AS (
 SELECT p.product_category_name,date_trunc('month',o.order_purchase_timestamp) AS month,sum(i.price) AS revenue
 FROM orders o JOIN order_items i USING(order_id) JOIN products p USING(product_id)
 WHERE o.order_status='delivered' GROUP BY 1,2
), x AS (SELECT *,lag(revenue) OVER(PARTITION BY product_category_name ORDER BY month) AS prev FROM m)
SELECT * FROM x WHERE revenue>prev;
```

**Explanation:** LAG compares each category to its previous observed month.

### 58. Find the longest run of increasing monthly revenue per category.

**SQL answer**

```sql
WITH m AS (
 SELECT p.product_category_name,date_trunc('month',o.order_purchase_timestamp) AS month,sum(i.price) AS revenue
 FROM orders o JOIN order_items i USING(order_id) JOIN products p USING(product_id)
 WHERE o.order_status='delivered' GROUP BY 1,2
), x AS (SELECT *,lag(revenue) OVER(PARTITION BY product_category_name ORDER BY month) AS prev,
 lag(month) OVER(PARTITION BY product_category_name ORDER BY month) AS pm FROM m),
 y AS (SELECT *,sum(CASE WHEN revenue>prev AND month=pm+interval '1 month' THEN 0 ELSE 1 END)
 OVER(PARTITION BY product_category_name ORDER BY month) AS grp FROM x),
 z AS (SELECT product_category_name,grp,count(*) AS months FROM y GROUP BY 1,2)
SELECT product_category_name,max(months) AS longest_run FROM z GROUP BY 1;
```

**Explanation:** A break starts a new island; the run counts months including its starting month.

### 59. Find monthly revenue by customer state with state share of national revenue.

**SQL answer**

```sql
WITH x AS (
 SELECT date_trunc('month',o.order_purchase_timestamp) AS month,c.customer_state,sum(i.price) AS revenue
 FROM orders o JOIN customers c USING(customer_id) JOIN order_items i USING(order_id)
 WHERE o.order_status='delivered' GROUP BY 1,2
)
SELECT *,100.0*revenue/nullif(sum(revenue) OVER(PARTITION BY month),0) AS share_pct FROM x ORDER BY 1,2;
```

**Explanation:** Window sums preserve state-month rows.

### 60. Find seller pairs that fulfilled items in the same order.

**SQL answer**

```sql
WITH s AS (SELECT DISTINCT i.order_id,i.seller_id FROM order_items i JOIN orders o USING(order_id)
 WHERE o.order_status='delivered')
SELECT a.seller_id AS seller_a,b.seller_id AS seller_b,count(*) AS shared_orders
FROM s a JOIN s b ON a.order_id=b.order_id AND a.seller_id<b.seller_id
GROUP BY 1,2 ORDER BY shared_orders DESC;
```

**Explanation:** Deduplicate order-seller pairs before the self-join.

### 61. Find customers who purchased from the same seller in at least two distinct orders.

**SQL answer**

```sql
SELECT c.customer_unique_id,i.seller_id,count(DISTINCT o.order_id) AS orders
FROM customers c JOIN orders o USING(customer_id) JOIN order_items i USING(order_id)
WHERE o.order_status='delivered' GROUP BY 1,2 HAVING count(DISTINCT o.order_id)>=2;
```

**Explanation:** Count distinct orders per customer-seller pair.

### 62. Find the share of each seller's revenue from their largest order.

**SQL answer**

```sql
WITH x AS (
 SELECT i.seller_id,i.order_id,sum(i.price) AS amount FROM order_items i JOIN orders o USING(order_id)
 WHERE o.order_status='delivered' GROUP BY 1,2
)
SELECT seller_id,100.0*max(amount)/nullif(sum(amount),0) AS largest_order_pct FROM x GROUP BY 1;
```

**Explanation:** Calculate seller-order totals before measuring concentration.

### 63. Find the 25th, 50th and 75th percentiles of delivered item price by category.

**SQL answer**

```sql
SELECT p.product_category_name,
 percentile_cont(0.25) WITHIN GROUP(ORDER BY i.price) AS p25,
 percentile_cont(0.5) WITHIN GROUP(ORDER BY i.price) AS p50,
 percentile_cont(0.75) WITHIN GROUP(ORDER BY i.price) AS p75
FROM order_items i JOIN products p USING(product_id) JOIN orders o USING(order_id)
WHERE o.order_status='delivered' GROUP BY 1;
```

**Explanation:** Ordered-set aggregates compute continuous price percentiles.

### 64. Find item prices above the category's 95th percentile.

**SQL answer**

```sql
WITH x AS (
 SELECT p.product_category_name,percentile_cont(0.95) WITHIN GROUP(ORDER BY i.price) AS p95
 FROM order_items i JOIN products p USING(product_id) JOIN orders o USING(order_id)
 WHERE o.order_status='delivered' GROUP BY 1
)
SELECT i.order_id,i.order_item_id,i.price,p.product_category_name,x.p95
FROM order_items i JOIN products p USING(product_id) JOIN orders o USING(order_id)
JOIN x ON x.product_category_name IS NOT DISTINCT FROM p.product_category_name
WHERE o.order_status='delivered' AND i.price>x.p95;
```

**Explanation:** Join category thresholds back to individual items, including the null category.

### 65. Find orders with a freight value above 20 percent of merchandise value.

**SQL answer**

```sql
SELECT o.order_id,sum(i.price) AS merchandise,sum(i.freight_value) AS freight
FROM orders o JOIN order_items i USING(order_id) WHERE o.order_status='delivered'
GROUP BY 1 HAVING sum(i.freight_value)>0.2*sum(i.price);
```

**Explanation:** Compare order-level sums rather than item-level ratios.

### 66. Find the average delivery delay in days for each customer state.

**SQL answer**

```sql
SELECT c.customer_state,avg(extract(epoch FROM
 (o.order_delivered_customer_date-o.order_estimated_delivery_date))/86400.0) AS avg_delay_days
FROM orders o JOIN customers c USING(customer_id) WHERE o.order_status='delivered'
 AND o.order_delivered_customer_date IS NOT NULL AND o.order_estimated_delivery_date IS NOT NULL
GROUP BY 1;
```

**Explanation:** Signed delay is negative for early deliveries.

### 67. Find the percentage of late deliveries by seller, counting each order once per seller.

**SQL answer**

```sql
WITH x AS (
 SELECT DISTINCT i.seller_id,o.order_id,o.order_delivered_customer_date,o.order_estimated_delivery_date
 FROM order_items i JOIN orders o USING(order_id) WHERE o.order_status='delivered'
 AND o.order_delivered_customer_date IS NOT NULL AND o.order_estimated_delivery_date IS NOT NULL
)
SELECT seller_id,count(*) AS orders,100.0*count(*) FILTER(WHERE order_delivered_customer_date>order_estimated_delivery_date)
 /nullif(count(*),0) AS late_pct FROM x GROUP BY 1;
```

**Explanation:** Order-level delivery outcomes are shared by all sellers in the order.

### 68. Find monthly correlation between order value and review score.

**SQL answer**

```sql
WITH v AS (
 SELECT o.order_id,date_trunc('month',o.order_purchase_timestamp) AS month,sum(i.price) AS amount
 FROM orders o JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1,2
), r AS (SELECT order_id,avg(review_score) AS score FROM order_reviews GROUP BY 1)
SELECT month,corr(v.amount::double precision,r.score::double precision) AS correlation
FROM v JOIN r USING(order_id) GROUP BY 1 ORDER BY 1;
```

**Explanation:** CORR measures linear association, not causation.

### 69. Find the distribution of payment installment counts for credit cards.

**SQL answer**

```sql
SELECT payment_installments,count(*) AS payment_rows,sum(payment_value) AS paid
FROM order_payments WHERE payment_type='credit_card' GROUP BY 1 ORDER BY 1;
```

**Explanation:** The distribution is at payment-row grain.

### 70. Find orders paid partly by voucher and partly by credit card.

**SQL answer**

```sql
SELECT order_id FROM order_payments GROUP BY 1
HAVING count(*) FILTER(WHERE payment_type='voucher')>0
 AND count(*) FILTER(WHERE payment_type='credit_card')>0;
```

**Explanation:** Conditional counts test for both payment methods.

### 71. Find the share of monthly paid value represented by vouchers.

**SQL answer**

```sql
SELECT date_trunc('month',o.order_purchase_timestamp) AS month,
 100.0*sum(p.payment_value) FILTER(WHERE p.payment_type='voucher')/nullif(sum(p.payment_value),0) AS voucher_pct
FROM orders o JOIN order_payments p USING(order_id) GROUP BY 1 ORDER BY 1;
```

**Explanation:** This measures paid value, including all order statuses; no voucher rows yields NULL.

### 72. Find orders whose payment total is above their state's average payment total.

**SQL answer**

```sql
WITH p AS (SELECT order_id,sum(payment_value) AS paid FROM order_payments GROUP BY 1),
 x AS (SELECT p.*,c.customer_state FROM p JOIN orders o USING(order_id) JOIN customers c USING(customer_id)),
 y AS (SELECT *,avg(paid) OVER(PARTITION BY customer_state) AS state_avg FROM x)
SELECT * FROM y WHERE paid>state_avg;
```

**Explanation:** Aggregate payments before comparing orders within state.

### 73. Find a seven-calendar-day rolling revenue total including zero-sales days.

**SQL answer**

```sql
WITH d AS (
 SELECT o.order_purchase_timestamp::date AS day,sum(i.price) AS revenue
 FROM orders o JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1
), calendar AS (
 SELECT generate_series(min(day),max(day),interval '1 day')::date AS day FROM d
), x AS (SELECT c.day,coalesce(d.revenue,0) AS revenue FROM calendar c LEFT JOIN d USING(day))
SELECT *,sum(revenue) OVER(ORDER BY day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS rolling_7
FROM x ORDER BY day;
```

**Explanation:** A date spine makes seven rows equal seven calendar days.

### 74. Find the first date cumulative delivered revenue passed 100000.

**SQL answer**

```sql
WITH d AS (
 SELECT o.order_purchase_timestamp::date AS day,sum(i.price) AS revenue
 FROM orders o JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1
), x AS (SELECT *,sum(revenue) OVER(ORDER BY day) AS running FROM d)
SELECT min(day) AS first_day FROM x WHERE running>100000;
```

**Explanation:** Compute the running total and find the first threshold crossing.

### 75. Find the longest consecutive run of late deliveries for each customer.

**SQL answer**

```sql
WITH x AS (
 SELECT c.customer_unique_id,o.order_id,o.order_purchase_timestamp,
 (o.order_delivered_customer_date>o.order_estimated_delivery_date) AS late
 FROM customers c JOIN orders o USING(customer_id) WHERE o.order_status='delivered'
 AND o.order_delivered_customer_date IS NOT NULL AND o.order_estimated_delivery_date IS NOT NULL
), y AS (SELECT *,sum(CASE WHEN late THEN 0 ELSE 1 END) OVER(
 PARTITION BY customer_unique_id ORDER BY order_purchase_timestamp,order_id ROWS UNBOUNDED PRECEDING) AS grp FROM x),
 z AS (SELECT customer_unique_id,grp,count(*) AS n FROM y WHERE late GROUP BY 1,2)
SELECT customer_unique_id,max(n) AS longest_late_run FROM z GROUP BY 1;
```

**Explanation:** On-time orders split runs; missing-date orders are excluded.

### 76. Find each customer's first product category by purchase timestamp.

**SQL answer**

```sql
WITH x AS (
 SELECT c.customer_unique_id,o.order_id,o.order_purchase_timestamp,i.order_item_id,p.product_category_name,
 row_number() OVER(PARTITION BY c.customer_unique_id ORDER BY o.order_purchase_timestamp,o.order_id,i.order_item_id) AS rn
 FROM customers c JOIN orders o USING(customer_id) JOIN order_items i USING(order_id)
 JOIN products p USING(product_id) WHERE o.order_status='delivered'
)
SELECT * FROM x WHERE rn=1;
```

**Explanation:** Use item ID as a deterministic tie-breaker within an order.

### 77. Find customers whose second delivered order came from a different state than their first.

**SQL answer**

```sql
WITH x AS (
 SELECT c.customer_unique_id,c.customer_state,o.order_id,
 row_number() OVER(PARTITION BY c.customer_unique_id ORDER BY o.order_purchase_timestamp,o.order_id) AS rn
 FROM customers c JOIN orders o USING(customer_id) WHERE o.order_status='delivered'
)
SELECT a.customer_unique_id,a.customer_state AS first_state,b.customer_state AS second_state
FROM x a JOIN x b USING(customer_unique_id) WHERE a.rn=1 AND b.rn=2
 AND a.customer_state IS DISTINCT FROM b.customer_state;
```

**Explanation:** Self-join ranked orders to compare the first two states.

### 78. Find the most common next category after a customer's first order, using one category per order.

**SQL answer**

```sql
WITH x AS (
 SELECT DISTINCT ON(o.order_id) c.customer_unique_id,o.order_id,o.order_purchase_timestamp,p.product_category_name
 FROM customers c JOIN orders o USING(customer_id) JOIN order_items i USING(order_id)
 JOIN products p USING(product_id) WHERE o.order_status='delivered'
 ORDER BY o.order_id,i.order_item_id
), y AS (SELECT *,row_number() OVER(PARTITION BY customer_unique_id ORDER BY order_purchase_timestamp,order_id) AS rn FROM x)
SELECT a.product_category_name AS first_category,b.product_category_name AS second_category,count(*) AS customers
FROM y a JOIN y b USING(customer_unique_id) WHERE a.rn=1 AND b.rn=2
GROUP BY 1,2 ORDER BY customers DESC;
```

**Explanation:** Choose the lowest item ID as each order's representative category; count transitions.

### 79. Find sellers whose monthly revenue is at least twice their previous observed month.

**SQL answer**

```sql
WITH m AS (
 SELECT i.seller_id,date_trunc('month',o.order_purchase_timestamp) AS month,sum(i.price) AS revenue
 FROM order_items i JOIN orders o USING(order_id) WHERE o.order_status='delivered' GROUP BY 1,2
), x AS (SELECT *,lag(revenue) OVER(PARTITION BY seller_id ORDER BY month) AS prev,
 lag(month) OVER(PARTITION BY seller_id ORDER BY month) AS prev_month FROM m)
SELECT * FROM x WHERE revenue>=2*prev AND prev>0 AND month=prev_month+interval '1 month';
```

**Explanation:** Require adjacent calendar months and a positive baseline.

### 80. Find the revenue lost to canceled orders by month, using their recorded item prices.

**SQL answer**

```sql
SELECT date_trunc('month',o.order_purchase_timestamp) AS month,sum(i.price) AS canceled_value
FROM orders o JOIN order_items i USING(order_id) WHERE o.order_status='canceled'
GROUP BY 1 ORDER BY 1;
```

**Explanation:** This is recorded canceled merchandise value, not realized revenue.

### 81. Find the percentage of customers with a repeat delivered order within 60 days of their first.

**SQL answer**

```sql
WITH x AS (
 SELECT c.customer_unique_id,o.order_purchase_timestamp,
 row_number() OVER(PARTITION BY c.customer_unique_id ORDER BY o.order_purchase_timestamp,o.order_id) AS rn
 FROM customers c JOIN orders o USING(customer_id) WHERE o.order_status='delivered'
), y AS (SELECT customer_unique_id,min(order_purchase_timestamp) FILTER(WHERE rn=1) AS first_at,
 min(order_purchase_timestamp) FILTER(WHERE rn=2) AS second_at FROM x GROUP BY 1)
SELECT 100.0*count(*) FILTER(WHERE second_at<=first_at+interval '60 days')/nullif(count(*),0) AS repeat_pct
FROM y WHERE first_at<=(SELECT max(order_purchase_timestamp) FROM orders)-interval '60 days';
```

**Explanation:** Exclude customers without a full 60-day observation window.

### 82. Find customer lifetime merchandise value and average order value by acquisition month.

**SQL answer**

```sql
WITH v AS (
 SELECT c.customer_unique_id,o.order_id,o.order_purchase_timestamp,sum(i.price) AS amount
 FROM customers c JOIN orders o USING(customer_id) JOIN order_items i USING(order_id)
 WHERE o.order_status='delivered' GROUP BY 1,2,3
), x AS (SELECT customer_unique_id,min(date_trunc('month',order_purchase_timestamp)) AS cohort,
 sum(amount) AS lifetime,count(*) AS orders FROM v GROUP BY 1)
SELECT cohort,count(*) AS customers,avg(lifetime) AS avg_lifetime,
 sum(lifetime)/nullif(sum(orders),0) AS aov FROM x GROUP BY 1 ORDER BY 1;
```

**Explanation:** Lifetime is observed spend in this dataset, not a forecast.

### 83. Find the revenue of each category by customer state and its rank within the state.

**SQL answer**

```sql
WITH x AS (
 SELECT c.customer_state,p.product_category_name,sum(i.price) AS revenue
 FROM customers c JOIN orders o USING(customer_id) JOIN order_items i USING(order_id)
 JOIN products p USING(product_id) WHERE o.order_status='delivered' GROUP BY 1,2
)
SELECT *,dense_rank() OVER(PARTITION BY customer_state ORDER BY revenue DESC) AS rk FROM x;
```

**Explanation:** Rank category totals within each customer state.

### 84. Find the top category by revenue in each state, including ties.

**SQL answer**

```sql
WITH x AS (
 SELECT c.customer_state,p.product_category_name,sum(i.price) AS revenue
 FROM customers c JOIN orders o USING(customer_id) JOIN order_items i USING(order_id)
 JOIN products p USING(product_id) WHERE o.order_status='delivered' GROUP BY 1,2
), r AS (SELECT *,dense_rank() OVER(PARTITION BY customer_state ORDER BY revenue DESC) AS rk FROM x)
SELECT * FROM r WHERE rk=1;
```

**Explanation:** Filter the ranked state-category aggregates.

### 85. Find each product's share of its category's delivered revenue.

**SQL answer**

```sql
WITH x AS (
 SELECT p.product_category_name,i.product_id,sum(i.price) AS revenue
 FROM products p JOIN order_items i USING(product_id) JOIN orders o USING(order_id)
 WHERE o.order_status='delivered' GROUP BY 1,2
)
SELECT *,100.0*revenue/nullif(sum(revenue) OVER(PARTITION BY product_category_name),0) AS pct FROM x;
```

**Explanation:** The denominator is the category's total revenue.

### 86. Find products whose revenue exceeds the median product revenue in their category.

**SQL answer**

```sql
WITH x AS (
 SELECT p.product_category_name,i.product_id,sum(i.price) AS revenue
 FROM products p JOIN order_items i USING(product_id) JOIN orders o USING(order_id)
 WHERE o.order_status='delivered' GROUP BY 1,2
), m AS (SELECT product_category_name,percentile_cont(0.5) WITHIN GROUP(ORDER BY revenue) AS median
 FROM x GROUP BY 1)
SELECT x.*,m.median FROM x JOIN m ON x.product_category_name IS NOT DISTINCT FROM m.product_category_name
WHERE x.revenue>m.median;
```

**Explanation:** Calculate median over product totals, not item prices.

### 87. Find monthly revenue with a three-month trailing average over a complete month spine.

**SQL answer**

```sql
WITH m AS (
 SELECT date_trunc('month',o.order_purchase_timestamp)::date AS month,sum(i.price) AS revenue
 FROM orders o JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1
), cal AS (SELECT generate_series(min(month),max(month),interval '1 month')::date AS month FROM m),
 x AS (SELECT cal.month,coalesce(m.revenue,0) AS revenue FROM cal LEFT JOIN m USING(month))
SELECT *,avg(revenue) OVER(ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS ma3
FROM x ORDER BY month;
```

**Explanation:** Fill missing months with zero; the first two windows are partial.

### 88. Find each month's revenue and year-to-date revenue.

**SQL answer**

```sql
WITH m AS (
 SELECT date_trunc('month',o.order_purchase_timestamp) AS month,sum(i.price) AS revenue
 FROM orders o JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1
)
SELECT *,sum(revenue) OVER(PARTITION BY extract(year FROM month) ORDER BY month) AS ytd
FROM m ORDER BY month;
```

**Explanation:** Partition the cumulative sum by calendar year.

### 89. Find monthly revenue as a percentage of annual revenue.

**SQL answer**

```sql
WITH m AS (
 SELECT date_trunc('month',o.order_purchase_timestamp) AS month,sum(i.price) AS revenue
 FROM orders o JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1
)
SELECT *,100.0*revenue/nullif(sum(revenue) OVER(PARTITION BY extract(year FROM month)),0) AS annual_pct
FROM m ORDER BY month;
```

**Explanation:** Compare each month with its observed calendar-year total.

### 90. Find the top 10 customers by spend with their share of total revenue.

**SQL answer**

```sql
WITH x AS (
 SELECT c.customer_unique_id,sum(i.price) AS spend FROM customers c JOIN orders o USING(customer_id)
 JOIN order_items i USING(order_id) WHERE o.order_status='delivered' GROUP BY 1
), y AS (SELECT *,100.0*spend/nullif(sum(spend) OVER(),0) AS pct FROM x)
SELECT * FROM y ORDER BY spend DESC,customer_unique_id LIMIT 10;
```

**Explanation:** Compute the overall denominator before limiting the result.

### 91. Find the cumulative percentage of revenue by descending product category revenue.

**SQL answer**

```sql
WITH x AS (
 SELECT p.product_category_name,sum(i.price) AS revenue FROM products p JOIN order_items i USING(product_id)
 JOIN orders o USING(order_id) WHERE o.order_status='delivered' GROUP BY 1
)
SELECT *,100.0*sum(revenue) OVER(ORDER BY revenue DESC,product_category_name NULLS LAST ROWS UNBOUNDED PRECEDING)
 /nullif(sum(revenue) OVER(),0) AS cumulative_pct FROM x ORDER BY revenue DESC,product_category_name NULLS LAST;
```

**Explanation:** A running share supports Pareto analysis.

### 92. Find categories needed to reach at least 80 percent of revenue.

**SQL answer**

```sql
WITH x AS (
 SELECT p.product_category_name,sum(i.price) AS revenue FROM products p JOIN order_items i USING(product_id)
 JOIN orders o USING(order_id) WHERE o.order_status='delivered' GROUP BY 1
), y AS (SELECT *,sum(revenue) OVER(ORDER BY revenue DESC,product_category_name NULLS LAST ROWS UNBOUNDED PRECEDING) AS running,
 sum(revenue) OVER() AS total FROM x)
SELECT * FROM y WHERE running-revenue<0.8*total ORDER BY revenue DESC,product_category_name NULLS LAST;
```

**Explanation:** Include the category that crosses the 80% threshold.

### 93. Find monthly customer acquisition cohorts and their observed lifetime revenue.

**SQL answer**

```sql
WITH v AS (
 SELECT c.customer_unique_id,o.order_id,date_trunc('month',o.order_purchase_timestamp) AS month,sum(i.price) AS amount
 FROM customers c JOIN orders o USING(customer_id) JOIN order_items i USING(order_id)
 WHERE o.order_status='delivered' GROUP BY 1,2,3
), x AS (SELECT *,min(month) OVER(PARTITION BY customer_unique_id) AS cohort FROM v)
SELECT cohort,count(DISTINCT customer_unique_id) AS customers,sum(amount) AS revenue
FROM x GROUP BY 1 ORDER BY 1;
```

**Explanation:** Assign each order to its customer's acquisition cohort.

### 94. Find the average number of days between first and second delivered orders.

**SQL answer**

```sql
WITH x AS (
 SELECT c.customer_unique_id,o.order_purchase_timestamp,
 row_number() OVER(PARTITION BY c.customer_unique_id ORDER BY o.order_purchase_timestamp,o.order_id) AS rn
 FROM customers c JOIN orders o USING(customer_id) WHERE o.order_status='delivered'
), y AS (SELECT customer_unique_id,min(order_purchase_timestamp) FILTER(WHERE rn=1) AS first_at,
 min(order_purchase_timestamp) FILTER(WHERE rn=2) AS second_at FROM x GROUP BY 1)
SELECT avg(extract(epoch FROM (second_at-first_at))/86400.0) AS avg_days FROM y WHERE second_at IS NOT NULL;
```

**Explanation:** Only repeat customers have a second-order interval.

### 95. Find the monthly share of delivered orders containing items from more than one category.

**SQL answer**

```sql
WITH x AS (
 SELECT o.order_id,date_trunc('month',o.order_purchase_timestamp) AS month,
 count(DISTINCT p.product_category_name) AS categories
 FROM orders o JOIN order_items i USING(order_id) JOIN products p USING(product_id)
 WHERE o.order_status='delivered' GROUP BY 1,2
)
SELECT month,100.0*count(*) FILTER(WHERE categories>1)/nullif(count(*),0) AS multi_category_pct
FROM x GROUP BY 1 ORDER BY 1;
```

**Explanation:** Null categories are ignored by COUNT DISTINCT.

### 96. Find the longest sequence of consecutive purchase days per customer.

**SQL answer**

```sql
WITH d AS (
 SELECT DISTINCT c.customer_unique_id,o.order_purchase_timestamp::date AS day
 FROM customers c JOIN orders o USING(customer_id) WHERE o.order_status='delivered'
), x AS (SELECT *,day-(row_number() OVER(PARTITION BY customer_unique_id ORDER BY day))::int AS grp FROM d),
 y AS (SELECT customer_unique_id,grp,count(*) AS days FROM x GROUP BY 1,2)
SELECT customer_unique_id,max(days) AS longest_streak FROM y GROUP BY 1;
```

**Explanation:** Subtract row number from date to identify consecutive-day islands.

### 97. Find customers whose delivered order value exceeds their own average by 50 percent.

**SQL answer**

```sql
WITH v AS (
 SELECT c.customer_unique_id,o.order_id,sum(i.price) AS amount
 FROM customers c JOIN orders o USING(customer_id) JOIN order_items i USING(order_id)
 WHERE o.order_status='delivered' GROUP BY 1,2
), x AS (SELECT *,avg(amount) OVER(PARTITION BY customer_unique_id) AS customer_avg FROM v)
SELECT * FROM x WHERE amount>1.5*customer_avg;
```

**Explanation:** Compare each order with the customer's own average.

### 98. Find each seller's most recent delivered order using a lateral join.

**SQL answer**

```sql
SELECT s.seller_id,x.order_id,x.purchased_at FROM sellers s
LEFT JOIN LATERAL (
 SELECT o.order_id,o.order_purchase_timestamp AS purchased_at FROM order_items i
 JOIN orders o USING(order_id) WHERE i.seller_id=s.seller_id AND o.order_status='delivered'
 ORDER BY o.order_purchase_timestamp DESC,o.order_id DESC LIMIT 1
) x ON true;
```

**Explanation:** A lateral subquery finds the latest order per seller; sellers without sales remain.

### 99. Find the top three products by units sold for each seller.

**SQL answer**

```sql
WITH x AS (
 SELECT i.seller_id,i.product_id,count(*) AS units FROM order_items i JOIN orders o USING(order_id)
 WHERE o.order_status='delivered' GROUP BY 1,2
), r AS (SELECT *,row_number() OVER(PARTITION BY seller_id ORDER BY units DESC,product_id) AS rn FROM x)
SELECT * FROM r WHERE rn<=3;
```

**Explanation:** Rank product totals within each seller, with deterministic tie-breaking.

### 100. Find the monthly percentage of orders with a review and average score among reviewed orders.

**SQL answer**

```sql
WITH r AS (SELECT order_id,avg(review_score) AS score FROM order_reviews GROUP BY 1)
SELECT date_trunc('month',o.order_purchase_timestamp) AS month,count(*) AS orders,
 100.0*count(r.score)/nullif(count(*),0) AS reviewed_pct,avg(r.score) AS avg_score
FROM orders o LEFT JOIN r USING(order_id) WHERE o.order_status='delivered' GROUP BY 1 ORDER BY 1;
```

**Explanation:** A left join retains unreviewed orders; AVG ignores null scores.

