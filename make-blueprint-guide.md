# Make.com setup: Counterparty Risk Check alert

By Good Works Studio.

Actor: https://apify.com/goodworksstudio/counterparty-risk-check-sanctions-lei-exclusions

## Step 1 — Start the scenario

Add a **Custom webhook** if a form or app should send the company name. For a manual test, you can run the HTTP module directly with the sample input.

## Step 2 — Call the Actor

Add **HTTP → Make a request**.

- URL: `https://api.apify.com/v2/acts/goodworksstudio~counterparty-risk-check-sanctions-lei-exclusions/run-sync-get-dataset-items?memory=512`
- Method: `POST`
- Header `Authorization`: `Bearer YOUR_APIFY_TOKEN`
- Header `Content-Type`: `application/json`
- Body type: Raw, JSON
- Request content:

```json
{
  "companies": [
    { "name": "Google LLC", "country": "US" },
    { "name": "Bank Mellat", "country": "IR" }
  ],
  "includeParentWalk": true,
  "includeCourtCases": false
}
```

Turn on **Parse response**. Each returned item has `query`, `riskVerdict`, and `complianceReceiptMarkdown`.

## Step 3 — Alert when the verdict is not CLEAR

Add an **Iterator** on the response array, then a **Router**.

- Route filter: `riskVerdict` is not equal to `CLEAR`.
- On that route, add **Slack → Create a Message** or **Email → Send an Email**.
- Message body: `complianceReceiptMarkdown`.

Companies with `CLEAR` need no alert. `INCOMPLETE` is not a clear result, so it should alert too. Cost is $0.005 per run plus $0.025 per completed company screening.
