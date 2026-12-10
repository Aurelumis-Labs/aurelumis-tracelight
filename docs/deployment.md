# Azure dev deployment and teardown

## Purpose

JIRA-0004 (delivered on Azure Pipelines, migrated to GitHub Actions in KAN-151) adds an initial Azure deployment slice for the current single-service application. It creates a low-idle-cost dev environment, publishes an immutable image, deploys it to Azure Container Apps, verifies `/health`, and keeps the prior healthy revision available for rollback.

The two-service investigation/sample split in ADR 0002 remains a separate implementation gate. This workflow does not claim that the complete ADR topology is already implemented.

## GitHub and Azure prerequisites

Workflows: `.github/workflows/deploy.yml` (validate, deploy, smoke test, rollback) and `.github/workflows/destroy.yml` (guarded teardown). Both authenticate with OIDC workload identity federation, so no Azure secret is stored in GitHub.

### 1. Entra application with federated credentials

Create a Microsoft Entra application (or user-assigned managed identity) for deployment and add these federated credentials. Issuer `https://token.actions.githubusercontent.com`, audience `api://AzureADTokenExchange`:

| Purpose | Subject |
|---|---|
| Validate / what-if (no environment) | `repo:Aurelumis-Labs/aurelumis-tracelight:ref:refs/heads/main` |
| Deploy jobs | `repo:Aurelumis-Labs/aurelumis-tracelight:environment:tracelight-dev` |
| Teardown | `repo:Aurelumis-Labs/aurelumis-tracelight:environment:tracelight-dev-destroy` |

### 2. Repository secrets

| Secret | Purpose |
|---|---|
| `AZURE_CLIENT_ID` | Client ID of the Entra application |
| `AZURE_TENANT_ID` | Directory (tenant) ID |
| `AZURE_SUBSCRIPTION_ID` | Target subscription; every run verifies the login selected it |
| `BUDGET_CONTACT_EMAIL` | Budget alert recipient; used by validation and deployment |

These are identifiers, not credentials, but keep them as secrets and never commit them to YAML.

### 3. GitHub Environments

Create environments named:

- `tracelight-dev`
- `tracelight-dev-destroy`

Add required reviewers to `tracelight-dev-destroy`. For the first deployment, also protect `tracelight-dev`, or run the workflow manually (**Actions > Deploy dev > Run workflow**) and review the `what-if` output before approving mutation. After the first validated deployment, the workflow runs on relevant changes merged to `main`.

### 4. Branch protection

Require the `CI` workflow checks and a pull request review on `main`.

## Required Azure permissions

The federated identity must be able to:

- create the resource group and subscription-scoped budget;
- deploy Container Registry, Log Analytics, Application Insights, managed identity, Container Apps environment, and Container App resources;
- build and push an image in ACR;
- create the runtime identity's `AcrPull` assignment;
- delete the subscription budget and dev resource group when teardown is approved.

Creating role assignments requires `Microsoft.Authorization/roleAssignments/write`. Azure `Contributor` does not include that permission. Bootstrap with the narrowest practical combination of resource deployment permission and Role Based Access Control Administrator or User Access Administrator, then reduce scope after the assignment model is established.

## Deployment flow

1. Compile both Bicep entry points.
2. Verify the federated login selected the expected subscription.
3. Validate the subscription deployment and run `what-if`.
4. Create/update the resource group, CA$20 monthly budget, ACR Basic, observability resources, managed identity, and Container Apps environment.
5. Build the Docker image in ACR with the full Git commit SHA.
6. Capture the currently healthy Container Apps revision.
7. Deploy the new immutable revision.
8. Retry `https://<app-fqdn>/health` and upload the response as a workflow artifact.
9. If the smoke test fails and a previous healthy revision exists, reactivate it and route 100% of traffic back to it.

Budget notifications are alerts, not hard spending caps.

## Cost controls

- Container Apps min replicas: 0
- Container Apps max replicas: 1
- Azure Container Registry: Basic
- Log Analytics retention: 30 days
- One shared resource group for billable workload resources
- Monthly budget notifications at 80% actual and 100% forecast

Scale-to-zero avoids active replica compute charges while idle, but ACR storage, log ingestion/retention, and other resource usage can still incur charges until resources are removed.

## Teardown

Run **Actions > Destroy dev** manually and enter exactly:

`DELETE-TRACELIGHT-DEV`

The workflow verifies the expected subscription, deletes the subscription-scoped budget, deletes `rg-tracelight-dev-cac`, waits for Azure to finish, and confirms the resource group no longer exists.

Deleting the resource group stops future usage charges for resources in that group after deletion completes. It does not cancel or refund charges already incurred. Some Azure services retain soft-deleted metadata for a recovery period; verify Cost Management after teardown and check for resources created outside the intended resource group.

## Post-deployment checks

- Open the Container App FQDN and confirm the browser UI loads.
- Confirm `/health` reports `healthy`.
- Confirm the deployed revision image tag equals the Git commit SHA.
- Confirm the sample failure endpoints remain synthetic and do not affect the health probe.
- Confirm the budget exists and has the intended notification recipient.
- Confirm Log Analytics retention is 30 days.
- Record the successful GitHub Actions run and deployed revision in project validation evidence.
