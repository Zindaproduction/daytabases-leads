---
name: enrich-my-list
description: Checks a list of businesses the user already has and shows which missing details can be added. Use when the user has a spreadsheet, CSV or pasted list of companies in any country and wants phone numbers, emails, websites, addresses or decision makers added.
---

# Enrich a business list

Uses `enrich_my_list` and `enrich_price_guide` from Daytabases. No account is needed to check a list.

## Steps

1. Look at the columns the user has. One detail per business is enough: company name, phone number, website or email. City, country, address or postcode makes matching better.
2. Tell the user that the business columns will be sent to Daytabases to be matched, and leave out columns that are not needed, such as notes, prices or personal details about their own customers.
3. Call `enrich_my_list` with the column names and the rows exactly as given. Do not correct, guess or fill in values. The tool takes up to 10,000 rows an hour; for bigger lists, tell the user to upload the file on the Daytabases website instead.
4. Report: rows sent, businesses matched, how many can have each detail added, and the price. Give the `list_url`, where they choose the details and pay.
5. If few rows matched, say which column would help most, usually city and country or the website.

If the user only wants to know how it works or what it costs, call `enrich_price_guide` and do not ask for the list yet.

## Rules

- Nothing is ordered or charged by this check.
- Only sure matches count. Do not describe unmatched rows as wrong.
- Quote the numbers and price exactly as returned.
