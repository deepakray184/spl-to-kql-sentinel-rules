# SPL to KQL Sentinel Rules

A public GitHub repository containing five Microsoft Sentinel ARM templates with 1,223 scheduled analytics rules converted from Splunk content to Kusto Query Language (KQL).

## Rule packs

| Pack | File | Rules |
| --- | --- | ---: |
| Process | `1-process-rules.json` | 426 |
| File and registry | `2-file-registry-rules.json` | 203 |
| Windows events | `3-windows-event-rules.json` | 247 |
| Cloud, network, and Linux | `4-cloud-network-linux-rules.json` | 127 |
| Linux | `sentinel_linux_rules_all.json` | 220 |

The templates already contain KQL queries. They target Microsoft Sentinel and use the workspace name parameter. Rule deployment is disabled by default (`enableRules=false`) so you can deploy and review a pack before turning detections on. The workspace should have the data connectors and tables required by the selected queries. Validate table and column availability for your environment before enabling rules. Deploying every pack would create 1,223 scheduled rules; check your workspace limits and existing rules first.

## Deploy to Azure

These are native Azure Portal template links. Azure Portal downloads the selected ARM template, then prompts you to sign in and provide the deployment details. The repository is public so Azure can read the templates without GitHub credentials.

| Rule pack | Deploy |
| --- | --- |
| Process | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fdeepakray184%2Fspl-to-kql-sentinel-rules%2Fmain%2F1-process-rules.json) |
| File and registry | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fdeepakray184%2Fspl-to-kql-sentinel-rules%2Fmain%2F2-file-registry-rules.json) |
| Windows events | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fdeepakray184%2Fspl-to-kql-sentinel-rules%2Fmain%2F3-windows-event-rules.json) |
| Cloud, network, and Linux | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fdeepakray184%2Fspl-to-kql-sentinel-rules%2Fmain%2F4-cloud-network-linux-rules.json) |
| Linux | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fdeepakray184%2Fspl-to-kql-sentinel-rules%2Fmain%2Fsentinel_linux_rules_all.json) |

After selecting a button, authenticate in Azure Portal, choose the subscription and existing resource group, enter the Sentinel workspace name, then review the deployment. `enableRules` defaults to `false`, so the rules deploy disabled. Enable them only after checking data availability, workspace limits, and existing rules. The target resource group and workspace must already exist, and the deployment identity needs permission to create or update Sentinel analytics rules. The four original templates ask for the `workspaceName` parameter; the added Linux template asks for `workspace`.

## Deploy locally with Azure CLI

After signing in with `az login` and selecting the intended subscription, deploy one template:

```bash
az deployment group create \
  --resource-group <resource-group> \
  --template-file 1-process-rules.json \
  --parameters workspaceName=<sentinel-workspace-name> enableRules=false
```

Replace the template filename to deploy another original pack. For the added Linux template, use `--template-file sentinel_linux_rules_all.json --parameters workspace=<sentinel-workspace-name> enableRules=false`. Set `enableRules=true` only when you are ready to enable that pack's rules. Deploy one pack at a time and review the Azure deployment result before proceeding.

## Source and attribution

The detection content is based on [Splunk Security Content](https://github.com/splunk/security_content), licensed under the Apache License 2.0. These files are ARM deployment templates with KQL queries, not raw SPL. The supplied KQL and metadata are preserved here; this repository does not independently prove equivalence with original SPL or validate queries against a specific workspace schema. This project is community-maintained and is not an official Splunk or Microsoft project.

## License

This repository is licensed under the [Apache License 2.0](LICENSE), consistent with the upstream Splunk Security Content license. See `LICENSE` for details.
