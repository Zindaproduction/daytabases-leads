---
name: find-business-leads
description: Finds, counts and prices lists of businesses to sell to in the USA and over 200 other countries. Use when the user wants business leads, prospects, a company list, a cold calling, email or mailing list, or asks how many businesses of some kind there are in a country, state or city.
---

# Find business leads

Uses the Daytabases tools: `find_countries`, `find_business_types`, `find_areas`, `count_and_price`, `create_order`, `get_order`.

## Steps

1. **Work out who they sell to.** Take the kind of business, the place and how they will make contact (phone, email or post) from what the user said. If the kind of business or the country is missing, ask one short question. Do not ask about anything they have already told you.
2. **Get the filter ids.** Call `find_countries` if the country code is not obvious, `find_business_types` for the kind of business, and `find_areas` for a state, region or city. If a type search finds nothing, try the plain trade name or a close synonym.
3. **Count and price.** Call `count_and_price`. Set must-have fields only for what they need: phone for calling, email for emailing. If they gave a number of records or a budget, pass the volume that fits it.
4. **Report back** in a few lines: how many businesses match, how many have a phone number, email or website, the price for the volume, and two or three of the masked sample records. Give the `list_url` when the tool returns one, so they can see the list on the website.
5. **Adjust if needed.** Too few: widen the area, add a neighbouring business type or drop a must-have field. Too many: narrow to a state or city. Say what you changed.

## Ordering

- Only call `create_order` when the user says they want to buy. No account is needed: it returns a payment link. Give the user the link, the price and what happens next: they pay by card on daytabases.com, then choose a password there to open their file.
- State the number of records, the filters and the total before creating the order. The user pays on daytabases.com; nothing is charged in the chat.
- Only use `download_with_credits` after the user confirms they want to spend their free records or credits.
- After they say they have paid, call `get_order` and give them the download link.

## Accuracy

- Quote counts and prices exactly as the tool returns them. Never estimate or round them up.
- Sample records are masked on purpose. Do not try to complete them.
- Some countries do not allow phone numbers or emails to be supplied for marketing. If the tool says so, tell the user and offer what is available there instead.
- If the user plans to call or email, mention once that they need to follow the marketing rules of the country they are contacting, including do-not-call lists and opt-outs.
