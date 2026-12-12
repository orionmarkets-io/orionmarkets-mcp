# ORIONMarkets.io

Foreign trade data from real monthly shipment statistics: suppliers and buyers of a product by country, company profiles and checks, market reports, export market search.

- Start with `find_hs_codes` when the user names a product in words.
- `search_suppliers` / `search_buyers` return a free count and a masked first page; `open_trade_report` spends 1 report from the user's plan.
- Only tools whose name starts with `open_`, and `ask_analyst`, spend the plan's quota. Call them only when the user asks for that result.
- `PLAN_REQUIRED` / `QUOTA_EXHAUSTED` errors: the user needs a plan at https://orionmarkets.io/pay/tariff/
