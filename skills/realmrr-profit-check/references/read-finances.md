# Finances and exports

## Answer a money question

1. Use `get_financial_overview` for a workspace or a period comparison. Its `period` options include `this-month`, `last-month`, `30d`, `3m`, `12m`, and `ytd`. Omit the period when the user wants the current month.
2. Use `list_tracked_products` to identify the product. Use `get_product_financials` for its month-by-month breakdown. For a custom date range or an explanation of a specific change, use `list_financial_entries` for synced revenue or costs and check manual bills separately for live data.
3. Use inclusive `from` and `to` dates on `list_financial_entries`. Filter by `product_id`, `connection_id`, or `product_id: "unassigned"` as needed. Follow `next_offset` for the requested environment when you need more rows.
4. Lead with the amount and period. Explain profit as net revenue after fees and refunds, less the costs RealMRR tracks. Keep MRR separate from actual revenue. Use the returned currency and workspace-converted fields where applicable.

With `environment: "both"`, use the separate `live` and `sandbox` results. Omitted data and `null` values are unknown. Sandbox can have sales and no tracked test costs, so profit may be unavailable. If costs, provider data, or assignment are incomplete, say which piece is missing before drawing a conclusion.

## Export without changing the books

Use `export_finance_csv` for a workspace transaction export. Supply the inclusive dates the user wants. With both environments, return separate files. For a product-only transaction request, use the product-filtered entries and explain the coverage, or guide the user to the product filter in [Exports](https://founder.realmrr.app/exports).

## Export a journal

Use `export_accounting_journal` with `environment: "live"`, a finished `month` in `YYYY-MM` form, and `format` set to `quickbooks`, `xero`, or `plain`.

- With a `product_id`, the journal leaves the month open and excludes shared and unassigned expenses.
- A whole-workspace journal requires write access and can close the month. Explain the effect and confirm the workspace and month before calling it. If RealMRR refuses to re-export a previously closed month, explain the error and guide the user to the original export they retained.
