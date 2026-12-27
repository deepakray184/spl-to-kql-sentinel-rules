# SPL to KQL Sentinel Rules

A private GitHub repository containing four Microsoft Sentinel ARM templates with 1,003 scheduled analytics rules converted from Splunk content to Kusto Query Language (KQL).

## Rule packs

| Pack | File | Rules |
| --- | --- | ---: |
| Process | `1-process-rules.json` | 426 |
| File and registry | `2-file-registry-rules.json` | 203 |
| Windows events | `3-windows-event-rules.json` | 247 |
| Cloud, network, and Linux | `4-cloud-network-linux-rules.json` | 127 |

The templates already contain KQL queries. They target Microsoft Sentinel and use the workspace name parameter. Rule deployment is disabled by default (`enableRules=false`) so you can deploy and review a pack before turning detections on. The workspace should have the data connectors and tables required by the selected queries. Validate table and column availability for your environment before enabling rules. Deploying every pack would create 1,003 scheduled rules; check your workspace limits and existing rules first.

## Deploy to Azure

Set up GitHub Actions authentication once:

1. Open **Settings → Secrets and variables → Actions** and add repository secrets `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, and `AZURE_SUBSCRIPTION_ID`.
2. Configure an Azure identity with federated credentials for this repository and the `main` branch. Grant it permission to deploy resource group templates and create or update Sentinel alert rules in the target resource group.
3. Select a pack below. Each button opens its own manually triggered GitHub Actions workflow. Enter the existing Azure resource group and Sentinel Log Analytics workspace name. Rules default to disabled so you can review the deployment first.

| Rule pack | Deploy |
| --- | --- |
| Process | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://github.com/deepakray184/spl-to-kql-sentinel-rules/actions/workflows/deploy-process.yml) |
| File and registry | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://github.com/deepakray184/spl-to-kql-sentinel-rules/actions/workflows/deploy-file-registry.yml) |
| Windows events | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://github.com/deepakray184/spl-to-kql-sentinel-rules/actions/workflows/deploy-windows-event.yml) |
| Cloud, network, and Linux | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://github.com/deepakray184/spl-to-kql-sentinel-rules/actions/workflows/deploy-cloud-network-linux.yml) |

These buttons start the matching GitHub Actions deployment workflow. They do not create a workspace or enable Sentinel on one. The selected workspace must already have the data connectors and tables required by its rules. Review workspace limits and existing rules before enabling a pack.

## Deploy locally with Azure CLI

After signing in with `az login` and selecting the intended subscription, deploy one template:

```bash
az deployment group create \
  --resource-group <resource-group> \
  --template-file 1-process-rules.json \
  --parameters workspaceName=<sentinel-workspace-name> enableRules=false
```

Replace the template filename to deploy another pack. Set `enableRules=true` only when you are ready to enable that pack's rules. Deploy one pack at a time and review the Azure deployment result before proceeding.

## Source and attribution

The detection content is based on [Splunk Security Content](https://github.com/splunk/security_content), licensed under the Apache License 2.0. These files are ARM deployment templates with KQL queries, not raw SPL. The supplied KQL and metadata are preserved here; this repository does not independently prove equivalence with original SPL or validate queries against a specific workspace schema. This project is community-maintained and is not an official Splunk or Microsoft project.

## License

This repository is licensed under the [Apache License 2.0](LICENSE), consistent with the upstream Splunk Security Content license. See `LICENSE` for details.
