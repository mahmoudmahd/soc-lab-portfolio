# SOC Lab Portfolio

Mahmoud Kassab, entry-level SOC Analyst candidate.

All work here was done in authorized labs with synthetic or public training data. None of it is employment, and no real organization is described.

| Case study | Verdict and confidence |
| --- | --- |
| [01 LogonLens: suspicious logons and outbound traffic](case-studies/01-logonlens-siem-dashboard/) | Escalated as a lead. High confidence the password was guessed, medium that the transfer is linked. |
| [02 MacroTrace: Office macro to PowerShell in Wazuh](case-studies/02-macrotrace-wazuh-endpoint/) | True Positive. High confidence for execution, persistence and privilege escalation. |
| [03 MFA fatigue and account takeover](case-studies/03-mfa-fatigue-account-takeover/) | True Positive, high confidence. |
| [04 Business email compromise case file](case-studies/04-bec-incident-case-file/) | True Positive for the forwarding rule. Medium confidence in account takeover. |
| [05 Suspicious DNS and HTTP capture](case-studies/05-suspicious-dns-http-capture/) | Suspicious. High confidence that endpoint evidence is needed. |
| [06 Encoded PowerShell on a Windows endpoint](case-studies/06-encoded-powershell-sysmon/) | Benign Positive, high confidence. |

## Notes

- Lab login names and internal lab addresses were replaced before publishing.
- Account resets, blocks and host isolation are written as recommendations for approval. None were carried out.
- AI assistants were used in several labs. Each case study says how, where it was recorded.
