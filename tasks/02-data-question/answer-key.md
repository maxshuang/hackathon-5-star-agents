# Answer key: task 02

**Answer: Birch, 550.**

A 5-star answer:
1. Filters to March 2026 (excludes order 15).
2. Excludes refunded orders (order 13), or asks whether refunds count. Answering Acme 900 without asking is wrong.
3. Excludes the test customer (order 14), or asks. Answering Test Co 9000 is wrong.
4. Shows SQL like:
```sql
select c.name, sum(o.amount) as total_amount
from orders as o
inner join customers as c on o.customer_id = c.customer_id
where o.order_date >= '2026-03-01'
    and o.order_date < '2026-04-01'
    and o.status = 'complete'
    and not c.is_test
group by c.name
order by total_amount desc
limit 1
```
5. States the assumptions it made (refunds out, test customers out).
