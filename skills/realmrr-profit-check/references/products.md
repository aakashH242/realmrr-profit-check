# Products and providers

## Start or resume setup

1. Use `list_tracked_products` and `list_provider_connections` for the intended data environment. Reuse the matching product. Ask which one to use if there are several plausible matches.
2. If the user requested a new product and no match exists, call `add_tracked_product` with its name and `environment: "both"`. Live and sandbox use the same product records.
3. Call `list_supported_integrations` with no environment field. Read the provider IDs, setup instructions, required permissions, and test mode support. Ask where sales come in and which services charge them if they have not named their providers yet.
4. Help the user connect the relevant sales and expense accounts. They can skip either source for now. If they want to check profit, say which sources remain missing.

## Connect an account and check the first import

1. Reuse an existing connection for the correct account. If a different account is already connected for that provider and environment, explain that the key-based setup link allows one connection per provider and environment. Leave the current account linked and ask how the user wants to proceed.
2. For a supported key-based provider, call `create_provider_setup_link` with its provider ID and one environment. Include `product_id` only if the user wants the whole first import assigned to that product. For an account shared by several products, connect without a product and map its resources after the import. Give the short-lived link to the user in the current private conversation. They enter the provider credentials on RealMRR.
3. For a browser-only connection or OAuth flow, send the user to [Finances](https://founder.realmrr.app/finance). Use **Connect revenue** or **Connect a cost** and the provider's setup instructions there. For a provider without sandbox support, explain that limitation before you suggest a next step.
4. When the user finishes a setup link, check `get_connection_setup_status` with the returned `link_id` and the same environment. If it expired, generate a fresh link only when the user is ready to use it. If it is still pending, ask the user to finish the form.
5. Use `list_provider_connections` to check if the first import completed. A connected account can still have an import running or an import error. If the user wants a refresh and the account is ready, use `start_provider_sync` with its ID and environment. Honor any cooldown and read the status before you request another sync. Stop after a bounded check and report any sync that is still running.

## Assign imports

- Read `list_product_assignments` and, when relevant, `list_provider_units`. Use `assign_connection_product` for records with no provider resource ID. Pass `null` as `product_id` to clear that default.
- Use `assign_provider_unit` or `unassign_provider_unit` for a specific provider resource. Keep the connection's environment and use IDs from the reads. If the resource appears only in older records, check `list_financial_entries` for its `sub_unit_id`.
- A mapping can move historical amounts between products. Confirm the intended scope if the request leaves it unclear. Read the mapping and a relevant financial view after the change.

Finish setup by checking the product's financials. Name the connected revenue and expense sources, mention any unassigned records or pending imports, and help the user record costs those sources miss. Use [Manual bills and invoice PDFs](bills.md) for that step.
