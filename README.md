# DevOps Winter Arc — Day 51: Terraform Fundamentals (IaC)

A hands-on introduction to **Infrastructure as Code (IaC)** using Terraform. This lab demonstrates the core Terraform lifecycle by managing a local file (`hello.txt`) with the `hashicorp/local` provider—allowing safe practice of `init`, `fmt`, `validate`, `plan`, `apply`, state inspection, and `destroy` without creating billable cloud resources.

---

## Learning Objectives

* Explain **Infrastructure as Code (IaC)** and its benefits.
* Understand Terraform **providers**, **resources**, **variables**, **outputs**, and **state**.
* Execute the standard Terraform workflow: `init`, `fmt`, `validate`, `plan`, and `apply`.
* Inspect Terraform state safely without modifying state files manually.
* Review execution plans before applying or destroying resources.

---

## Core Concepts

| Concept | Description |
| :--- | :--- |
| **IaC** | Managing and provisioning infrastructure through declarative configuration files rather than manual setup. |
| **Provider** | A plugin that enables Terraform to interact with an API or platform (e.g., `hashicorp/local`, `hashicorp/aws`). |
| **Resource** | An infrastructure object managed by Terraform (e.g., `local_file.welcome`). |
| **Variable** | An input parameter used to make Terraform configurations reusable and dynamic. |
| **Output** | A return value printed after `terraform apply` and queryable via `terraform output`. |
| **State** | Terraform's JSON record (`terraform.tfstate`) mapping configuration to real-world resources. Must be protected as it can contain sensitive data. |

---

## Project Structure

```text
day51-terraform/
├── main.tf                 # Primary Terraform configuration (provider, variable, resource, output)
├── .terraform.lock.hcl     # Dependency lock file recording provider versions & checksums (commit to Git)
├── .gitignore              # Excludes .terraform/, state files, crash logs, and secret *.tfvars
└── README.md               # Lab documentation
```

> **Note:** Local working directories (`.terraform/`), generated artifacts (`hello.txt`), and state files (`terraform.tfstate`, `terraform.tfstate.backup`) are intentionally excluded from version control.

---

## Configuration (`main.tf`)

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

provider "local" {}

variable "project_name" {
  type    = string
  default = "winter-arc-day51"
}

resource "local_file" "welcome" {
  filename = "${path.module}/hello.txt"
  content  = "Hello from Terraform: ${var.project_name}"
}

output "created_file_path" {
  value = local_file.welcome.filename
}
```

---

## Terraform Workflow & Lab Steps

### 1. Verify Installation
```bash
terraform version
```

### 2. Initialize, Format, and Validate
```bash
terraform init
terraform fmt
terraform validate
```

### 3. Plan and Apply
Review the execution plan to verify only the expected `local_file.welcome` resource will be created:
```bash
terraform plan
terraform apply
```
Verify the output and generated file:
```bash
terraform output
cat hello.txt
# PowerShell alternative: Get-Content hello.txt
```

### 4. Update Configuration & Re-plan
Update the default value of `project_name` in `main.tf`, then format, validate, and preview the change:
```bash
terraform fmt
terraform validate
terraform plan
```
Terraform detects that `content` has changed on `local_file.welcome` and proposes an in-place update/replacement to align the real resource with the updated configuration. Apply after reviewing the plan.

### 5. Inspect State
```bash
terraform state list
terraform state show local_file.welcome
```
* **Resource Address:** `local_file.welcome`
* **Security Note:** Never edit `terraform.tfstate` manually and never commit it to a public repository, as state files store resource metadata and may contain plaintext secrets or credentials.

### 6. Cleanup
Preview the destruction plan and safely remove the local resource:
```bash
terraform plan -destroy
terraform destroy
```

---

## Suggested `.gitignore`

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfstate.backup
crash.log
*.tfvars
!example.tfvars
```

---

## Quick Interview Reference

1. **What is IaC?** Defining and managing infrastructure through machine-readable configuration files for consistency, versioning, and repeatability.
2. **What is a Terraform provider?** A plugin responsible for understanding API interactions and exposing resources/data sources for a target platform.
3. **Resource vs. Data Source?** A **resource** creates, updates, and destroys managed infrastructure; a **data source** reads existing external information without managing its lifecycle.
4. **What is Terraform state?** A snapshot file (`terraform.tfstate`) tracking managed resource IDs, attributes, and dependencies.
5. **What does `terraform plan` do?** Compares desired configuration against current state and real infrastructure to preview additions, changes, and deletions.
6. **Why review a plan before `apply`?** To prevent unintended modifications, data loss, downtime, or unexpected cloud billing.
7. **What is `.terraform.lock.hcl` used for?** Locks exact provider versions and cryptographic checksums so every team member and CI/CD runner uses identical provider binaries.