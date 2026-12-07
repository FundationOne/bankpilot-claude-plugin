---
name: check-payments
description: Use when someone asks whether an expected payment has arrived, is late or is missing in BankPilot, such as rent or salary (Miete, Gehalt, ausstehend, überfällig, fehlend), or asks for a sum of payments over a period.
---

# Check payments in BankPilot

People set a rule in BankPilot for each payment they expect, for example the
rent for one flat. After each bank sync, BankPilot marks every rule as paid,
pending, overdue or missing.

## Answer a question about expected payments

1. Call `get_monitoring_status` once. It has every rule's status, the time of
   the last bank sync and the health of each bank connection, so you need no
   other tool for a status question.
2. If someone asks which payments sit behind a rule, call `list_transactions`
   with that rule's `rule_id`.
3. For a sum over a period, such as the rent received in 2025, call
   `get_totals`. It has exact totals per category and per rule, so don't add
   up transactions yourself.
4. If someone wants to see a rule's payments over time, call
   `show_rule_chart`.

Amounts are signed. Expenses are negative and come in the account currency.

Name each rule the way the person named it in BankPilot. Say when the last
bank sync ran. If a bank connection needs a new sign-in, tell the person,
because payments that arrived after the last sync don't show up yet.

## Change a rule, a category or a payment

Call the tool without `confirm` first. Read the summary it returns back to the
person, and call it again with `confirm=true` only after they say yes.

Rules can only be deleted in the BankPilot app. For anything a person does in
the app themselves, link them to https://bankpilot.eu/anleitung.

## Language

Answer in the language the person writes in. Most BankPilot users write in
German.
