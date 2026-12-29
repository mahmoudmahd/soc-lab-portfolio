# Lab: Suspicious DNS and HTTP Capture

Authorized lab, synthetic data. Condensed from the original lab report.

**Evidence:** one packet capture, 325 packets over 121.602 seconds, from workstation 10.10.20.47. All times are UTC on 2026-03-17.

**SHA-256 of the capture:** `ba1ef6edb0dd1f8af22494e111b61698160fbfa1023c772b7a3a6a8a71c7e2df` (matched the published value)

## Display filters used

| Filter | Question | Packets |
| --- | --- | --- |
| `dns.flags.response == 0` | Which names were queried? | 41 |
| `dns.flags.rcode == 3` | Which replies were NXDOMAIN? | 16 |
| `dns.flags.response == 0 && len(dns.qry.name) > 50` | Any very long names? | 20 |
| `dns.qry.type == 16` | TXT queries and replies | 40 |
| `dns.qry.name contains "mirror-sync.test"` | How much DNS goes to that domain? | 40 |
| `http.request` | HTTP requests | 3 |
| `http.response` | HTTP responses | 3 |
| `http.host matches "^[0-9.]+$"` | Requests to a raw IP address | 2 |
| `http.user_agent && !(http.user_agent contains "Mozilla")` | Non-browser clients | 2 |
| `tls.handshake.type == 1` | TLS server names | 9 |
| `tcp.stream == 6` | The key download | 27 |

## Findings

| Finding | Frames | Confidence |
| --- | --- | --- |
| 16 NXDOMAIN replies for random-looking names within 1.7 seconds | 114 to 145 | Medium |
| 20 TXT queries with 58 to 64 character names, answered with a counter. This is the shape of DNS tunnelling. | 182 to 221 | High that the pattern is present |
| Two HTTP requests to 198.51.100.88 from a scripted client | 149, 158 | High |
| setup.exe returned 404, so that download failed | 149, 150 | High |
| q3-report.docx downloaded in full (18,432 bytes) and is really a Windows executable | 158, 177 | High |
| TLS session to an unfamiliar name 10 seconds after the TXT burst | 227 | Low |

SHA-256 of the downloaded object: `787573e89bf806b5ae9e11f536547f68dcaeedb03903ed5ce2b9eb41a719e2e3`. It was identified by type only and never opened or run.

**Excluded as normal:** the CDN, update and staff-portal traffic, based on resolved names, browser client and timing.

## Verdict

**Suspicious, escalate for endpoint evidence.** High confidence that this needs endpoint investigation. Malware execution is not confirmed.

**Limits:** a capture cannot show which process made the connections or whether the file was run. The TLS content is encrypted, and the DNS labels were not decoded.

**AI use:** an AI assistant helped draft text and filter syntax. All counts came from re-running the filters.
