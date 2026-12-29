# Lab: MFA Fatigue and Account Takeover

Authorized lab, synthetic data. Condensed from the original lab report.

**Ticket:** nadia.kamel reported repeated Authenticator prompts at about 21:45 UTC on 2025-03-12.

**Data:** Entra ID sign-in logs (88 rows) and audit logs (13 rows), queried with KQL in Azure Data Explorer. All times are UTC.

## Findings

- **Spray and brute force ruled out as the cause.** The addresses that sent prompts had no wrong-password failures.
- **Prompt burst:** 9 denied MFA prompts from 203.0.113.77 between 21:47:10 and 21:57:15.
- **Success after the prompts:** the same IP signed in at 21:58:44, 89 seconds after the last prompt, with MFA completed.
- **Second detection explained:** ahmed.hegazy had 5 prompts over 50 minutes from a company VPN address. This is likely benign and needs user confirmation.

## Timeline

| Time | Event |
| --- | --- |
| 21:41:20 | The same IP tries another account, omar.sayed, and is stopped by MFA |
| 21:46:58 | nadia.kamel reaches the MFA step, so the password was already accepted |
| 21:47:10 to 21:57:15 | 9 denied prompts |
| 21:58:44 | Successful sign-in from the same IP |
| 22:02:50 | New Authenticator device registered |
| 22:04:10 | User svc-backup01 created |
| 22:05:20 | Attempt to add it to Global Administrator fails |
| 22:06:35 | svc-backup01 added to Application Administrator |
| 22:11:15 | New password credential added to an application |
| 22:15:40 | "Require MFA for all users" policy disabled |

**ATT&CK (successful records only):** T1136.003, T1098.003, T1098.001, T1556.009.

## Verdict

**True Positive, high confidence.**

**Not proven:** who approved the prompt, how the password was obtained, and any activity outside these two logs.

**Recommended, pending approval:** reset the password and revoke sessions, remove the new Authenticator device, disable svc-backup01, remove the new credential, re-enable the MFA policy, and review omar.sayed.

Queries: [mfa-queries.kql](mfa-queries.kql)
