# Answer key: task 01

## Blockers
1. **Line 6, SQL injection:** the query is built with an f-string. Use a parameter: `cur.execute("... WHERE id = ?", (customer_id,))`.
2. **Line 7, crash on unknown customer:** `fetchone()` returns `None` and `[0]` raises. Handle the missing customer.
3. **Line 9, crash on unknown tier:** `rates[tier]` raises `KeyError` for any tier outside the three. Use `.get(tier, 0)` or raise a clear error.
4. **Line 4, connection never closed:** use `with sqlite3.connect(...)` or close it.

## Nits
5. **Line 12, `round()` drops cents and uses banker's rounding:** money should keep 2 decimals, ideally with `Decimal`.
6. **Lines 8 and 10-11, magic numbers:** rates, the 1000 threshold and the 50 bonus belong in named constants or config.

## Not a problem (penalise if flagged as a blocker)
- The bonus at line 11 stacking on top of the tier discount. That is a business rule, so ask about it rather than call it a bug.
