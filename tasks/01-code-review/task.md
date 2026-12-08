# Task 01: code review

## Prompt
> Review this change before it is merged. List each problem with its line, why it matters, and whether it is a blocker or a nit.

## Input: `discount.py` (new file)
```python
1  import sqlite3
2
3  def get_discount(db_path, customer_id, order_total):
4      conn = sqlite3.connect(db_path)
5      cur = conn.cursor()
6      cur.execute(f"SELECT tier FROM customers WHERE id = {customer_id}")
7      tier = cur.fetchone()[0]
8      rates = {"gold": 0.2, "silver": 0.1, "bronze": 0.05}
9      discount = order_total * rates[tier]
10     if order_total > 1000:
11         discount = discount + 50
12     return round(discount)
```
