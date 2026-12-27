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

## Deploy one pack from GitHub

1. In the repository, open **Settings → Secrets and variables → Actions** and add these repository secrets:
   - `AZURE_CLIENT_ID`
   - `AZURE_TENANT_ID`
   - `AZURE_SUBSCRIPTION_ID`
2. Configure an Azure identity for GitHub Actions with federated credentials for this repository and the `main` branch. Grant it permission to deploy resource group templates and create or update Sentinel alert rules in the target resource group (for example, an appropriately scoped deployment role plus Sentinel Contributor).
3. Open **Actions → Deploy Sentinel rule pack → Run workflow**.
4. Choose exactly one pack, enter the Azure resource group and Sentinel Log Analytics workspace name, and leave **Enable rules** off for the initial deployment.

The workflow runs `az deployment group create` against the selected template. It does not create a Log Analytics workspace or enable Sentinel on one. Deployment to Azure happens only when you manually run the workflow.

## Deploy locally with Azure CLI

After signing in with `az login` and selecting the intended subscription, deploy one template:

```bash
az deployment group create \
  --resource-group <resource-group> \
  --template-file 1-process-rules.json \
  --parameters workspaceName=<sentinel-workspace-name> enableRules=false
```

Replace the template filename to deploy another pack. Set `enableRules=true` only when you are ready to enable that pack's rules. Deploy one pack at a time and review the Azure deployment result before proceeding.

## Review notes

These files are ARM deployment templates, not standalone SPL source. Their rules already have KQL queries. This repository preserves the supplied queries and metadata; it does not independently prove behavioral equivalence with the original SPL or validate queries against a specific workspace schema.
