# Evidence

This directory contains the screenshots captured during the Wazuh home SOC lab. The filenames now describe the visible contents of each image.

## Screenshot index

| File | What it shows |
|---|---|
| [01-wazuh-overview.jpg](01-wazuh-overview.jpg) | Wazuh overview dashboard: agent status and last-24-hour alert severity totals |
| [02-windows-agent-inventory.jpg](02-windows-agent-inventory.jpg) | Endpoint inventory showing `win-host-lab`, Windows 10 Pro, and Wazuh agent version 4.14.4 |
| [03-failed-logon-query.jpg](03-failed-logon-query.jpg) | Threat Hunting query filtered for Windows Event ID 4625; six matching events |
| [04-failed-logon-alerts.jpg](04-failed-logon-alerts.jpg) | Six failed-logon results for `win-host-lab`, rule 60122, level 5 |
| [05-administrators-group-alert.jpg](05-administrators-group-alert.jpg) | Event ID 4732 result: Administrators Group Changed, rule 60154, level 12 |
| [06-authentication-failure-dashboard.jpg](06-authentication-failure-dashboard.jpg) | Dashboard filtered for Event ID 4625: six total events, six authentication failures, zero successes |
| [07-wazuh-rule-and-mitre-validation.jpg](07-wazuh-rule-and-mitre-validation.jpg) | Terminal output checking event counts and the MITRE tags attached to selected Wazuh rules |
| [08-windows-event-correlation-and-sca-results.jpg](08-windows-event-correlation-and-sca-results.jpg) | Terminal output correlating Windows Event IDs with Wazuh rule IDs, timestamps, target account names, and the CIS SCA score |

## What the screenshots support

- The agent inventory shows one active Windows endpoint named `win-host-lab`. It reports Windows 10 Pro build `10.0.19045.6466` and Wazuh agent version `4.14.4`. This is the **agent** version; the Wazuh server version was not captured.
- The overview screenshot shows 0 active and 2 disconnected agents, while the separate endpoint inventory shows 1 active agent. These are different dashboard snapshots and should not be interpreted as simultaneous status readings.
- The failed-logon query returns six Event ID 4625 records. The alert list shows six level-5 alerts under rule 60122.
- The administrator-group screenshot shows Event ID 4732 and rule 60154 at level 12. The terminal output also records Event ID 4733 under the same rule, supporting the observation that the rule fired for both membership addition and removal.
- The terminal output records the following event/rule relationships: 4625 → 60122; 4728 → 60160; 4720 and 4722 → 60109; 4738 → 60110; 4732 and 4733 → 60154; 4729 → 60160; and 4726 → 60111.
- The terminal output shows the MITRE tags recorded by the rules for 60122, 60109, 60154, and 60111. It does not show a MITRE tag for 60110 or 60160 in the captured output.
- The SCA output identifies the CIS Microsoft Windows 10 Enterprise Benchmark v4.0.0 and a score below 30% (27).

## Timestamp note

The raw timestamps in the terminal output use the `+0000` offset (UTC). The Wazuh dashboard displayed the corresponding local times in UTC+5. The project README timeline uses UTC+5 and the date shown by that local conversion.

## Privacy review

The screenshots were visually reviewed. No password, API key, or access token is visible. The screenshots do show private lab-network IP addresses, the lab VM prompt `wazuh-user@wazuh-server`, and the test account names `labfake` and `labtest`. The IP addresses are private network addresses, not public endpoints. Review these details before reusing the screenshots outside this lab portfolio.

The original image content has been preserved; only the filenames and repository paths were changed.
