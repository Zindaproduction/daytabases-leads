# Daytabases Lead Finder

A Claude plugin for finding business leads anywhere in the world. It connects Claude to [Daytabases](https://daytabases.com), a database of over 170 million businesses in more than 200 countries, and adds three skills.

| Skill | What it does |
| --- | --- |
| `find-business-leads` | Counts and prices a prospect list by business type and place, with masked sample records, and creates an order if you ask for one |
| `compare-markets` | Compares how many businesses there are across countries, states or cities |
| `enrich-my-list` | Checks a list you already have and shows which phone numbers, emails, websites and other details can be added |

## Install in Claude Code

```
/plugin install daytabases-leads --marketplace Zindaproduction/daytabases-leads
```

## Try it

- "How many dentists in Texas have a phone number, and what would 1,000 cost?"
- "Which five US states have the most roofing contractors?"
- "Here is my list of restaurants. How many websites and phone numbers can you add?"

## Accounts and payment

Counts, prices, samples and list checks need no account. Creating an order, using free records and fetching files need a free Daytabases account, and Claude asks you to sign in when that is needed. Payment is by card on daytabases.com. Nothing is charged inside Claude.

## What this plugin sends and fetches

The plugin contains instructions and one connection. It has no scripts, hooks or background processes, and it stores nothing on your computer.

It connects to one server, `https://daytabases.com/mcp`, and only when Claude uses one of its tools.

- **Sent:** the filters you ask for (countries, business types, places, must-have fields and number of records). When you ask for a list to be checked, the columns and rows of that list. When you order, the order details.
- **Fetched:** counts, prices, masked sample records and links. When you are signed in, your own free records, credits, orders and files.

Lists sent for checking are used to match your businesses and to show you the result page. See the [privacy notice](https://daytabases.com/privacy.php) and [terms](https://daytabases.com/terms.php).

## Data sources, legal basis and opt-out

Records come from public business registers, open map and listing data, businesses' own websites and public social pages, and data partners who collected them lawfully. Some records include personal data, such as a decision maker's name or a named work email. Our legal basis is legitimate interests for B2B marketing.

Anyone listed can be removed or object by using the form on our [privacy page](https://daytabases.com/privacy.php) or by emailing support@daytabases.com. We suppress them from all future files, normally within 2 working days.

## Using the data

Phone numbers and emails are supplied only where the country's law allows them for business marketing. Every order comes with a 12-month licence for your own marketing. You are responsible for following the marketing rules of the countries you contact, including do-not-call lists and opt-outs.

## Help

Email support@daytabases.com or read the [guide](https://daytabases.com/ai.php).

Licensed under the MIT License. The licence covers the files in this repository, not the business data.
