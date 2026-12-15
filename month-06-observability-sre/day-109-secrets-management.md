# Day 109: Secrets Management (Vault, External Secrets) | দিন ১০৯: সিক্রেট ম্যানেজমেন্ট

> 🔴 **Level:** Advanced | **Time:** ~3-4 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 108](day-108-image-security-sbom-signing.md) | [🏠 Home](../README.md) | [Day 110 ➡️](day-110-k8s-security-policy.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Know the secret lifecycle: create, store, distribute, rotate, revoke, audit | সিক্রেটের জীবনচক্র
- Compare Sealed Secrets, SOPS, External Secrets Operator + Vault / cloud secret managers | পদ্ধতিগুলোর তুলনা
- Run Vault, authenticate pods with **Kubernetes auth**, and sync secrets with **ESO** | Vault ও ESO
- Rotate a secret without touching Git | Git স্পর্শ না করে রোটেশন
- Issue **dynamic, short-lived** database credentials | **ডায়নামিক, স্বল্পমেয়াদি** DB ক্রেডেনশিয়াল

---

## 🔑 1. Beyond "Encrypted in Git" | "Git-এ এনক্রিপ্টেড"-এর বাইরে

**English:** Sealed Secrets (Day 086) solved one problem: *secrets can live in Git*. But rotating means re-sealing and committing, there's no central audit of **who read what**, and every app shares long-lived passwords. A **secrets manager** becomes the single source of truth, with access policies, audit logs, versioning, automatic rotation and even **dynamic secrets** that exist only for minutes.
**বাংলা:** Sealed Secrets একটি সমস্যা সমাধান করেছিল — সিক্রেট Git-এ রাখা যায়। কিন্তু রোটেশনে আবার সিল ও কমিট, **কে কী পড়ল** তার কেন্দ্রীয় অডিট নেই, দীর্ঘমেয়াদি পাসওয়ার্ড। **সিক্রেট ম্যানেজার** হলো একমাত্র সত্য উৎস — পলিসি, অডিট, রোটেশন, এমনকি কয়েক মিনিটের **ডায়নামিক সিক্রেট**।

| Approach | Where the secret lives (EN) | কোথায় থাকে (বাংলা) | Rotation | Best for |
|----------|-----------------------------|---------------------|----------|----------|
| **Sealed Secrets** | Encrypted in Git; controller key in cluster | Git-এ এনক্রিপ্টেড | Re-seal + commit | Small teams, single cluster |
| **SOPS + age/KMS** | Encrypted **values** in Git (any file type); decrypted by Argo CD/Flux plugin or CI | Git-এ এনক্রিপ্টেড মান | Re-encrypt + commit | GitOps, multi-tool |
| **ESO + cloud manager** (AWS Secrets Manager, GCP SM, Azure Key Vault) | Cloud service; ESO syncs into K8s Secrets | ক্লাউড সার্ভিস | Automatic (e.g. RDS) | Cloud-native teams ⭐ |
| **ESO + Vault / OpenBao** | Vault cluster you operate | Vault | Automatic, **dynamic** | Multi-cloud, strict compliance |
| **CSI Secrets Store driver** | Mounted as files straight from the manager, no K8s Secret | সরাসরি ফাইল হিসেবে | Automatic | Avoiding etcd copies |

> 📜 **Licensing note | লাইসেন্স:** HashiCorp Vault moved to the Business Source License (BSL) in 2023. **OpenBao** is the open-source (MPL) fork under the Linux Foundation, with a compatible API. Everything below works with either.
> Vault এখন BSL; OpenBao এর ওপেন-সোর্স ফর্ক।

```mermaid
flowchart LR
    subgraph V["🔐 Vault (ns vault)"]
        KV["KV v2: secret/notes/demo/db"]
        DB["database engine<br/>→ temp Postgres users"]
        AUTH["kubernetes auth<br/>role notes-demo"]
    end
    subgraph ESO["External Secrets Operator"]
        CTRL["controller"]
    end
    subgraph APP["ns secrets-demo"]
        SS["SecretStore<br/>(SA notes-secrets)"]
        ES["ExternalSecret<br/>refresh 30s"]
        SEC["Secret notes-db 🔑"]
        POD["app pod"]
    end
    CTRL -- "① SA token (TokenRequest)" --> AUTH
    AUTH -- "② Vault token (policy notes-demo)" --> CTRL
    CTRL -- "③ read" --> KV
    CTRL -- "④ create/update" --> SEC --> POD
    ES & SS -.-> CTRL
```

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: Vault (dev mode) + ESO | ধাপ ১: Vault ও ESO

```bash
helm repo add hashicorp https://helm.releases.hashicorp.com
helm repo add external-secrets https://charts.external-secrets.io
helm repo update

# ⚠️ dev mode: in-memory, unsealed, root token "root". NEVER for production | কখনো প্রোডাকশনে নয়
helm install vault hashicorp/vault -n vault --create-namespace \
  --set server.dev.enabled=true --set server.dev.devRootToken=root --set injector.enabled=false
helm install external-secrets external-secrets/external-secrets -n external-secrets --create-namespace

kubectl -n vault wait --for=condition=Ready pod/vault-0 --timeout=120s
kubectl -n external-secrets rollout status deploy/external-secrets

v() { kubectl -n vault exec -i vault-0 -- env VAULT_TOKEN=root vault "$@"; }   # helper | সহায়ক
v status | grep -E "Sealed|Version"
```

### Step 2: Store a secret & a least-privilege policy | ধাপ ২: সিক্রেট ও পলিসি

```bash
v kv put secret/notes/demo/db username=notes password="$(openssl rand -hex 16)"
v kv get secret/notes/demo/db

v policy write notes-demo - <<'EOF'
# read-only, only this app's path | শুধু এই অ্যাপের পাথ, শুধু পড়া
path "secret/data/notes/demo/*" {
  capabilities = ["read"]
}
EOF
```

### Step 3: Kubernetes auth: pods log in with their ServiceAccount | ধাপ ৩: Kubernetes auth

```bash
v auth enable kubernetes
v write auth/kubernetes/config kubernetes_host=https://kubernetes.default.svc
v write auth/kubernetes/role/notes-demo \
  bound_service_account_names=notes-secrets \
  bound_service_account_namespaces=secrets-demo \
  policies=notes-demo ttl=15m
```

**English:** No passwords to bootstrap Vault access. The pod's ServiceAccount token proves *"I am `secrets-demo/notes-secrets`"*. Vault checks that with the Kubernetes TokenReview API and hands out a short-lived Vault token limited to the `notes-demo` policy. It's the same idea as EKS Pod Identity (Day 097).
**বাংলা:** Vault-এ ঢোকার জন্য কোনো পাসওয়ার্ড লাগে না — ServiceAccount টোকেন পরিচয় প্রমাণ করে, Vault TokenReview দিয়ে যাচাই করে স্বল্পমেয়াদি টোকেন দেয়।

### Step 4: SecretStore + ExternalSecret | ধাপ ৪: SecretStore ও ExternalSecret

`secrets-demo.yaml`
```yaml
apiVersion: v1
kind: Namespace
metadata: { name: secrets-demo }
---
apiVersion: v1
kind: ServiceAccount
metadata: { name: notes-secrets, namespace: secrets-demo }
---
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata: { name: vault, namespace: secrets-demo }
spec:
  provider:
    vault:
      server: http://vault.vault:8200
      path: secret
      version: v2
      auth:
        kubernetes:
          mountPath: kubernetes
          role: notes-demo
          serviceAccountRef: { name: notes-secrets }
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata: { name: notes-db, namespace: secrets-demo }
spec:
  refreshInterval: 30s                     # poll Vault | Vault থেকে টানা
  secretStoreRef: { name: vault, kind: SecretStore }
  target:
    name: notes-db                         # the K8s Secret to create | তৈরি হবে
    template:
      data:                                # build the exact keys our app expects | অ্যাপের কী
        POSTGRES_USER: "{{ .username }}"
        POSTGRES_PASSWORD: "{{ .password }}"
        POSTGRES_DB: notes
        DATABASE_URL: "postgresql://{{ .username }}:{{ .password }}@db:5432/notes"
  dataFrom:
    - extract:
        key: notes/demo/db
```

```bash
kubectl apply -f secrets-demo.yaml
kubectl -n secrets-demo get secretstore,externalsecret     # READY True, STATUS SecretSynced ✅
kubectl -n secrets-demo get secret notes-db -o jsonpath='{.data.DATABASE_URL}' | base64 -d; echo
```

> 📌 Older ESO releases use `apiVersion: external-secrets.io/v1beta1`. If `v1` isn't found, check `kubectl api-resources | grep external-secrets`.
> পুরনো ESO-তে `v1beta1`।

### Step 5: Rotate without Git | ধাপ ৫: Git ছাড়া রোটেশন

```bash
v kv put secret/notes/demo/db username=notes password="$(openssl rand -hex 16)"
sleep 35
kubectl -n secrets-demo get secret notes-db -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 -d; echo   # new value ✅
v kv metadata get secret/notes/demo/db | grep -A3 versions                                            # history kept
```

**English:** The **Secret** updates automatically, but pods that read it via **env vars** keep the old value until they restart (Day 086). Options: mount it as a **file** (updates in place, the app must re-read it), use **Stakater Reloader** (annotation → rolling restart on change), or design the app to reconnect with new credentials.
**বাংলা:** Secret স্বয়ংক্রিয়ভাবে আপডেট হয়, কিন্তু **env var** ব্যবহারকারী পড রিস্টার্ট না হওয়া পর্যন্ত পুরনো মান রাখে। সমাধান: ফাইল হিসেবে মাউন্ট, Stakater Reloader, বা অ্যাপে পুনঃসংযোগ।

### Step 6: Dynamic database credentials ⭐ | ধাপ ৬: ডায়নামিক DB ক্রেডেনশিয়াল

**English:** The best secret is one that **expires by itself**. Vault creates a **unique Postgres user per request** with a 5-minute lease, and drops it afterwards.
**বাংলা:** সেরা সিক্রেট যা **নিজে থেকেই মেয়াদোত্তীর্ণ হয়**। Vault প্রতি অনুরোধে আলাদা Postgres ইউজার বানায়, ৫ মিনিট পর মুছে দেয়।

```bash
kubectl -n secrets-demo run pg --image=postgres:16-alpine --env=POSTGRES_PASSWORD=bootstrap-only --port=5432
kubectl -n secrets-demo expose pod pg --port=5432
kubectl -n secrets-demo wait --for=condition=Ready pod/pg --timeout=60s

v secrets enable database
v write database/config/demo-pg \
  plugin_name=postgresql-database-plugin allowed_roles=notes-ro \
  "connection_url=postgresql://{{username}}:{{password}}@pg.secrets-demo:5432/postgres?sslmode=disable" \
  username=postgres password=bootstrap-only
v write database/roles/notes-ro db_name=demo-pg default_ttl=5m max_ttl=1h \
  "creation_statements=CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}'; GRANT pg_read_all_data TO \"{{name}}\";"

v read database/creds/notes-ro          # username v-root-notes-ro-XXXX, password, lease_duration 5m
v read database/creds/notes-ro          # a DIFFERENT user each time | প্রতিবার আলাদা
kubectl -n secrets-demo exec pg -- psql -U postgres -c '\du' | grep v-          # the temp roles

v write -f database/rotate-root/demo-pg  # now only Vault knows the admin password 🔒
```

**English:** Lease revoked or expired → user dropped. A leaked credential is useless within minutes, and Vault's audit log shows which identity requested which credential.
**বাংলা:** লিজ শেষ → ইউজার মুছে যায়। ফাঁস হলেও কয়েক মিনিটে অকেজো; অডিট লগে কে চেয়েছিল তা থাকে।

### Step 7 (concept): The AWS way | ধাপ ৭ (ধারণা): AWS পদ্ধতি

```yaml
# ClusterSecretStore using AWS Secrets Manager, authenticated by EKS Pod Identity on ESO's SA (Day 097)
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata: { name: aws }
spec:
  provider:
    aws:
      service: SecretsManager
      region: ap-south-1
# RDS with manage_master_user_password = true rotates the password in Secrets Manager;
# ESO picks it up → no human ever sees the DB password (Day 118 capstone).
```

### Cleanup | পরিষ্কার

```bash
kubectl delete namespace secrets-demo
helm uninstall vault -n vault && kubectl delete namespace vault     # keep ESO for Day 118
```

---

## ✅ Exercises | অনুশীলন

1. Move `notes-dev`'s `notes-db` from a SealedSecret to an ExternalSecret (via Git), with Vault path `secret/notes/dev/db`. What happens to the existing Postgres password? | notes-dev-কে ESO-তে।
2. Install **Stakater Reloader** and make the api restart automatically when `notes-db` changes. | Reloader।
3. Encrypt a values file with **SOPS + age** and decrypt it in a pipeline. Compare the developer experience with Sealed Secrets. | SOPS।
4. Enable Vault's **file audit device** and find the log entry for your `database/creds` read. | অডিট লগ।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How do you manage secrets in Kubernetes? Are K8s Secrets secure by default? | K8s Secret কি নিরাপদ?
2. Sealed Secrets vs External Secrets Operator vs SOPS? | তুলনা?
3. What are dynamic secrets and why are they better? | ডায়নামিক সিক্রেট কী?
4. How does a pod authenticate to Vault without a stored password? | পাসওয়ার্ড ছাড়া কীভাবে?
5. How do you rotate a database password with zero downtime? | ডাউনটাইম ছাড়া রোটেশন?

## 📚 Resources | রিসোর্স

- [External Secrets Operator](https://external-secrets.io/)
- [Vault Kubernetes auth](https://developer.hashicorp.com/vault/docs/auth/kubernetes) · [Vault database secrets engine](https://developer.hashicorp.com/vault/docs/secrets/databases)
- [OpenBao](https://openbao.org/) · [SOPS](https://getsops.io/)
- [Kubernetes: good practices for Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)

---

[⬅️ Day 108](day-108-image-security-sbom-signing.md) | [🏠 Home](../README.md) | [Day 110 ➡️](day-110-k8s-security-policy.md)
