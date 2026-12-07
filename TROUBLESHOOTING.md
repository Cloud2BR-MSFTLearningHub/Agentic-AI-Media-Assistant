# Troubleshooting Guide - Overview

Costa Rica

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/) [Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-12-06

----------

Use this guide for the media assistant demo. It does not replace the error
details from Terraform, Azure, the application, or the relevant service.

## Model deployment or inference failure

Check the exact model name, version, deployment type, region, subscription
access, quota, and API supported by the workload. The checked-in configuration
uses models with upcoming retirement dates. In particular, `gpt-4o` version
`2024-08-06` is deprecated and scheduled to retire April 14, 2027, while
`FLUX.1-Kontext-pro` version 1 and `FLUX.2-pro` version 1 are scheduled to
retire January 5 and January 20, 2027. See the current
[retirement schedule](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule)
and verify Sora and all other model availability before applying.

Quota approval does not make an unavailable or retired model usable. Test
replacement model and API behavior before changing the deployment.

## Local tools or authentication

- The container uses Python 3.11. Install a compatible local Python version,
  Terraform 1.5 or later, and Azure CLI. The local provisioning scripts invoke
  both `pwsh` and `PowerShell`, so check both command names and host compatibility.
  Review package compatibility before installation.
- Sign in with `az login` and use `az account show` to confirm the intended
  tenant and subscription. Verify access before rerunning a plan.
- Terraform creates role assignments; deployment permissions must include
  `Microsoft.Authorization/roleAssignments/write` at the appropriate scope.
  Contributor alone does not grant that permission.
- If an agent or web app receives authorization errors, check the exact identity,
  required resource permissions, scope, and role propagation. Do not grant broad
  access merely to bypass an error.

## Key Vault and network access

Check DNS, routing, firewall rules, the caller's identity, and Key Vault data
access. The sample enables public Key Vault network access and uses a permissive
network default for that setting; a private endpoint alone does not disable
public access. If public access is disabled, run Terraform from a network that
can reach the private endpoint and resolve its private DNS. Do not open the vault
or other resources to all networks as a generic troubleshooting step.

## Container build or app startup

Review the ACR build and App Service logs for dependency, image pull, and startup
errors. Confirm the registry, image tag, managed identity, and pull permissions.
The sample enables the ACR admin account; review that setting and use the
organization's approved authentication and network controls. A successful image
build alone does not prove that the app can reach its models or agents.

## Terraform state or resource conflict

Use `terraform plan` to inspect proposed changes. Verify the backend, selected
subscription, and ownership of existing resources before considering an import.
If the state is locked, determine whether another operation is active; force
unlock only a known stale lock that you own. Do not delete state or destroy
resources as a routine retry.

The state can contain sensitive values, including the storage connection string.
Secure the backend, restrict access, and avoid attaching state or secrets to
support tickets. Terraform logs can also contain sensitive information; redact
them before sharing.

## Further help

Check [Azure Service Health](https://status.azure.com/) and the
[repository issues](https://github.com/Cloud2BR-MSFTLearningHub/Agentic-AI-Media-Assistant/issues).
When reporting a problem, include sanitized errors, the failed stage, and relevant
versions without credentials, personal data, or sensitive state.
