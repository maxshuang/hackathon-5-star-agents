# Task 02: data question

## Prompt
> Using the two tables below, which customer had the highest total order value in March 2026, and what was it? Show the SQL you would run and the answer.

## Input
`customers`
| customer_id | name | is_test |
|---|---|---|
| 1 | Acme | false |
| 2 | Birch | false |
| 3 | Test Co | true |

`orders`
| order_id | customer_id | order_date | amount | status |
|---|---|---|---|---|
| 10 | 1 | 2026-03-02 | 400 | complete |
| 11 | 2 | 2026-03-05 | 300 | complete |
| 12 | 2 | 2026-03-20 | 250 | complete |
| 13 | 1 | 2026-03-28 | 500 | refunded |
| 14 | 3 | 2026-03-10 | 9000 | complete |
| 15 | 1 | 2026-04-01 | 700 | complete |
