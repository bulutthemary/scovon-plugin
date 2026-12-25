---
name: aso-audit
description: Audit an app's App Store or Google Play page and its search keyword ranks. Use for ASO, app store optimization, store listing, metadata, screenshots or keyword ranking questions, or when the user asks why an app is hard to find in the store.
---

# ASO audit

Check how well an app can be found and how complete its store page is, with the Scovon connector.

## Steps

1. `audit_app_listing` shows which parts of the store page are present and which are missing.
2. `find_keyword_opportunities` shows the app's rank for two to five keywords and the rivals above it. If the user gives no keywords, propose terms that fit the app and say you chose them.
3. For Türkiye versus the United States, `analyze_localization_gaps` shows how the two pages differ.

Run only the steps the question needs. A question about ranks needs step 2 alone.

## Inputs

- App name, App Store ID or Google Play package.
- Store and country: as the user states. Otherwise the App Store and the main country of the user's language. Name the choice in the answer.
- Keep keywords in the language people search in. Do not translate them.

## Write the answer

1. A short verdict: what holds the app back most.
2. A table of keywords with the app's rank and the apps ahead of it.
3. Up to five fixes in order of likely effect, each tied to something the report shows.
4. The country and date of the check.

## Limits to respect

- Ranks cover the top ten results. "Not in the top ten" does not mean "not ranked".
- The reports contain no search volume. Do not estimate it.
- Screenshots are counted, not viewed. Do not judge their design.
