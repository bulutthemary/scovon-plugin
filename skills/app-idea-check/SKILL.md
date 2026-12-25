---
name: app-idea-check
description: Check a new app or game idea and its name against the App Store and Google Play - existing rivals, price levels, complaints nobody has solved, and similar titles. Use when the user describes an app they want to build, asks if a market is too crowded, or asks whether an app name is taken.
---

# App idea check

Test an app idea against what the stores already show, with the Scovon connector.

## Steps

1. Turn the idea into a short niche keyword that people would type in a store, such as "fridge recipes". Say which keyword you used.
2. `validate_app_idea` returns rivals, prices and shared complaints for that niche. It already covers `find_market_gaps`, so do not run both. A live report uses 10 credits. Mention the cost in the answer.
3. For the name, `research_app_name` shows identical and similar titles.
4. If the user is looking for a niche rather than testing one, use `find_market_gaps` for shared complaints or `find_abandoned_apps` for popular apps that are no longer updated.

## Write the answer

1. Give a clear view: promising, crowded or unclear, and the main reason.
2. List the strongest rivals with ratings and rating counts.
3. List complaints several of them share. These are openings, not proof of demand.
4. Suggest one inexpensive next test, such as interviews or a landing page.
5. State the store, country and date.

## Limits to respect

- The report does not measure demand, downloads or revenue. Say so when the user asks whether the app will succeed.
- A free name in the store is not trademark clearance.
