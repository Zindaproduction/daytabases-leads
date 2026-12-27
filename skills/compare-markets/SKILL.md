---
name: compare-markets
description: Compares business markets across countries, states or cities. Use when the user asks how big a market is, which country, state or city to target first, how to plan sales territories, or wants counts of a business type side by side.
---

# Compare markets

Uses `find_countries`, `find_business_types`, `find_areas` and `count_and_price` from Daytabases. No account is needed.

## Steps

1. Agree the kind of business, and the countries, states or cities to compare. If the user has no list of places, suggest up to eight sensible ones and say why.
2. Get the ids with `find_business_types` and `find_areas`. Several countries can go in one `count_and_price` call, which returns the count for each country. States and cities need one call each.
3. Keep it to about 12 calls. If more are needed, start with countries or states and go deeper only in the strongest ones.
4. Put the results in one table: place, businesses, with phone, with email, with website.
5. Say which place looks strongest and why, using only the counts and what the user told you about how they sell.

## Rules

- These are counts of businesses held in the Daytabases database, not an official statistic. Say so once.
- Quote counts exactly as returned.
- Do not create an order from this skill. If the user wants the list itself, use the find-business-leads skill.
