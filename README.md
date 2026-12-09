# DevOps Winter Arc — Day 55: Terraform Workspaces & Environments

A hands-on lab on managing separate **Development (`dev`)** and **Test (`test`)** environments from a single Terraform configuration using **Terraform Workspaces**. Using the `hashicorp/local` provider, this lab demonstrates workspace creation, switching, workspace-aware naming (`terraform.workspace`), per-environment `.tfvars` files, state separation, and safe cleanup—without creating billable cloud resources.

---

## Learning Objectives

- Understand **Terraform workspaces** and how they maintain separate state instances for one configuration.
- Distinguish between the built-in **`default`** workspace and named workspaces (`dev`, `test`).
- Master core workspace CLI commands: `workspace list`, `workspace new`, `workspace select`, `workspace show`, and `workspace delete`.
- Use `terraform.workspace` for dynamic, workspace-aware file naming and configuration values.
- Compare **workspaces** with **separate environment directories** and understand why workspaces alone are not a production security boundary.

---

## Core Concepts

| Concept | Description |
| :--- | :--- |
| **Workspace** | A named instance of Terraform state associated with a single configuration directory, allowing parallel environments from one codebase. |
| **`default` Workspace** | The initial built-in workspace created automatically for every Terraform configuration (`terraform.tfstate`). |
| **`terraform.workspace`** | A built-in interpolation expression returning the name of the currently active workspace as a string (e.g., `"dev"`, `"test"`). |
| **Workspace State Separation** | Each workspace tracks its own state snapshot independently (stored under `terraform.tfstate.d/<workspace>/` with the local backend). |
| **Separate Directories** | Independent folders/root modules per environment—preferred when configurations, backends, or access permissions diverge significantly. |
| **Security Boundary Limitation** | Workspaces share backend credentials and `.tf` code by default; they do not enforce IAM or access isolation on their own. |

---

## Architecture: One Configuration → Multiple States

```text
                +-----------------------------------+
                |   Single Terraform Configuration  |
                |     (main.tf, variables.tf,       |
                |      outputs.tf, dev/test.tfvars) |
                +-----------------+-----------------+
                                  |
            +---------------------+---------------------+
            |                                           |
            v                                           v
+-----------------------+                   +-----------------------+
|  Workspace: dev       |                   |  Workspace: test      |
|  State: dev state     |                   |  State: test state    |
|  Output: dev.txt      |                   |  Output: test.txt     |
+-----------------------+                   +-----------------------+
```

---

## Project Structure

```text
day55-terraform-workspaces/
├── main.tf                 # Provider and workspace-aware local_file resource
├── variables.tf            # Environment-specific message variable (Challenge)
├── outputs.tf              # Outputs for active workspace name and generated file path
├── dev.tfvars              # Variable values for the dev workspace (Challenge)
├── test.tfvars             # Variable values for the test workspace (Challenge)
├── .terraform.lock.hcl     # Dependency lock file recording provider versions & checksums
├── .gitignore              # Excludes .terraform/, state directories, and generated *.txt files
└── README.md               # Lab documentation
```

> **Note:** Local working directories (`.terraform/`), state files (`terraform.tfstate`, `terraform.tfstate.d/`), and generated artifacts (`dev.txt`, `test.txt`) should be excluded from Git.

---

## Configuration Files

### `main.tf`

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

resource "local_file" "environment" {
  filename = "${path.module}/${terraform.workspace}.txt"
  content  = "This file belongs to ${terraform.workspace}."
}
```

### `outputs.tf`

```hcl
output "active_workspace" {
  value = terraform.workspace
}

output "file_path" {
  value = local_file.environment.filename
}
```

---

## Terraform Workflow & Lab Steps

### 1. Initialize, Format, and Validate
```bash
terraform init
terraform fmt -recursive
terraform validate
terraform workspace list
```
Confirm the initial active workspace is `* default`.

### 2. Create and Apply in `dev`
```bash
terraform workspace new dev
terraform workspace show
terraform plan
terraform apply
```
Verify `dev.txt` is created with the expected content:
```bash
cat dev.txt
# PowerShell alternative: Get-Content dev.txt
```

### 3. Create and Apply in `test`
```bash
terraform workspace new test
terraform workspace show
terraform plan
terraform apply
terraform workspace list
```
Verify `test.txt` exists separately alongside `dev.txt`:
```bash
cat test.txt
# PowerShell alternative: Get-Content test.txt
```

### 4. Switch Back and Verify Independent State
```bash
terraform workspace select dev
terraform workspace show
terraform state list
```
Each workspace tracks its own `local_file.environment` resource independently without overwriting the other's state.

---

## Environment Challenge (`.tfvars` & Custom Messages)

### 1. Add `variables.tf`
```hcl
variable "env_message" {
  type        = string
  description = "Environment-specific message written to the workspace file"
}
```

### 2. Update `main.tf` Content
```hcl
resource "local_file" "environment" {
  filename = "${path.module}/${terraform.workspace}.txt"
  content  = "This file belongs to ${terraform.workspace}. Message: ${var.env_message}"
}
```

### 3. Create Environment Variable Files
**`dev.tfvars`**
```hcl
env_message = "Development environment active - rapid iteration enabled."
```

**`test.tfvars`**
```hcl
env_message = "Test environment active - automated checks running."
```

### 4. Apply per Workspace
```bash
terraform workspace select dev
terraform apply -var-file="dev.tfvars"
cat dev.txt

terraform workspace select test
terraform apply -var-file="test.tfvars"
cat test.txt
```

---

## Workspaces vs. Separate Directories

| Factor | Terraform Workspaces | Separate Directories |
| :--- | :--- | :--- |
| **Codebase** | Single shared set of `.tf` files. | Separate root modules per environment (`envs/dev`, `envs/prod`). |
| **State Storage** | Separate state keys/paths within one backend. | Completely isolated state backends/buckets per environment. |
| **Access Control** | Shared backend credentials unless custom IAM prefix policies are configured. | Distinct IAM roles, CI/CD pipelines, and approval gates per environment. |
| **Best Use Case** | Lightweight testing, ephemeral PR environments, or nearly identical dev/test setups. | Production environments with differing architectures, compliance rules, or strict blast-radius isolation. |

---

## Cleanup

Destroy managed resources inside **each** workspace before deleting the workspace itself:

```bash
# Destroy dev resources
terraform workspace select dev
terraform destroy

# Destroy test resources
terraform workspace select test
terraform destroy

# Switch back to default and delete empty workspaces
terraform workspace select default
terraform workspace delete dev
terraform workspace delete test
terraform workspace list
```

> **Safety Note:** Never run `terraform workspace delete` on a workspace that still manages active resources, and never store secrets or credentials in workspace names, `.tfvars` files, or Git commits.

---

## Suggested `.gitignore`

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfstate.backup
terraform.tfstate.d/
crash.log
dev.txt
test.txt
```

---

## Quick Interview Reference

1. **What is a Terraform workspace?** A named state instance tied to a single Terraform configuration, allowing multiple environment deployments from one codebase.
2. **What is the default workspace?** The built-in workspace named `default` that every Terraform working directory starts in automatically.
3. **How do you create and switch workspaces?** `terraform workspace new <name>` creates and activates a new workspace; `terraform workspace select <name>` switches to an existing one.
4. **What does `terraform.workspace` return?** A string representing the currently active workspace name (e.g., `"default"`, `"dev"`, `"test"`).
5. **Does each workspace have its own state?** Yes—each workspace stores and tracks its own independent state snapshot.
6. **Are workspaces a complete security boundary?** No—workspaces share configuration code and backend access by default, so production still requires separate IAM permissions, state storage, and approval controls.
7. **When would you use separate directories instead?** When environments have different infrastructure topologies, scaling/security requirements, or distinct team access boundaries.