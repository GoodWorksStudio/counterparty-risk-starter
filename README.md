# Counterparty Risk Check – starter kit

More Good Works Studio tools & free sample: https://goodworksstudio.github.io

![Demo: Counterparty Risk Check, CLEAR vs HIGH_RISK](https://raw.githubusercontent.com/GoodWorksStudio/counterparty-risk-starter/main/demo.gif)

By **Good Works Studio**.

This starter kit calls the Apify Actor **Counterparty Risk Check – OFAC, LEI Parent & Audit Receipt** and alerts Slack or email when a company is not `CLEAR`.

Store listing: https://apify.com/goodworksstudio/counterparty-risk-check-sanctions-lei-exclusions

## What you get

- Screening against OFAC SDN, UN Consolidated Sanctions, and HHS-OIG LEIE exclusions.
- GLEIF direct and ultimate parent companies screened too.
- A `CLEAR` / `REVIEW` / `HIGH_RISK` / `INCOMPLETE` verdict and a 0–100 risk score.
- An archive-ready Markdown compliance receipt on every company.

Price: $0.005 per run plus $0.025 per company screened. If a required list cannot load, the verdict is `INCOMPLETE` and the company check is not charged.

> **Transparent cost math:** **100 vendor screenings = $2.51** ($0.005 run start + $0.025 × 100), vs. $500+/month enterprise KYB/sanctions seats. No subscription. $0 charged if any sanctions list fails to load.

## Manual check vs. our output

Real results from a verified 512 MB run on December 27, 2026.

| | Manual or basic OFAC-only check | Our output |
| --- | --- | --- |
| Lists checked | Usually one list, OFAC SDN | OFAC SDN, UN Consolidated Sanctions, and HHS-OIG LEIE exclusions. That run loaded 19,635 + 1,008 + 84,316 = **104,959 official records**. |
| Parent companies | The named company only, so a listed parent can be missed | GLEIF direct and ultimate parents are screened too. Google LLC resolved to direct and ultimate parent **Alphabet Inc.** |
| Result | A name match, or nothing | One verdict: **CLEAR**, **REVIEW**, **HIGH_RISK**, or **INCOMPLETE**, with a 0–100 risk score and plain-English reasons |
| Audit trail | Often none, or a screenshot | Archive-ready Markdown compliance receipt with the UTC time, verdict, LEI and parents, each list's snapshot and record count, source URLs, and match evidence |
| If a list fails to load | A failed download can look like "no match" | Fails closed: the verdict is **INCOMPLETE**, and the company check is **not charged** |

| Company | Manual OFAC-only view | Our verdict | GLEIF parent check | Risk score | Receipt |
| --- | --- | --- | --- | ---: | --- |
| Google LLC (US) | No OFAC name match | **CLEAR** | Direct and ultimate parent: Alphabet Inc. (LEI 5493006MHB84DD0ZWV18). No parent hits. | 0 | CLEAR receipt below |
| Bank Mellat (IR) | OFAC SDN match | **HIGH_RISK** | No GLEIF LEI record resolved | 80 | HIGH_RISK receipt below, OFAC SDN match BANK MELLAT (ID 25019) |

## Copy-paste input

```json
{
  "companies": [
    {
      "name": "Google LLC",
      "country": "US"
    },
    {
      "name": "Bank Mellat",
      "country": "IR"
    }
  ],
  "includeParentWalk": true,
  "includeCourtCases": false
}
```

For one company, send `{ "companyName": "Google LLC", "country": "US" }`.

## Compliance receipt preview

From the verified 512 MB run on December 27, 2026 (build 1.0.7, run `MOgxkKjf7mdX7aBrH`). Google LLC returned `CLEAR`. Bank Mellat returned `HIGH_RISK`.

# Counterparty Compliance Screening Receipt

- **Screened Entity:** Google LLC
- **Country Input:** US
- **Screened At (UTC):** 2026-12-27T14:19:11.608Z
- **Screening Status:** COMPLETE
- **Risk Verdict:** **CLEAR**
- **Risk Score:** 0 / 100

## Verdict Reasons
- 0 matches across OFAC SDN, UN Consolidated Sanctions, HHS-OIG LEIE (direct & parent); active GLEIF LEI resolved.

## GLEIF LEI & Corporate Parent Hierarchy
- **LEI:** 7ZW8QJWVPR4P1J1KQY45 (GOOGLE LLC)
- **Entity Status / Registration:** ACTIVE / ISSUED
- **Jurisdiction / Location:** US-DE (WILMINGTON, US)
- **Direct Parent (GLEIF):** ALPHABET INC. (LEI: 5493006MHB84DD0ZWV18, US)
- **Ultimate Parent (GLEIF):** ALPHABET INC. (LEI: 5493006MHB84DD0ZWV18, US)

## Official Lists Screened
| Source | Status | Records Loaded | Snapshot / Last-Modified | Source URL |
| --- | --- | ---: | --- | --- |
| OFAC_SDN | ok | 19635 | Fri, 18 Dec 2026 16:32:31 GMT | https://sanctionslistservice.ofac.treas.gov/api/PublicationPreview/exports/SDN.CSV |
| UN_CONSOLIDATED_SANCTIONS | ok | 1008 | 2026-12-27T00:00:07.723Z | https://scsanctions.un.org/resources/xml/en/consolidated.xml |
| HHS_OIG_LEIE | ok | 84316 | Thu, 10 Dec 2026 14:38:09 GMT | https://oig.hhs.gov/exclusions/downloadables/UPDATED.csv |
| GLEIF_LEI | ok | - | - | https://api.gleif.org/api/v1/lei-records |
| GLEIF_PARENT_WALK | ok | - | - | https://api.gleif.org/api/v1/lei-records |
| COURTLISTENER_V4 | disabled | - | - | https://www.courtlistener.com/api/rest/v4/search/ |

## Match Evidence
- **0 matches** across 104,959 loaded official records (direct entity + resolved GLEIF parent entities).

> _Screening evidence from public government/registry feeds only; not a legal or compliance verdict._

# Counterparty Compliance Screening Receipt

- **Screened Entity:** Bank Mellat
- **Country Input:** IR
- **Screened At (UTC):** 2026-12-27T14:19:12.623Z
- **Screening Status:** COMPLETE
- **Risk Verdict:** **HIGH_RISK**
- **Risk Score:** 80 / 100

## Verdict Reasons
- OFAC SDN match (1 hit(s), top score 1.00)
- No GLEIF LEI record resolved (informational)

## GLEIF LEI & Corporate Parent Hierarchy
- No GLEIF LEI record matched.

## Official Lists Screened
| Source | Status | Records Loaded | Snapshot / Last-Modified | Source URL |
| --- | --- | ---: | --- | --- |
| OFAC_SDN | ok | 19635 | Fri, 18 Dec 2026 16:32:31 GMT | https://sanctionslistservice.ofac.treas.gov/api/PublicationPreview/exports/SDN.CSV |
| UN_CONSOLIDATED_SANCTIONS | ok | 1008 | 2026-12-27T00:00:07.723Z | https://scsanctions.un.org/resources/xml/en/consolidated.xml |
| HHS_OIG_LEIE | ok | 84316 | Thu, 10 Dec 2026 14:38:09 GMT | https://oig.hhs.gov/exclusions/downloadables/UPDATED.csv |
| GLEIF_LEI | ok | - | - | https://api.gleif.org/api/v1/lei-records |
| GLEIF_PARENT_WALK | no_lei | - | - | https://api.gleif.org/api/v1/lei-records |
| COURTLISTENER_V4 | disabled | - | - | https://www.courtlistener.com/api/rest/v4/search/ |

## Match Evidence
### Direct Sanctions Hits
- [OFAC_SDN] **BANK MELLAT** (ID: 25019, Program: IRAN] [SDGT] [IFSR, Match Score: 1)

> _Screening evidence from public government/registry feeds only; not a legal or compliance verdict._

Full dataset rows are in `sample-output.json`.

## Files

- `sample-input.json` — input used for the verified run
- `sample-output.json` — dataset rows, including `complianceReceiptMarkdown`
- `sample-output.csv` — the same verified rows as flat columns
- `llms.txt` — short factual summary for AI search and assistants
- `n8n-workflow.json` — import into n8n: dry-run, manual, weekly or webhook trigger → settings → vendor list → Counterparty Risk Check → compare each verdict with the screening log → append every result → Slack and email only for new or changed flags, with error alerts
- `make-blueprint-guide.md` — 3-step Make.com setup
- `mcp-config.json` — Apify MCP config pinned to this Actor

## n8n

1. Import `n8n-workflow.json`. The sticky notes on the canvas hold the full setup.
2. Click **Dry run with sample data (no accounts)** to see the verdict routes without credentials.
3. For live runs, add an Apify Header Auth credential on **Screen companies with Apify** (header `Authorization`, value `Bearer` plus your own Apify API token), and connect Google Sheets, Slack and Gmail.
4. In **Screening settings**, list companies in `companiesToScreen` (or set `vendorSource` to `sheet`), and replace the audit sheet, Slack and email placeholders. Create the Screening log tab with this header row: companyKey, companyName, country, riskVerdict, previousVerdict, change, riskScore, verdictReasons, matchEvidence, lei, leiLegalName, directParent, ultimateParent, failedSources, screenedAtUtc, screeningStatus, auditReceipt.
5. Set `dryRun` to false and test. A webhook POST can send `companyName` or a `companies` list and receives the results as JSON.

## MCP

```
https://mcp.apify.com?tools=goodworksstudio/counterparty-risk-check-sanctions-lei-exclusions
```

See `mcp-config.json`.
