# Sentinel SPL → KQL Detection Packs

<p align="center">
  <strong>1,223 Microsoft Sentinel analytics rules across five deployable ARM templates.</strong><br>
  Browse the coverage, choose a pack, and deploy it through Azure Portal.
</p>

<p align="center">
  <strong>1,223 rules</strong> &nbsp; · &nbsp; <strong>5 packs</strong> &nbsp; · &nbsp; <strong>14 ATT&amp;CK tactics</strong> &nbsp; · &nbsp; <strong>Disabled by default</strong>
</p>

## Coverage at a glance

The charts below are generated from the rule metadata in the five JSON templates. Tactic values count rule-to-tactic mappings, so one rule can appear under multiple tactics.

### Rules by pack

```mermaid
pie showData
    title Rules by detection pack
    "Process" : 426
    "File and registry" : 203
    "Windows events" : 247
    "Cloud, network, and Linux" : 127
    "Linux" : 220
```

### MITRE ATT&CK tactic mappings

```mermaid
pie showData
    title Tactic mappings (top tactics plus other)
    "Defense evasion" : 414
    "Privilege escalation" : 354
    "Persistence" : 254
    "Execution" : 194
    "Discovery" : 137
    "Credential access" : 93
    "Initial access" : 75
    "Impact" : 64
    "Other tactics" : 200
```

“Other tactics” combines Command and Control (56), Lateral Movement (54), Collection (45), Exfiltration (23), Reconnaissance (14), and Resource Development (8).

## Log sources covered

The queries reference these Microsoft Sentinel tables. The coverage count is the number of rules that query each table; one rule can use more than one table.

| Log table | What the rules look for | Packs | Rules referencing table |
| --- | --- | --- | ---: |
| `DeviceProcessEvents` | Endpoint process creation and command-line activity | Process | 426 |
| `DeviceRegistryEvents` | Endpoint registry changes | File and registry | 151 |
| `DeviceFileEvents` | Endpoint file activity | File and registry | 52 |
| `Event` | Windows event records, including Sysmon and PowerShell events | Windows events | 197 |
| `SecurityEvent` | Windows Security event records | Windows events | 50 |
| `Syslog` | Linux and Unix logs, including auditd, Linux Sysmon, SSH, and kernel activity | Cloud, network, and Linux; Linux | 279 |
| `AWSCloudTrail` | AWS API and control-plane activity | Cloud, network, and Linux | 20 |
| `CommonSecurityLog` | CEF-formatted network and security appliance logs | Cloud, network, and Linux; Linux | 21 |
| `OfficeActivity` | Microsoft 365 audit activity | Cloud, network, and Linux | 14 |
| `AuditLogs` | Microsoft Entra audit events | Cloud, network, and Linux | 7 |
| `AzureActivity` | Azure subscription and resource management activity | Cloud, network, and Linux | 4 |
| `DnsEvents` | DNS activity | Cloud, network, and Linux | 2 |
| `SecurityAlert` | Existing Sentinel alert records | Linux | 1 |

These counts are table-to-rule references, not distinct detections. One Linux correlation rule queries both `Syslog` and `CommonSecurityLog`, so the table counts add up to 1,224 references across 1,223 rules.

## Rule packs

| Pack | Coverage focus | Rules | Template |
| --- | --- | ---: | --- |
| Process | Process launches, command lines, and endpoint activity | 426 | [`1-process-rules.json`](1-process-rules.json) |
| File and registry | File activity, registry changes, and persistence | 203 | [`2-file-registry-rules.json`](2-file-registry-rules.json) |
| Windows events | Windows event logs, PowerShell, and Sysmon activity | 247 | [`3-windows-event-rules.json`](3-windows-event-rules.json) |
| Cloud, network, and Linux | Cloud, network, and Linux telemetry | 127 | [`4-cloud-network-linux-rules.json`](4-cloud-network-linux-rules.json) |
| Linux | Linux auditd and Syslog activity | 220 | [`sentinel_linux_rules_all.json`](sentinel_linux_rules_all.json) |

## Deploy to Azure

Choose a pack to open its template in Azure Portal. Sign in, select the subscription and existing resource group, enter the Sentinel workspace name, and review the deployment.

| Pack | Deploy |
| --- | --- |
| Process | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fdeepakray184%2Fspl-to-kql-sentinel-rules%2Fmain%2F1-process-rules.json) |
| File and registry | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fdeepakray184%2Fspl-to-kql-sentinel-rules%2Fmain%2F2-file-registry-rules.json) |
| Windows events | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fdeepakray184%2Fspl-to-kql-sentinel-rules%2Fmain%2F3-windows-event-rules.json) |
| Cloud, network, and Linux | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fdeepakray184%2Fspl-to-kql-sentinel-rules%2Fmain%2F4-cloud-network-linux-rules.json) |
| Linux | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fdeepakray184%2Fspl-to-kql-sentinel-rules%2Fmain%2Fsentinel_linux_rules_all.json) |

> **Safe by default:** every template sets `enableRules` to `false`. Rules are created disabled so you can review the deployment before enabling detections. Enabling all five packs would activate 1,223 scheduled rules; check workspace limits and existing rules first.

The target Log Analytics workspace and resource group must already exist. Confirm that the workspace has the data connectors and tables required by the selected detections. The original four templates ask for `workspaceName`; the Linux template asks for `workspace`.

### Deploy from Azure CLI

After `az login` and selecting the intended subscription, deploy a pack with:

```bash
az deployment group create \
  --resource-group <resource-group> \
  --template-file 1-process-rules.json \
  --parameters workspaceName=<sentinel-workspace-name> enableRules=false
```

Replace the template filename to deploy another original pack. For the added Linux template, use its `workspace` parameter:

```bash
az deployment group create \
  --resource-group <resource-group> \
  --template-file sentinel_linux_rules_all.json \
  --parameters workspace=<sentinel-workspace-name> enableRules=false
```

## Source and attribution

The detection content is based on [Splunk Security Content](https://github.com/splunk/security_content), licensed under the Apache License 2.0. These files are ARM deployment templates containing KQL queries, not raw SPL. The supplied queries and metadata are preserved here; this repository does not independently prove behavioral equivalence with original SPL or validate queries against a particular workspace schema. This project is community-maintained and is not an official Splunk or Microsoft project.

## License

Licensed under the [Apache License 2.0](LICENSE), consistent with the upstream Splunk Security Content license.
