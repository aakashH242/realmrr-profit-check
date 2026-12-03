# Workspace settings

Read the current record before you change it. Check the result after each change.

## Alerts

Use `get_recent_alerts` with the relevant environment. Open alerts have no resolved timestamp. To toggle a rule or update its threshold, find its ID and use `configure_alert_rule` with `environment: "both"`. Margin fractions use values such as `0.6` for 60%. Cost spikes use a multiple of the seven-day average. Sync failure rules have no threshold. Rule changes can trigger an alert. Use [Notifications](https://founder.realmrr.app/notifications) for channel or delivery settings.

## Public figures and directory listings

Read the product and check its public settings. Confirm the product and which figures the user wants to disclose. `set_product_visibility` takes `environment: "live"` and one of these modes.

| Mode | What visitors can see |
| --- | --- |
| `full` | Eligible live revenue, costs, profit, margin, and growth. A directory listing can also show eligible MRR. |
| `revenue` | Eligible live revenue and its growth. A directory listing can also show eligible MRR. |
| `percent` | Available margin and growth percentages, with amounts hidden. |
| `off` | No financial figures. An existing directory listing can stay online. |

Public figures use eligible live sources and the public reporting period. Private workspace totals can cover more data. Check the visibility response and open its public link through an anonymous view if you can. A missing link in `list_tracked_products` alone does not confirm that a listing came down.

Use **Public page and directory** in product settings to submit or take down the directory listing, edit its copy, FAQ, or images, and manage provider-specific opt-ins. A visibility change alone does not submit or remove a directory listing. Use the labels shown in the app when explaining what a mode will publish.

## Rename or remove an item

- To rename a tracked product, use `rename_tracked_product` with `environment: "both"`.
- Before using `delete_tracked_product`, confirm the product and explain that its public page comes down and its attributed financial records move to Unassigned. Use `environment: "both"`.
- Before using `disconnect_provider`, confirm the specific account and environment. The action removes its stored credentials, imported records, and mappings. Use the connection's `live` or `sandbox` environment.

## Accounting profile

Read the current settings with `get_accounting_profile` in `live`. Use `update_accounting_profile` in `live` for the values the user wants to change. Send the country and region together for a jurisdiction change. Check the returned settings and show what changed.
