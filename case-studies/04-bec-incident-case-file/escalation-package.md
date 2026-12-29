# Escalation package: CLAB-IR-2026-0318 (lab, synthetic data)

**Status:** open. Incident declared. SEV-2 proposed, not confirmed. Containment not recorded.

**Bottom line:** 18 failed sign-ins came before a success from the same IP to the same finance account. An external forwarding rule was created 13 minutes later. Message forwarding, attacker identity and financial loss are not established.

## Indicators

| Indicator | Type | Note |
| --- | --- | --- |
| 203.0.113[.]45 | IP address | Observed in the sign-in and mailbox records |
| j.vendor@fabrikam-ext[.]example | Forwarding destination | Ownership and intent not verified |
| Forward-1 | Mailbox rule | Business approval not supplied |

## Recommended actions (approval required, none carried out)

| Action | Risk if not taken | Approver |
| --- | --- | --- |
| Reset the password | Repeated unauthorized access | SOC Manager |
| Revoke active sessions | Existing access may continue after the reset | SOC Manager |
| Record, then disable Forward-1 | More mail could leave the company | Response lead |
| Assess and block the sign-in IP | More attempts from the same address | Response lead |

## Open questions

1. Who performed the sign-in, and was it authorized?
2. Was the forwarding rule approved for business use?
3. Were any messages forwarded, read or deleted?
4. Was any payment changed?
5. Were other accounts affected?

**Request:** confirm severity and ownership, approve or reject each action, and obtain the message trace and wider sign-in logs. Closure is not requested.
