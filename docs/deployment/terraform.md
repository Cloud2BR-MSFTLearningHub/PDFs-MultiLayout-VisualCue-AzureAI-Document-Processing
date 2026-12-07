# Terraform Deployment

The Terraform template provisions the Azure resources used by this solution, including Storage, Azure AI services, Cosmos DB, Key Vault, Application Insights, and the Function App.

## Template Files

| File | Purpose |
| --- | --- |
| `main.tf` | Defines the Azure resources and their relationships. |
| `variables.tf` | Declares configurable input values. |
| `provider.tf` | Configures the Terraform providers. |
| `terraform.tfvars` | A deployment-specific file you create locally; it is not included in the repository. |
| `output.tf` | Exposes created resource values. |

## Deployment Flow

```mermaid
flowchart TD
    A[az login] --> B[terraform init]
    B --> C{Provisioning stage}
    C -->|Review| D[terraform plan]
    C -->|Deploy| E[terraform apply]
    C -->|Remove resources| F[terraform destroy]
```

!!! warning "Review deployment values"
    Create `terraform.tfvars` with environment-specific values before running Terraform. This historical template grants broad roles, puts service keys in app settings and Terraform state, and has not been validated with the current function code. Review and remediate it, protect state, and test in a nonproduction subscription before applying.

```sh
cd terraform-infrastructure
az login
terraform init
terraform plan -var-file terraform.tfvars
terraform apply -var-file terraform.tfvars
```

For screenshots, parameter guidance, and the complete Terraform walkthrough, see the [canonical Terraform guide](https://github.com/Cloud2BR-MSFTLearningHub/PDFs-MultiLayout-VisualCue-AzureAI-Document-Processing/blob/main/terraform-infrastructure/README.md).