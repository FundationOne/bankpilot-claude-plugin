# BankPilot for Claude

In BankPilot you set a rule for each payment you expect on your bank account,
such as rent from a tenant or your salary. After each
bank sync, BankPilot marks every rule as paid, pending, overdue or missing.

With this plugin you can ask Claude about those payments in your own words,
for example "Ist die Miete für Wohnung 2 diesen Monat gekommen?" or "How much
rent did I get in 2025?". Claude looks up the answer in your BankPilot
account.

## What you need before you start

You need a BankPilot account at https://www.bankpilot.eu with at least one
bank account connected. The first time Claude uses the plugin, you sign in to
BankPilot and see the list of data Claude may read. In your BankPilot
settings you can hide single bank accounts from Claude, and you can
disconnect Claude there at any time.

## What Claude can read and change in BankPilot

The plugin connects Claude to the BankPilot MCP server at
https://bankpilot.eu/mcp. You sign in with OAuth, and Claude never sees
your bank login.

Claude can read your monitoring status, transactions, categories, rules,
account balances and the health of your bank connections. Claude can also
create or change a rule, set a payment's category and add a payment to a
rule or take it out. Claude makes such a change only after you say yes in
the chat. You delete rules in the BankPilot app.

The plugin also has a skill called `check-payments`. Claude uses it when you
ask whether a payment has arrived or how much you received over a period.

## Where your data goes

Claude sends your request to bankpilot.eu and gets back data from your own
BankPilot account. Through this plugin Claude talks only to bankpilot.eu,
and the plugin has no code that runs on your computer. Claude processes the answers under Anthropic's privacy
terms. BankPilot's own privacy policy is at https://www.bankpilot.eu/privacy.

The guide for the BankPilot app is at https://www.bankpilot.eu/anleitung. For
questions, write to info@bankpilot.eu.
