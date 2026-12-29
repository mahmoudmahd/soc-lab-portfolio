# Lab: MacroTrace - Office Macro to PowerShell in Wazuh

Authorized lab, synthetic data. Condensed from the original lab report.

**Data:** 24 synthetic Sysmon and Windows Security events, loaded unchanged into a personal Wazuh 4.14.7 lab and searched in Discover. All times are UTC on 2025-06-10.

**Alert:** rule 100710, level 12, "Hidden encoded PowerShell started by Office application", on WIN10-LAB01 at 10:00:12.

## Process tree (linked by ProcessGuid)

| Time | Process | Parent | Integrity |
| --- | --- | --- | --- |
| 08:41:07 | explorer.exe | userinit.exe (not visible) | Medium |
| 09:59:41 | WINWORD.EXE opening Invoice_June.docm | explorer.exe | Medium |
| 10:00:12 | powershell.exe -NoP -W Hidden -Enc | WINWORD.EXE | Medium |
| 10:04:51 | schtasks.exe | powershell.exe | Medium |
| 10:06:32 | fodhelper.exe | powershell.exe | High |
| 10:06:33 | powershell.exe running update.ps1 | fodhelper.exe | High |
| 10:07:08 | net.exe creating user svc_backup | powershell.exe | High |

The encoded value was decoded offline as UTF-16LE and never run. It is a download-and-run command for hxxp://198[.]51[.]100[.]23/update[.]ps1. PowerShell event 4104 shows the same text.

## Key searches

| Purpose | Search | Hits |
| --- | --- | --- |
| Find the alert | `rule.id:100710` | 1 |
| Process creations on the host | `agent.name:WIN10-LAB01 and data.win.system.eventID:1` | 7 |
| Script block text | `data.win.system.eventID:4104` | 1 |
| Network connection | `data.win.system.eventID:3` | 1 |
| Registry changes | `data.win.system.eventID:13` | 2 |

## Verdict

| Question | Verdict | Confidence |
| --- | --- | --- |
| Execution | True Positive | High |
| Persistence (Run key, scheduled task, new administrator) | True Positive | High |
| Privilege escalation (fodhelper UAC bypass) | True Positive | High |
| Lateral movement from WS01 to SRV01 | True Positive | Medium |
| Lateral movement linked to WIN10-LAB01 | Not shown | Low |

**Unknown:** how the document arrived, what update.ps1 contains, and how the it.helpdesk credentials were obtained.

Escalation: [escalation-note.md](escalation-note.md)
