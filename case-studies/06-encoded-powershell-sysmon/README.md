# Lab: Encoded PowerShell on a Windows Endpoint

Authorized lab. Condensed from the original investigation note. The lab login name was replaced with LAB\analyst.

**Setup:** one authorized test command run in an isolated Windows 11 virtual machine, with Sysmon and PowerShell logs collected by a personal Wazuh 4.14 lab. All times are UTC on 2026-12-11.

**Command seen:** `powershell.exe -NoProfile -WindowStyle Hidden -EncodedCommand dwBoAG8AYQBtAGkA`

**Decoded offline (UTF-16LE), never executed from the decoder:** `whoami`

## Process tree (linked by ProcessGuid)

| Time | Process | Parent | User | Integrity |
| --- | --- | --- | --- | --- |
| 13:06:14.566 | cmd.exe | explorer.exe | LAB\analyst | Medium |
| 13:06:59.832 | powershell.exe | cmd.exe | LAB\analyst | Medium |
| 13:07:00.726 | whoami.exe | powershell.exe | LAB\analyst | Medium |

## Checks around the run (13:01:59 to 13:11:59)

| Check | Result |
| --- | --- |
| Network connection (Sysmon 3) by the process | None found. Logging was confirmed working. |
| File creation (Sysmon 11) | 3 normal PowerShell start-up files |
| Registry change (Sysmon 13) | None found. The configuration covers only Run keys and ms-settings. |
| Script block (PowerShell 4104) | Text `whoami`, which matches the decoded command |
| Child processes | Only whoami.exe |
| File hash | SHA-256 matched the installed powershell.exe; VirusTotal hash search showed 0 of 69 |

Rule 92213 fired at level 15 on a normal PowerShell start-up file. It was not evidence of a download.

**ATT&CK (observed):** T1059.001, T1027.010, T1033.

## Verdict

**Benign Positive, high confidence. Do not escalate.** The activity matches one run recorded in the lab run log. Without that log, the same pattern would be rated undetermined and passed to Tier 2.

**What would change the verdict:** an Office parent process, an outbound connection, new persistence, or script block text that differs from the decoded command.

**Limits:** the explorer.exe start event was not collected, and registry coverage was partial.
