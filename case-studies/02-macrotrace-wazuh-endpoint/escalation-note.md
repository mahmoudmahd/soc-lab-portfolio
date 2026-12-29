# Tier 1 to Tier 2 escalation: MacroTrace (lab, synthetic data)

**Escalate:** yes, high priority. All times are UTC on 2025-06-10.

**Bottom line:** on WIN10-LAB01, Word started hidden encoded PowerShell under LAB\labuser at 10:00:12. It connected to 198[.]51[.]100[.]23 on port 80, wrote a script, and set up persistence and a new local administrator.

## Timeline

| Time | Event |
| --- | --- |
| 10:00:13 | Connection to 198[.]51[.]100[.]23:80 |
| 10:00:41 | update.ps1 written to C:\Users\Public |
| 10:02:14 | Run key value OneDriveSync created |
| 10:04:51 | Scheduled task UpdateCheck created |
| 10:06:30 | ms-settings key written, followed by the fodhelper UAC bypass |
| 10:07:10 | Account svc_backup created |
| 10:07:13 | svc_backup added to Administrators |
| 10:14:05 to 10:14:09 | WS01 to SRV01: explicit credentials for it.helpdesk, type 3 logon, PsExec service |
| 10:21:40 | WMI provider started PowerShell on SRV01 as it.helpdesk |

## ATT&CK (observed)

T1204.002, T1059.001, T1027.010, T1105, T1547.001, T1053.005, T1548.002, T1136.001, T1098.007, T1021.002, T1569.002, T1033, T1016, T1047. Suspected only: T1036, T1078.

## Recommended, pending approval (nothing was carried out)

1. Isolate WIN10-LAB01, and consider SRV01 and WS01.
2. Disable svc_backup and reset the labuser and it.helpdesk passwords.
3. Preserve, then remove, the Run key value, the scheduled task and the ms-settings key.
4. Collect update.ps1 for analysis.
5. Block 198[.]51[.]100[.]23 at the network edge.
6. Search other hosts for the same hashes, names and parent processes.
