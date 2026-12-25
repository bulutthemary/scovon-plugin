---
name: competitor-analysis
description: Compare an app or game with its rivals on the App Store or Google Play - ratings, review complaints and keyword ranks. Use when the user names two or more apps, asks who competes with an app, or asks how an app compares with others in its category.
---

# Competitor analysis

Show where an app stands against its rivals with the Scovon connector.

## Steps

1. `compare_competitors` compares ratings, rating counts and low-star topics. Pass up to five rivals the user names. If the user names none, pass one category keyword and the report picks them.
2. To see who wins in search, add `find_keyword_opportunities` with two to five keywords.
3. To look at one rival more closely, use `analyze_review_sentiment` or `analyze_publisher`.

Step 1 usually answers the question. Offer steps 2 and 3 rather than running them unasked, because each live report uses credits. `analyze_publisher` uses 25 and needs a Pro or Studio plan, so tell the user before calling it.

For the same app on iPhone and Android, use `compare_store_performance` instead.

## Write the answer

1. State who leads and on what.
2. Give one table with rating, number of ratings and main complaint for each app.
3. Name one or two weaknesses rivals share that the user's app could use.
4. State the store, country and date.

## Limits to respect

- Compare ratings together with their sample sizes. A 4.8 from 200 ratings is weaker evidence than a 4.6 from 200,000.
- The reports contain no downloads or revenue. Do not estimate them.
- A rival missing from the results is unknown, not absent from the store.
