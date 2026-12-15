# Day 097: Amazon EKS with Terraform | দিন ৯৭: Terraform দিয়ে Amazon EKS

> 🔴 **Level:** Advanced | **Time:** ~3-4 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা
> 💸 **Costs money**: roughly **US$0.30/hour** while running (control plane + 2 nodes + NAT + LB). **Destroy at the end of the day.**
> 💸 **খরচ আছে** — চালু থাকলে প্রায় **$০.৩০/ঘণ্টা**। **দিনের শেষে destroy করুন।**

[⬅️ Day 096](day-096-kustomize.md) | [🏠 Home](../README.md) | [Day 098 ➡️](day-098-gitops-argocd.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand what EKS manages and what you still manage | EKS কী পরিচালনা করে, আপনি কী
- Provision a VPC and an EKS cluster with community Terraform modules | Terraform মডিউল দিয়ে VPC ও EKS
- Use EKS access entries, managed add-ons and **Pod Identity** | access entry, অ্যাড-অন ও Pod Identity
- Run workloads with EBS volumes and AWS load balancers | EBS ভলিউম ও লোড ব্যালান্সার
- Tear everything down cleanly | পরিষ্কারভাবে ধ্বংস করা

---

## ☁️ 1. What Does EKS Give You? | EKS কী দেয়?

```mermaid
flowchart TB
    subgraph AWS["☁️ AWS-managed | AWS পরিচালিত"]
        CP["Control plane: API server, etcd, scheduler, controllers<br/>multi-AZ, patched, backed up · $0.10/hour"]
    end
    subgraph YOU["🧑‍💻 Your VPC | আপনার VPC"]
        subgraph PRIV["Private subnets (2 AZs)"]
            N1["EC2 node (managed node group)<br/>pods get VPC IPs (VPC CNI)"]
            N2["EC2 node"]
        end
        subgraph PUB["Public subnets"]
            NAT["NAT gateway"]
            LB["AWS load balancer<br/>(Service type LoadBalancer)"]
        end
    end
    CP <-- "kubelet ↔ API (ENIs)" --> N1 & N2
    LB --> N1 & N2
    N1 & N2 --> NAT --> I["🌍 Internet (pull images)"]
    EBS[("EBS gp3 volumes<br/>(CSI driver)")] --- N1
```

| You manage (EN) | আপনি পরিচালনা করেন (বাংলা) |
|-----------------|---------------------------|
| Node groups (or let **Fargate / EKS Auto Mode / Karpenter** do it) | নোড গ্রুপ |
| Add-ons & their versions (VPC CNI, CoreDNS, kube-proxy, EBS CSI…) | অ্যাড-অন |
| Kubernetes version upgrades (control plane first, then nodes) | ভার্সন আপগ্রেড |
| Access (IAM → Kubernetes RBAC) and pod permissions to AWS | অ্যাক্সেস ও পড পারমিশন |
| Everything you deploy | যা ডিপ্লয় করেন |

### Pods → AWS permissions: Pod Identity | পড → AWS পারমিশন

**English:** A pod that needs S3 must **not** use access keys. With **EKS Pod Identity**, you associate an **IAM role** with a **(namespace, ServiceAccount)** pair. The Pod Identity Agent (a DaemonSet add-on) hands the pod temporary credentials. The older mechanism, **IRSA** (IAM Roles for Service Accounts, via OIDC), is still common in existing clusters.
**বাংলা:** S3 দরকার এমন পড অ্যাক্সেস কী ব্যবহার করবে **না**। **EKS Pod Identity**-তে একটি **IAM রোল** একটি **(namespace, ServiceAccount)**-এর সাথে যুক্ত হয়; এজেন্ট পডকে অস্থায়ী ক্রেডেনশিয়াল দেয়। পুরনো পদ্ধতি **IRSA**।

### Humans/CI → cluster: access entries | মানুষ/CI → ক্লাস্টার

**English:** **Access entries** map an IAM principal (user/role) to Kubernetes permissions, either an AWS **access policy** (e.g. `AmazonEKSClusterAdminPolicy`) or Kubernetes **groups** bound with your own RBAC (Day 093). They replace the old `aws-auth` ConfigMap.
**বাংলা:** **Access entry** IAM প্রিন্সিপালকে Kubernetes অনুমতির সাথে ম্যাপ করে — পুরনো `aws-auth` ConfigMap-এর বদলে।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Prerequisites | পূর্বশর্ত

```bash
aws sts get-caller-identity --profile course     # Month 4 profile | মাস ৪-এর প্রোফাইল
terraform version                                # ≥ 1.10
aws eks describe-cluster-versions --region ap-south-1 --profile course \
  --query 'clusterVersions[?versionStatus==`STANDARD_SUPPORT`].clusterVersion'   # pick a supported version
```

### Step 1: Project | ধাপ ১: প্রজেক্ট

```bash
mkdir -p ~/notes-infra/envs/eks && cd ~/notes-infra/envs/eks
```

`versions.tf`
```hcl
terraform {
  required_version = ">= 1.10"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
  backend "s3" {
    bucket       = "tfstate-123456789012-ap-south-1"   # your bootstrap bucket (Day 073)
    key          = "eks/terraform.tfstate"
    region       = "ap-south-1"
    profile      = "course"
    use_lockfile = true
  }
}

provider "aws" {
  region  = "ap-south-1"
  profile = "course"
  default_tags {
    tags = { Project = "notes", Env = "eks-lab", ManagedBy = "terraform" }
  }
}
```

`variables.tf`
```hcl
variable "name" {
  type    = string
  default = "notes-eks"
}

variable "kubernetes_version" {
  type        = string
  default     = "1.34"   # use one from `aws eks describe-cluster-versions` | সমর্থিত ভার্সন দিন
  description = "EKS Kubernetes version"
}
```

### Step 2: VPC | ধাপ ২: VPC

`vpc.tf`
```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"

  name = var.name
  cidr = "10.20.0.0/16"
  azs  = slice(data.aws_availability_zones.available.names, 0, 2)

  private_subnets = ["10.20.0.0/19", "10.20.32.0/19"]     # big: every pod gets a VPC IP | পড VPC IP পায়
  public_subnets  = ["10.20.96.0/24", "10.20.97.0/24"]

  enable_nat_gateway = true
  single_nat_gateway = true                               # lab: 1 NAT to save cost | খরচ বাঁচাতে

  # Tell AWS load balancers which subnets to use | LB কোন সাবনেটে যাবে
  public_subnet_tags  = { "kubernetes.io/role/elb" = 1 }
  private_subnet_tags = { "kubernetes.io/role/internal-elb" = 1 }
}
```

> 📌 Why `/19` private subnets? With the **VPC CNI**, every pod uses a real VPC IP address. Small subnets run out of IPs long before CPU. (Day 064: plan CIDRs generously.)
> VPC CNI-তে প্রতিটি পড আসল VPC IP নেয় — ছোট সাবনেটে IP শেষ হয়ে যায়।

### Step 3: EKS cluster | ধাপ ৩: EKS ক্লাস্টার

`eks.tf`
```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 21.0"

  name               = var.name
  kubernetes_version = var.kubernetes_version

  endpoint_public_access = true    # lab only; production: private or restricted CIDRs | ল্যাবের জন্য

  # Gives the identity running Terraform cluster-admin via an access entry
  enable_cluster_creator_admin_permissions = true

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  addons = {
    vpc-cni                = { before_compute = true }
    eks-pod-identity-agent = { before_compute = true }
    kube-proxy             = {}
    coredns                = {}
    aws-ebs-csi-driver     = {}
  }

  eks_managed_node_groups = {
    default = {
      ami_type       = "AL2023_x86_64_STANDARD"
      instance_types = ["t3.medium"]
      min_size       = 1
      max_size       = 3
      desired_size   = 2
    }
  }
}
```

### Step 4: Pod Identity for the EBS CSI driver | ধাপ ৪: EBS CSI ড্রাইভারের Pod Identity

**English:** The EBS CSI controller creates and attaches EBS volumes, so it needs AWS permissions. Grant them the modern way:
**বাংলা:** EBS CSI কন্ট্রোলার EBS ভলিউম তৈরি ও সংযুক্ত করে — তাই AWS অনুমতি লাগে:

`pod-identity.tf`
```hcl
data "aws_iam_policy_document" "pod_identity_trust" {
  statement {
    actions = ["sts:AssumeRole", "sts:TagSession"]
    principals {
      type        = "Service"
      identifiers = ["pods.eks.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "ebs_csi" {
  name               = "${var.name}-ebs-csi"
  assume_role_policy = data.aws_iam_policy_document.pod_identity_trust.json
}

resource "aws_iam_role_policy_attachment" "ebs_csi" {
  role       = aws_iam_role.ebs_csi.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy"
}

resource "aws_eks_pod_identity_association" "ebs_csi" {
  cluster_name    = module.eks.cluster_name
  namespace       = "kube-system"
  service_account = "ebs-csi-controller-sa"
  role_arn        = aws_iam_role.ebs_csi.arn
}
```

`outputs.tf`
```hcl
output "cluster_name" {
  value = module.eks.cluster_name
}

output "configure_kubectl" {
  value = "aws eks update-kubeconfig --region ap-south-1 --name ${module.eks.cluster_name} --profile course --alias eks-lab"
}
```

### Step 5: Apply (~15 minutes) | ধাপ ৫: প্রয়োগ (~১৫ মিনিট)

```bash
terraform init
terraform plan -out tfplan        # ~60+ resources: VPC, IAM, cluster, node group, add-ons
terraform apply tfplan

$(terraform output -raw configure_kubectl)
kubectl config current-context    # eks-lab | kind-course is still in your kubeconfig
kubectl get nodes -o wide         # 2 nodes, private IPs ✅
kubectl get pods -A               # aws-node, coredns, kube-proxy, ebs-csi-*, eks-pod-identity-agent

# The CSI controller may have started before the association existed → restart once
kubectl -n kube-system rollout restart deploy ebs-csi-controller
```

### Step 6: gp3 StorageClass + a volume test | ধাপ ৬: gp3 StorageClass ও ভলিউম পরীক্ষা

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer     # create the volume in the pod's AZ | পডের AZ-এ
reclaimPolicy: Delete
allowVolumeExpansion: true
parameters:
  type: gp3
  encrypted: "true"
EOF

kubectl apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: ebs-test }
spec:
  accessModes: ["ReadWriteOnce"]
  resources: { requests: { storage: 2Gi } }
---
apiVersion: v1
kind: Pod
metadata: { name: ebs-test }
spec:
  containers:
    - name: w
      image: busybox:1.36
      command: ["sh", "-c", "date >> /data/log && cat /data/log && sleep 3600"]
      volumeMounts: [{ name: d, mountPath: /data }]
  volumes:
    - name: d
      persistentVolumeClaim: { claimName: ebs-test }
EOF
kubectl get pvc ebs-test -w          # Pending → Bound (once the pod is scheduled) ✅
aws ec2 describe-volumes --profile course --region ap-south-1 \
  --filters Name=tag:kubernetes.io/created-for/pvc/name,Values=ebs-test \
  --query 'Volumes[].{id:VolumeId,az:AvailabilityZone,type:VolumeType,size:Size}'
```

### Step 7: A public service | ধাপ ৭: পাবলিক সার্ভিস

```bash
kubectl create deployment podinfo --image=ghcr.io/stefanprodan/podinfo:6.7.1 --replicas=2
kubectl expose deployment podinfo --port=80 --target-port=9898 --type=LoadBalancer
kubectl get svc podinfo -w           # EXTERNAL-IP: a…elb.ap-south-1.amazonaws.com (2-3 min)
curl -s http://$(kubectl get svc podinfo -o jsonpath='{.status.loadBalancer.ingress[0].hostname}') | jq .message
```

> 📌 The built-in controller creates a basic (Classic) load balancer. In real projects install the **AWS Load Balancer Controller** (ALB for Ingress, NLB for Services, also with Pod Identity), or use **EKS Auto Mode**, which bundles it together with Karpenter and the EBS driver.
> বাস্তবে **AWS Load Balancer Controller** (ALB/NLB) বা **EKS Auto Mode** ব্যবহার করুন।

### Step 8: Grant a team read-only access (concept) | ধাপ ৮: টিমকে রিড-অনলি অ্যাক্সেস

```hcl
# in module "eks"
  access_entries = {
    developers = {
      principal_arn = "arn:aws:iam::123456789012:role/notes-developers"
      policy_associations = {
        view = {
          policy_arn   = "arn:aws:eks::aws:cluster-access-policy/AmazonEKSViewPolicy"
          access_scope = { type = "namespace", namespaces = ["notes-prod"] }
        }
      }
    }
  }
```

### Step 9: 🧹 Destroy, in the right order! | ধাপ ৯: 🧹 সঠিক ক্রমে ধ্বংস!

**English:** Kubernetes created AWS resources **outside Terraform's knowledge**: the load balancer and the EBS volume. Delete them via Kubernetes **first**. Otherwise the VPC can't be deleted (the ELB holds ENIs) and volumes are orphaned (and billed).
**বাংলা:** Kubernetes এমন AWS রিসোর্স তৈরি করেছে যা Terraform জানে না (LB, EBS)। **আগে** Kubernetes দিয়ে মুছুন — না হলে VPC মুছবে না ও ভলিউম অনাথ থেকে বিল হবে।

```bash
kubectl delete svc podinfo
kubectl delete pod ebs-test && kubectl delete pvc ebs-test
sleep 60      # let AWS remove the LB and volume | AWS-কে মুছতে দিন
terraform destroy

# Verify nothing is left | কিছু বাকি নেই তো?
aws elb describe-load-balancers --profile course --region ap-south-1 --query 'LoadBalancerDescriptions[].LoadBalancerName'
aws ec2 describe-volumes --profile course --region ap-south-1 --filters Name=status,Values=available --query 'Volumes[].VolumeId'
kubectl config delete-context eks-lab && kubectl config use-context kind-course
```

### Commit | কমিট

```bash
cd ~/notes-infra && git add envs/eks && git commit -m "feat(eks): vpc + eks cluster with pod identity and ebs csi"
```

## 🏭 2. Production Checklist | প্রোডাকশন চেকলিস্ট

| Area | Recommendation (EN) | সুপারিশ (বাংলা) |
|------|---------------------|-----------------|
| Endpoint | Private, or public restricted to office/VPN CIDRs | প্রাইভেট বা সীমিত |
| Nodes | Karpenter or Auto Mode; Spot for stateless; 3 AZs | Karpenter, Spot, ৩ AZ |
| Upgrades | Upgrade every ~4 months; test in a staging cluster; add-ons too | নিয়মিত আপগ্রেড |
| Secrets | AWS Secrets Manager + External Secrets Operator, or Sealed Secrets | সিক্রেট ব্যবস্থাপনা |
| Observability | CloudWatch Container Insights or Prometheus/Grafana (Month 6) | পর্যবেক্ষণযোগ্যতা |
| Cost | Right-size requests (Day 089), Spot, Savings Plans, Kubecost/OpenCost (Day 078) | খরচ |

---

## ✅ Exercises | অনুশীলন

1. Recreate the cluster and deploy the `notes-gitops` **prod** overlay (install Sealed Secrets + Traefik with `service.type=LoadBalancer`, re-seal the secret for the new cluster). | EKS-এ prod overlay।
2. Give the backup CronJob (Day 091) an S3 bucket and a **Pod Identity** association, then upload backups with `aws s3 cp`. | S3 ব্যাকআপ।
3. Install Karpenter (its Terraform submodule) and watch it launch a node when you scale podinfo to 30 replicas. | Karpenter।
4. Calculate the monthly cost of this lab cluster if left running 24/7 (Day 078 tools). | মাসিক খরচ হিসাব।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What does EKS manage vs what you manage? | EKS কী পরিচালনা করে?
2. How do pods get AWS permissions in EKS? IRSA vs Pod Identity? | পড কীভাবে AWS অনুমতি পায়?
3. How do you grant IAM users/roles access to an EKS cluster? | IAM ব্যবহারকারীকে কীভাবে অ্যাক্সেস?
4. Why can pod IP exhaustion happen in EKS and how do you prevent it? | পড IP শেষ হওয়া কেন?
5. Why must you delete LoadBalancer Services before `terraform destroy`? | কেন আগে LB Service মুছবেন?

## 📚 Resources | রিসোর্স

- [EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/)
- [EKS Best Practices Guide](https://docs.aws.amazon.com/eks/latest/best-practices/)
- [terraform-aws-modules/eks](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest)
- [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

---

[⬅️ Day 096](day-096-kustomize.md) | [🏠 Home](../README.md) | [Day 098 ➡️](day-098-gitops-argocd.md)
