# Lab: Business Email Compromise Case File

Authorized lab, synthetic data. Condensed from the original case file CLAB-IR-2026-0318.

**Alert:** SA-2291, external mail forwarding rule on a finance mailbox. All times are UTC on 2026-03-18.

**Evidence set:** one SIEM alert, 19 sign-in records, one mailbox audit record, one IP reputation lookup and one declaration record. The originals were hashed and kept unchanged.

## Executive summary

A finance mailbox had repeated failed sign-ins followed by a success from the same source. A rule was then created to forward messages outside the company. One mailbox is known to be affected. Actual forwarding, payment diversion and financial loss are not established. No containment is documented. The incident response lead is asked to confirm severity and approve the actions below.

## Timeline

| Time | Event | Evidence |
| --- | --- | --- |
| 07:42:10 to 07:49:55 | 18 failed sign-ins from 203.0.113[.]45 | EV-02 |
| 07:51:03 | Successful sign-in from the same IP | EV-02 |
| 08:04:37 | Rule Forward-1 created with an external destination | EV-03 |
| 08:06:12 | SIEM alert generated | EV-01 |
| 08:12:40 | IP reputation score 78 out of 100 | EV-04 |
| 09:30:00 | Incident declared by the response lead | EV-05 |

## Facts and assessments

| Type | Statement | Confidence |
| --- | --- | --- |
| Fact | 18 failures and one success for one account from one IP | High |
| Fact | An external forwarding rule was created for the same account and IP | High |
| Assessment | The sequence fits a possible account takeover | Medium |
| Assessment | SEV-2 proposed because one finance account is affected | Not confirmed |
| Not established | Who signed in, whether mail was forwarded, whether money was lost | Needs more evidence |

**ATT&CK:** T1114.003 Email Forwarding Rule. Password spraying is not claimed, because only one account is shown.

Escalation: [escalation-package.md](escalation-package.md)

**Limits:** the KQL files were not run on a live cluster. Row counts were checked on the CSV files. One revision used an AI assistant for editing and consistency.
