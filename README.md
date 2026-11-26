# Windows Security Monitoring and Alert Triage with Wazuh

A home SOC lab focused on monitoring Windows security events, investigating Wazuh alerts, and understanding account-related activity in a SIEM.

I generated controlled activity on my own Windows laptop, monitored the resulting alerts, and examined the associated security events.

This is a learning project conducted in a home lab, not a production deployment.

## 1. Objectives

- Deploy a Wazuh server in VirtualBox.
- Connect a Windows endpoint using the Wazuh agent.
- Generate controlled failed-logon activity.
- Simulate local account creation and administrator group membership changes.
- Examine the default Wazuh rules triggered by these activities.
- Correlate Wazuh alerts with Windows Security Event IDs.
- Document alert observations, limitations, and troubleshooting.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| SIEM | Wazuh |
| Deployment | Wazuh OVA in VirtualBox |
| Server CPU | 2 vCPU |
| Server Memory | Approximately 4 GB RAM |
| Network | VirtualBox Host-only |
| Wazuh Server IP | `192.168.56.103` |
| Monitored Endpoint | Personal Windows 10 laptop |
| Agent Name | `win-host-lab` |
| Windows Edition (captured) | Windows 10 Pro, build `10.0.19045.6466` |
| Wazuh Agent Version (captured) | `4.14.4` |
| Wazuh Server Version | [TO CONFIRM: Not captured] |

### Time Configuration

The terminal output stores event timestamps with the `+0000` offset (UTC). The Wazuh dashboard displayed local timestamps in UTC+5.

The event timeline below is converted to UTC+5. The local date is 26 November 2026.

## 3. Test Scenarios

Two controlled scenarios were performed.

### Test 1: Failed Network Logons

- Generated six failed network logon attempts.
- Used a nonexistent local account named `labfake`.
- Examined the resulting authentication alerts.

### Test 2: Local Account and Privilege Changes

- Created a temporary local account named `labtest`.
- Added the account to the Administrators group.
- Removed the account from the Administrators group.
- Deleted the temporary account.
- Verified that the account and its group membership no longer existed.

The activity was performed on my own machine. The temporary account was cleaned up after testing.

No credentials or passwords are included in this repository.

## 4. Detection Results

The following default Wazuh rules fired during the tests.

| Rule ID | Level | Observed Description |
|---|---:|---|
| 60122 | 5 | Logon Failure - Unknown user or bad password |
| 60109 | 8 | User account enabled or created |
| 60110 | 8 | User account changed |
| 60154 | 12 | Administrators Group Changed |
| 60111 | 8 | User account disabled or deleted |
| 60160 | 5 | Domain Users Group Changed |

### Event Timeline

The event relationships and timestamps below are visible in the terminal evidence. The raw timestamps were converted from UTC to UTC+5.

| Time (UTC+5, 26 Nov 2026) | Windows Event ID | Wazuh Rule | Level | Activity |
|---|---:|---:|---:|---|
| 00:07:47.657–00:07:55.487 | 4625 x6 | 60122 | 5 | Six failed logons for `labfake` |
| 00:08:16.954 | 4728 | 60160 | 5 | Group membership addition; target group reported as `None` |
| 00:08:16.977 | 4720 | 60109 | 8 | Local account created |
| 00:08:16.983 | 4722 | 60109 | 8 | Account enabled |
| 00:08:16.996 and 00:08:17.015 | 4738 x2 | 60110 | 8 | Account changed |
| 00:08:17.036 | 4732 | 60154 | 12 | Member added to Administrators |
| 00:08:22.134 | 4733 | 60154 | 12 | Member removed from Administrators |
| 00:08:22.142 | 4729 | 60160 | 5 | Group membership removal; target group reported as `None` |
| 00:08:22.144 | 4726 | 60111 | 8 | Local account deleted |

### Detection Observations

- Six separate level-5 alerts appeared for the six failed network logon attempts.
- Rule 60154 fired for both administrator group membership additions and removals.
- The Windows Event ID must be examined to distinguish the action.
- Rule 60160 is named "Domain Users Group Changed". It appeared on a non-domain machine, with the group name reported as `None`.
- A Wazuh rule description does not always provide enough context to interpret an event.
- The underlying Windows event data is important during alert investigation.

## 5. Alert Triage

### 5.1 Failed Logon Activity

**Wazuh Rule:** 60122  
**Level:** 5  
**Windows Event ID:** 4625

**Observed activity:**

Six failed network logon attempts were generated against the nonexistent local account `labfake`.

**Assessment:**

Repeated failed logons can be consistent with password guessing or a misconfigured client.

In this lab, the activity was deliberately generated for testing.

Wazuh generated six separate level-5 alerts using its default ruleset.

**Suggested analyst follow-up:**

- Examine the source IP address.
- Review the logon type.
- Identify other accounts targeted by the same source.
- Check for successful logons around the same time.

### 5.2 Local Account Creation and Administrator Membership

**Wazuh Rules:** 60109, 60110, 60154  
**Levels:** 8, 8, 12

**Observed activity:**

A temporary account named `labtest` was created, enabled, modified, and added to the Administrators group.

It was subsequently removed from the group and deleted.

**Assessment:**

Unexpected account creation followed by administrator group membership changes deserves investigation.

In this lab, the activity was intentional and performed for detection testing.

The level-12 alert associated with rule 60154 is particularly relevant when investigating administrator group changes.

**Suggested analyst follow-up:**

- Determine whether the account creation was authorized.
- Identify the user or process responsible for the change.
- Review activity performed by the new account.
- Verify whether administrator membership persisted.
- Check whether the account was removed or remains active.

### 5.3 Rule Descriptions Versus Event Data

**Rule 60154**

The rule fired for both adding and removing members from the Administrators group.

An analyst must inspect the Windows Event ID and associated event data to distinguish the action.

**Rule 60160**

The rule description refers to "Domain Users Group Changed".

However, this lab used a non-domain Windows machine, and the group name appeared as `None`.

**Unverified assumption:**

The meaning of `None` was not established during the project. No conclusion is made about its underlying cause.

The important observation is that analysts should examine the underlying event fields instead of relying exclusively on a Wazuh rule description.

## 6. MITRE ATT&CK Mapping

The terminal evidence shows the following MITRE tags attached to the captured Wazuh rules.

| Wazuh Rule | MITRE Technique | Technique Name |
|---|---|---|
| 60122 | T1531 | Account Access Removal |
| 60109 | T1098 | Account Manipulation |
| 60154 | T1484 | Domain Policy Modification |
| 60111 | T1098, T1531 | Account Manipulation; Account Access Removal |
| 60110 | Not shown in captured output | [TO CONFIRM] |
| 60160 | Not shown in captured output | [TO CONFIRM] |

These are the tags shown in the captured Wazuh rule output. They should not be treated as a claim that the simulated activity itself necessarily represents each technique.

Possible analyst hypotheses such as T1110 (Brute Force) for failed logons and T1136 (Create Account) for local account creation are not confirmed mappings in this evidence.

## 7. Configuration Assessment

The terminal evidence shows a Wazuh Security Configuration Assessment result for the CIS Microsoft Windows 10 Enterprise Benchmark v4.0.0.

**Reported score: 27% (below 30%).**

This result represents a configuration-hardening assessment of the personal Windows laptop.

It is separate from the account activity and alert triage scenarios documented above. It should not be interpreted as an incident or evidence of compromise.

## 8. Troubleshooting

During setup, the Wazuh indexer and manager encountered systemd startup timeouts on the 2-vCPU virtual machine.

The issue was addressed by increasing the systemd start timeout.

Both services subsequently started successfully and remained functional after a system reboot.

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## 9. Limitations

- One monitored Windows endpoint.
- Default Wazuh ruleset.
- Controlled activity in a home lab.
- No custom detection rules were developed.
- No production environment was involved.
- The tests cover only the specific activities documented here.
- Detection of other variations was not evaluated.
- The Wazuh server version was not captured; the endpoint screenshot shows agent version 4.14.4.

## 10. Evidence

The [evidence directory](evidence/) contains eight screenshots matched to their visible contents. Start with the [evidence index](evidence/README.md) for a description of each capture.

The screenshots show the Wazuh overview, Windows agent inventory, failed-logon results, administrator group alert, dashboard metrics, rule/MITRE output, and event correlation output.

## 11. Cleanup

The temporary `labtest` account was removed and deleted.

Its group membership was also removed and verified.

The test activity was completed on my personal Windows laptop.
