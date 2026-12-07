# Terraform Deployment Template

The repository Terraform template attempts to provision Azure infrastructure,
create configured Foundry resources and agents, and deploy the application.

!!! warning "Review values before applying"
    The supplied `terraform.tfvars` is a demo configuration. Review regions,
    resource names, model availability, quotas, and subscription constraints
    before running an apply in your environment. The configured GPT-4o version is
    deprecated and both FLUX models have January 2027 retirement dates; check the
    [current model schedule](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule).
    The sample enables an ACR admin account and public Key Vault access and stores
    a storage connection string; protect Terraform state and review these settings.
    The documentation review did not execute an Azure deployment.

## Template files

| File | Purpose |
| --- | --- |
| [main.tf](https://github.com/Cloud2BR-MSFTLearningHub/Agentic-AI-Media-Assistant/blob/main/terraform-infrastructure/main.tf) | Defines the infrastructure resources and their relationships. |
| [variables.tf](https://github.com/Cloud2BR-MSFTLearningHub/Agentic-AI-Media-Assistant/blob/main/terraform-infrastructure/variables.tf) | Declares the configurable template inputs. |
| [terraform.tfvars](https://github.com/Cloud2BR-MSFTLearningHub/Agentic-AI-Media-Assistant/blob/main/terraform-infrastructure/terraform.tfvars) | Provides the demo deployment values to adapt for your environment. |
| [provider.tf](https://github.com/Cloud2BR-MSFTLearningHub/Agentic-AI-Media-Assistant/blob/main/terraform-infrastructure/provider.tf) | Configures Terraform providers. |
| [outputs.tf](https://github.com/Cloud2BR-MSFTLearningHub/Agentic-AI-Media-Assistant/blob/main/terraform-infrastructure/outputs.tf) | Exposes the resulting resource and application details. |

## Deploy

1. Review and update the [Terraform variable template](https://github.com/Cloud2BR-MSFTLearningHub/Agentic-AI-Media-Assistant/blob/main/terraform-infrastructure/terraform.tfvars).
2. Sign in with `az login` and select the target subscription. Ensure the caller
   can create the required role assignments; Contributor alone is insufficient.
3. Run `terraform init`, then review `terraform plan -var-file terraform.tfvars`.
4. Apply the approved plan with `terraform apply -var-file terraform.tfvars`.

## Deployment flow

```mermaid
graph TD
    A[az login] --> B[terraform init]
    B --> C{Terraform provisioning stage}
    C -->|Review| D[terraform plan]
    C -->|Apply| E[terraform apply]
    C -->|Remove resources| F[terraform destroy]
```

For prerequisites, screenshots, and the full provisioning procedure, open the
[Terraform deployment guide](https://github.com/Cloud2BR-MSFTLearningHub/Agentic-AI-Media-Assistant/blob/main/terraform-infrastructure/README.md).