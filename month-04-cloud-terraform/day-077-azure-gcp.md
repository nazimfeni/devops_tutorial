# Day 077: Azure & GCP for AWS Engineers | দিন ৭৭: AWS ইঞ্জিনিয়ারদের জন্য Azure ও GCP

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 076](day-076-terraform-cicd-testing.md) | [🏠 Home](../README.md) | [Day 078 ➡️](day-078-finops-cost.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Map AWS services to their Azure and GCP equivalents | AWS সার্ভিসকে Azure ও GCP-তে ম্যাপ
- Understand each cloud's resource hierarchy and identity model | প্রতিটি ক্লাউডের হায়ারার্কি ও আইডেন্টিটি
- Use the `az` and `gcloud` CLIs | `az` ও `gcloud` CLI
- Deploy the same thing to three clouds with Terraform | Terraform দিয়ে তিন ক্লাউডে একই জিনিস

---

## 🗺️ 1. Service Map | সার্ভিস ম্যাপ

**English:** Concepts transfer. Once you understand AWS deeply, another cloud is mostly **new names + a different hierarchy + different IAM**. Keep this table as your translation dictionary:
**বাংলা:** ধারণাগুলো একই। AWS গভীরভাবে বুঝলে অন্য ক্লাউড মূলত **নতুন নাম + ভিন্ন হায়ারার্কি + ভিন্ন IAM**। এই টেবিলটি অনুবাদ অভিধান হিসেবে রাখুন:

| Category | AWS | Azure | GCP |
|----------|-----|-------|-----|
| VMs | EC2 | Virtual Machines | Compute Engine |
| VM groups / autoscale | Auto Scaling Group | VM Scale Sets | Managed Instance Groups |
| Object storage | S3 | Blob Storage (in a Storage Account) | Cloud Storage |
| Block storage | EBS | Managed Disks | Persistent Disk |
| Network | VPC (regional) | Virtual Network (VNet, regional) | VPC (**global**, subnets regional) |
| Firewall | Security Groups / NACLs | Network Security Groups (NSG) | VPC firewall rules |
| L7 load balancer | ALB | Application Gateway / Front Door | Cloud Load Balancing (global) |
| DNS | Route 53 | Azure DNS | Cloud DNS |
| CDN | CloudFront | Front Door / Azure CDN | Cloud CDN |
| Managed SQL | RDS / Aurora | Azure Database for PostgreSQL / SQL Database | Cloud SQL / AlloyDB |
| NoSQL | DynamoDB | Cosmos DB | Firestore / Bigtable |
| Cache | ElastiCache | Azure Cache for Redis / Managed Redis | Memorystore |
| Serverless functions | Lambda | Azure Functions | Cloud Run functions |
| Serverless containers | App Runner / Fargate | Container Apps | **Cloud Run** ⭐ |
| Kubernetes | EKS | AKS | GKE |
| Container registry | ECR | ACR | Artifact Registry |
| Identity | IAM (+ Identity Center) | **Microsoft Entra ID** + Azure RBAC | Cloud IAM + Google accounts |
| Workload identity | IAM roles | Managed Identities | Service accounts |
| Secrets | Secrets Manager | Key Vault | Secret Manager |
| Monitoring | CloudWatch | Azure Monitor / Log Analytics | Cloud Monitoring / Logging |
| Audit log | CloudTrail | Activity Log | Cloud Audit Logs |
| IaC (native) | CloudFormation / CDK | ARM / **Bicep** | Infrastructure Manager |

## 🏛️ 2. Resource Hierarchy | রিসোর্স হায়ারার্কি

```mermaid
flowchart TB
    subgraph AWS["☁️ AWS"]
        O1["Organization"] --> OU["OUs"] --> AC["Accounts<br/>(billing + security boundary)"] --> R1["Resources (per region)"]
    end
    subgraph AZ["🔷 Azure"]
        T["Entra ID tenant"] --> MG["Management groups"] --> SUB["Subscriptions<br/>(billing boundary)"] --> RG["Resource groups<br/>(lifecycle container) ⭐"] --> R2["Resources"]
    end
    subgraph GCP["🟢 GCP"]
        O3["Organization"] --> FO["Folders"] --> PR["Projects<br/>(billing + API boundary) ⭐"] --> R3["Resources"]
    end
```

| Key difference (EN) | মূল পার্থক্য (বাংলা) |
|---------------------|----------------------|
| **Azure resource group:** every resource lives in one; delete the RG → everything inside is deleted (great for labs!) | RG মুছলে ভেতরের সব মুছে যায় |
| **GCP project:** APIs must be **enabled** per project (`gcloud services enable compute.googleapis.com`) | প্রজেক্টে API চালু করতে হয় |
| **GCP VPC is global:** one network spans all regions | GCP VPC বৈশ্বিক |
| **Azure identity = Entra ID** (formerly Azure AD), shared with Microsoft 365 | Azure-এর আইডেন্টিটি Entra ID |

## 🔐 3. Identity in One Picture | এক নজরে আইডেন্টিটি

| Question | AWS | Azure | GCP |
|----------|-----|-------|-----|
| Human logs in with | IAM Identity Center / IAM user | Entra ID user | Google account / Workspace / Cloud Identity |
| Permission bundle | Policy (JSON) | **Role definition** (RBAC) | **Role** (predefined / custom) |
| Grant = | Attach policy to principal | **Role assignment** at a scope (MG/sub/RG/resource) | **IAM binding** on a resource (org/folder/project/resource) |
| App identity | IAM role | Managed identity | Service account |
| CI without secrets | OIDC → IAM role | OIDC → federated credential | Workload Identity Federation |

---

## 🛠️ Hands-on Lab (optional: needs free trials) | হাতে-কলমে (ঐচ্ছিক: ফ্রি ট্রায়াল লাগে)

> 💳 Azure and GCP both offer free trial credits for new accounts. Each needs a card. If you don't want new accounts, **read the lab and compare the Terraform code**. That's the main lesson.
> অ্যাকাউন্ট খুলতে না চাইলে ল্যাব পড়ে Terraform কোড তুলনা করুন — মূল শিক্ষা সেটাই।

### Part 1: CLIs | পর্ব ১: CLI

```bash
# Azure CLI
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
az login --use-device-code
az account show --query '{sub:name, id:id}'
az group create -n rg-course -l centralindia
az vm list-sizes -l centralindia --query "[?starts_with(name,'Standard_B1')].name" -o tsv

# Google Cloud CLI
curl -sSL https://sdk.cloud.google.com | bash && exec -l $SHELL
gcloud init                                   # pick/create a project
gcloud config set compute/region asia-south1  # Mumbai
gcloud services enable storage.googleapis.com compute.googleapis.com
gcloud compute machine-types list --filter="zone:asia-south1-a AND name~e2-micro"
```

| Task | AWS | Azure | GCP |
|------|-----|-------|-----|
| Who am I | `aws sts get-caller-identity` | `az account show` | `gcloud auth list` / `gcloud config list` |
| List VMs | `aws ec2 describe-instances` | `az vm list -o table` | `gcloud compute instances list` |
| Copy to storage | `aws s3 cp f s3://b/` | `az storage blob upload` | `gcloud storage cp f gs://b/` |

### Part 2: Same task, three clouds (Terraform) | পর্ব ২: একই কাজ, তিন ক্লাউড

**Task:** a private, versioned storage bucket with a tag/label `project=course`. | **কাজ:** একটি প্রাইভেট, ভার্সনযুক্ত বাকেট।

**AWS** (you know this | আপনি জানেন)
```hcl
resource "aws_s3_bucket" "b" {
  bucket = "course-${random_pet.p.id}"
  tags   = { project = "course" }
}
resource "aws_s3_bucket_versioning" "b" {
  bucket = aws_s3_bucket.b.id
  versioning_configuration { status = "Enabled" }
}
```

**Azure** `~/multicloud/azure/main.tf`
```hcl
terraform {
  required_providers {
    azurerm = { source = "hashicorp/azurerm", version = "~> 4.0" }
    random  = { source = "hashicorp/random", version = "~> 3.6" }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id # required since azurerm v4 | v4 থেকে বাধ্যতামূলক
}

variable "subscription_id" {
  type = string
}

resource "random_string" "s" {
  length  = 8
  upper   = false
  special = false
}

resource "azurerm_resource_group" "rg" {
  name     = "rg-course-tf"
  location = "centralindia"
  tags     = { project = "course" }
}

resource "azurerm_storage_account" "sa" {
  name                            = "course${random_string.s.result}" # 3-24 lowercase letters/digits, globally unique
  resource_group_name             = azurerm_resource_group.rg.name
  location                        = azurerm_resource_group.rg.location
  account_tier                    = "Standard"
  account_replication_type        = "LRS"
  min_tls_version                 = "TLS1_2"
  allow_nested_items_to_be_public = false

  blob_properties {
    versioning_enabled = true
  }

  tags = { project = "course" }
}

resource "azurerm_storage_container" "c" {
  name                  = "notes"
  storage_account_id    = azurerm_storage_account.sa.id
  container_access_type = "private"
}
```
```bash
cd ~/multicloud/azure && terraform init
terraform apply -var subscription_id=$(az account show --query id -o tsv)
```

**GCP** `~/multicloud/gcp/main.tf`
```hcl
terraform {
  required_providers {
    google = { source = "hashicorp/google", version = "~> 6.0" }
    random = { source = "hashicorp/random", version = "~> 3.6" }
  }
}

provider "google" {
  project = var.project_id
  region  = "asia-south1"
}

variable "project_id" {
  type = string
}

resource "random_pet" "p" {}

resource "google_storage_bucket" "b" {
  name                        = "course-${random_pet.p.id}"
  location                    = "ASIA-SOUTH1"
  uniform_bucket_level_access = true      # IAM only, no ACLs | শুধু IAM
  public_access_prevention    = "enforced"
  force_destroy               = true      # lab only

  versioning {
    enabled = true
  }

  labels = { project = "course" }         # GCP calls tags "labels" | GCP-তে "labels"
}
```
```bash
gcloud auth application-default login       # credentials for Terraform | Terraform-এর জন্য
cd ~/multicloud/gcp && terraform init
terraform apply -var project_id=$(gcloud config get-value project)
```

**What's the same, what differs? | কী একই, কী ভিন্ন?**

| Same ✅ (EN) | Different 🔀 (EN) |
|--------------|-------------------|
| Terraform workflow, HCL, state, modules | Provider resources and argument names |
| Concepts: private, versioned, tagged | Azure needs a **resource group + storage account** first |
| | Naming rules (Azure: no hyphens, 24 chars max) |
| | Tags vs labels; regions named differently |

> ⚠️ **Terraform is multi-cloud, but your modules are not.** You can't switch `aws_` resources to Azure with a flag. "Cloud-agnostic Terraform" means **the same tool and workflow**, not the same code.
> Terraform বহু-ক্লাউড, কিন্তু আপনার মডিউল নয় — একই টুল ও ওয়ার্কফ্লো, একই কোড নয়।

### 🧹 Cleanup | ক্লিনআপ

```bash
cd ~/multicloud/azure && terraform destroy -var subscription_id=$(az account show --query id -o tsv)
az group delete -n rg-course --yes --no-wait          # the CLI-created RG from Part 1
cd ~/multicloud/gcp && terraform destroy -var project_id=$(gcloud config get-value project)
# Or delete the whole GCP project: gcloud projects delete PROJECT_ID
```

## 🤔 4. Multi-cloud: Should You? | মাল্টি-ক্লাউড: করা উচিত?

| ✅ Good reasons (EN) | ❌ Bad reasons (EN) |
|----------------------|---------------------|
| Regulation / data residency requires it | "Avoid lock-in" with no concrete plan (you lose managed-service benefits) |
| Acquisitions brought another cloud | "Run everything active-active on 2 clouds" (2× the complexity, rarely needed) |
| Best-of-breed service (BigQuery, Azure AD/M365) | Negotiating leverage alone |
| **বাংলা:** নিয়ন্ত্রক, অধিগ্রহণ, বিশেষ সার্ভিস | **বাংলা:** অস্পষ্ট "লক-ইন এড়ানো" |

**English:** The portable layer is usually **containers + Kubernetes + Terraform + CI/CD + observability**. That's exactly what Months 5–6 cover.
**বাংলা:** বহনযোগ্য স্তর সাধারণত **কন্টেইনার + Kubernetes + Terraform + CI/CD + অবজার্ভেবিলিটি** — মাস ৫–৬ ঠিক এগুলোই।

---

## ✅ Exercises | অনুশীলন

1. Translate the Day 080 architecture (VPC, ALB, ASG, RDS, Redis) into Azure and GCP service names. | Day 080 আর্কিটেকচার অনুবাদ করুন।
2. Run the notes API container on **Cloud Run** (`gcloud run deploy --image ghcr.io/...`) or **Azure Container Apps**. Compare it with Lambda (Day 070). | Cloud Run/Container Apps-এ চালান।
3. Configure GitHub OIDC for GCP (Workload Identity Federation) or Azure (federated credential). | OIDC কনফিগার করুন।
4. Write one paragraph: which cloud would you choose for a Bangladeshi fintech startup, and why? | কোন ক্লাউড বেছে নেবেন?

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What's the Azure/GCP equivalent of an AWS account? | AWS অ্যাকাউন্টের সমতুল্য?
2. How does IAM differ between AWS, Azure and GCP? | IAM-এর পার্থক্য?
3. Is Terraform code portable between clouds? | Terraform কোড কি বহনযোগ্য?
4. What are the pros and cons of multi-cloud? | মাল্টি-ক্লাউডের সুবিধা-অসুবিধা?
5. Why is a GCP VPC described as "global"? | GCP VPC কেন "global"?

## 📚 Resources | রিসোর্স

- [Azure for AWS professionals](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/)
- [GCP for AWS professionals](https://cloud.google.com/docs/get-started/aws-azure-gcp-service-comparison)
- [azurerm provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs) · [google provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs)

---

[⬅️ Day 076](day-076-terraform-cicd-testing.md) | [🏠 Home](../README.md) | [Day 078 ➡️](day-078-finops-cost.md)
