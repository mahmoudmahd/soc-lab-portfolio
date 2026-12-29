# Lab: LogonLens - Suspicious Logons and Outbound Traffic

Authorized lab, synthetic data. Condensed from the original lab report.

**Question:** were the failed logons and the unusual outbound traffic on 2026-03-17 related?

**Data:** Windows logons (23 rows), Entra ID sign-ins (28 rows) and outbound traffic (19 rows), loaded into an Azure Data Explorer free cluster. All times are UTC.

**What was done:** queried failures by source, checked for a success after the failures, linked the logon to outbound traffic by host name, and built a five-tile dashboard with a time-range filter.

## Findings

| Finding | Evidence | Confidence |
| --- | --- | --- |
| Password guessed for a.mansour on WS-FIN-07 | 8 failed RDP logons from 192.0.2.55 (10:00:10 to 10:03:40), then a success from the same IP at 10:05:00 | High |
| Large transfer from the same host (lead) | 630 MB in 6 flows and 17 connections to 203.0.113.99:4444, 10:12 to 10:52 | Medium that it is linked to the logon |
| Cloud password spray with one success | 12 users tried once each from 203.0.113.77; tarek.n succeeded at 14:15 with single-factor sign-in | High for the spray, medium for compromise |
| Windows spray on SRV-APP01 | 8 failures on 7 accounts from 198.51.100.61, no success | High that it was an attempt |

**Decision:** escalate the first two findings to Tier 2 together, and the third to the identity team.

## Checks

- Each query had an expected answer written before it was run.
- Every summary was compared with the raw rows.
- Host names differ in case between tables. A case-sensitive join would miss 2 of 9 flows.
- A normal user typo (m.salem, one failure) is not flagged.

## Limits

- The outbound table has no process or user field, so it cannot show which session sent the traffic or what it contained.
- The Sentinel workbook was written by hand and tested as an Azure Data Explorer dashboard, not in Sentinel.

**AI use:** an AI assistant drafted and ran the queries. Results were checked against expected answers and raw rows.

Queries: [key-queries.kql](key-queries.kql)
