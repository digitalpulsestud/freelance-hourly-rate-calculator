# freelance-hourly-rate-calculator

An open-source Excel calculator that turns a take-home target into an honest client-facing hourly rate. Fill six yellow cells; the grey cells are plain spreadsheet formulas (no macros, no scripts, works in Google Sheets via import).

## The logic

1. **What you need to earn** - net target, tax/social %, business costs -> gross you must invoice.
2. **What you can actually bill** - weeks worked, hours per week, paid share of time -> real billable hours per year.
3. **Your rate** - gross / billable = minimum viable rate; +20% risk buffer = recommended client-facing rate.

Worked example (pre-filled): $40,000 net target, 22% contributions, $4,800 costs, 44 weeks, 40 h/week, 70% paid share -> 1,232 billable hours, $56,082 to invoice, **$45.52 minimum / $54.62 recommended per hour**.

Most freelancers quote `target / hours-worked` and forget unpaid time, downtime and costs. That is how a $55/hour business gets run at $19/hour.

## Files

- `rate_calculator.xlsx` - the calculator (Excel; imports cleanly into Google Sheets)
- `preview.png` - screenshot of the worked example

## If you want the full version

This is the free, single-tab edition. The paid [Freelance Pricing Kit](https://elarbilahcen.gumroad.com/l/freelance-pricing-kit) ($19) adds 5 more sheets (project quoting, client cost audit, raise-letter calculator, scope-for-price tradeoff, income tracker) and a 5-page playbook. Disclosure: that link is our product - this repo itself is MIT-licensed and yours to keep regardless.

## License

MIT. Use it, fork it, ship it in your own stack.

## More free tools

- [Freelance Invoice Ledger](https://github.com/digitalpulsestud/freelance-invoice-ledger) - track what you are owed
- [invoice-chaser-mini](https://github.com/digitalpulsestud/invoice-chaser-mini) - the 5-rung chase ladder as a CLI, drafts the reminder email

## Also from this store

- **client-profit-audit** — which projects actually made money? Post-project audit CSV in one command: [github.com/digitalpulsestud/client-profit-audit](https://github.com/digitalpulsestud/client-profit-audit)
