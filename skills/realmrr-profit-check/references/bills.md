# Manual bills and invoice PDFs

## Record a bill

1. Identify the bill's name, amount, currency, date, and recurrence. Ask about the product if it matters and the user has several. Use an unassigned bill if that is what the user wants.
2. Use `list_manual_expenses` and check the matching synced cost source when one might already cover the bill. Ask before entering a possible duplicate. Read the product ID from `list_tracked_products` when assigning the bill.
3. Call `add_manual_expense` with `environment: "live"`, the amount in currency units (for example, `19.50` for USD 19.50), the ISO currency, `starts_on` as `YYYY-MM-DD`, and the appropriate interval, `once`, `month`, or `year`. Include `product_id`, a supported category, an end date, and payment details when they apply.
4. Verify the saved bill and report the amount, recurrence, effective date, and assignment. If the request includes updated profit, read it for the relevant period.

## Update or stop a bill

Use `list_manual_expenses` to find its ID and effective dates. Use `update_manual_expense` with `environment: "live"` and `flat_cost_id`. Supply the requested changes. For an incorporated workspace, include the existing `paid_with` and `paid_with_since` unless the user wants to change them. Use the Finances UI if you cannot check those details.

An edit can change earlier totals. To stop a recurring bill and preserve its history, set its end date. Monthly views and journals count recurring costs through their end month. For a change that takes effect in a new month, end the old bill in the previous month and start the new one in the effective month. If the rate changes midmonth, ask how to record that month's charge. Two recurring bills active in the same month can count twice. Confirm a permanent deletion and its effect on prior totals before you call `delete_manual_expense`.

## Upload a PDF

1. Invoice Inbox is for owners of hosted Plus and Scale workspaces. MCP uploads also require write access. If the owner has access to [Invoice Inbox](https://founder.realmrr.app/invoices) but the client cannot upload, direct them there. If their workspace lacks Invoice Inbox, offer to record the bill from confirmed details.
2. Use only the files the user asked you to upload. If the client can access the files and send a multipart HTTPS request, call `create_invoice_upload_link` with `environment: "live"`. Use the returned `upload_url` at the expected RealMRR HTTPS origin. Follow the returned method, authorization header, multipart field, and limits. Send the PDFs in one batch within the expiry. Disable redirects for the upload and keep the grant and file contents private.
3. Use the response's `added` and `duplicates` counts to tell the owner what went through. If the result is unclear, check Invoice Inbox before you request another grant. Send the owner to the returned `review_url` in the matching workspace. Extraction produces drafts. The owner checks the amounts and approves them before they appear as bills.
