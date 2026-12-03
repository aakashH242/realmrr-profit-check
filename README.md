# How much did I make?

An Agent Skill for RealMRR. Ask your agent what each product kept after fees, refunds, and bills. It can also help you set up a product, connect accounts, record expenses, and keep your workspace up to date.

## Install

Run this from your project directory. The Skills CLI will ask which agent to install it for.

```sh
npx skills add aakashH242/realmrr-profit-check --skill realmrr-profit-check
```

Then connect your agent to the RealMRR MCP server at `https://founder.realmrr.app/mcp`. Sign in to RealMRR first. Use read access to ask questions about your finances. Enable write access if you want your agent to make changes.

[Open RealMRR](https://founder.realmrr.app/) · [Connect an MCP client](https://realmrr.app/blog/how-to-connect-cursor-claude-desktop-live-revenue-profit-mcp) · [Read the skill](skills/realmrr-profit-check/SKILL.md)

## Try it

- “How much did I make last month after fees, refunds, and bills?”
- “Set up my new app in RealMRR. I use Stripe for sales and Vercel for hosting.”
- “Record a $19 USD monthly hosting bill for Papertrail starting November 1, 2026.”
- “Show my live and sandbox sales separately.”
