# Day 086: ConfigMaps & Secrets | দিন ৮৬: ConfigMap ও Secret

> 🔵 **Level:** Intermediate | **Time:** ~3 hours | **লেভেল:** মধ্যম | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 085](day-085-services.md) | [🏠 Home](../README.md) | [Day 087 ➡️](day-087-storage.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Separate configuration from images with ConfigMaps | ConfigMap দিয়ে ইমেজ থেকে কনফিগ আলাদা
- Store credentials in Secrets, and understand their limits | Secret-এ ক্রেডেনশিয়াল ও তার সীমাবদ্ধতা
- Inject config as environment variables or files | env বা ফাইল হিসেবে কনফিগ
- Roll pods when config changes | কনফিগ বদলালে পড রোল করা
- Make Secrets safe for Git with **Sealed Secrets** | **Sealed Secrets** দিয়ে Git-এ নিরাপদ Secret

---

## ⚙️ 1. Why Externalize Config? | কেন কনফিগ বাইরে রাখবেন?

**English:** The **same image** should run in dev, staging and prod (build once, Day 038). What differs is **configuration**: URLs, feature flags, log levels, passwords. That's the 12-Factor rule "store config in the environment".
**বাংলা:** **একই ইমেজ** dev, staging ও prod-এ চলবে; যা বদলায় তা হলো **কনফিগারেশন** — 12-Factor নিয়ম: "কনফিগ পরিবেশে রাখুন"।

```mermaid
flowchart LR
    IMG["🐳 notes-api:v1.5.0<br/>(same everywhere)"] --> DEV & PROD
    CMD["⚙️ ConfigMap (dev)<br/>LOG_LEVEL=debug"] --> DEV["📦 dev pod"]
    SD["🔐 Secret (dev)"] --> DEV
    CMP["⚙️ ConfigMap (prod)<br/>LOG_LEVEL=info"] --> PROD["📦 prod pod"]
    SP["🔐 Secret (prod)"] --> PROD
```

| | **ConfigMap** | **Secret** |
|--|---------------|------------|
| For (EN) | Non-sensitive config | Passwords, tokens, keys, TLS certs |
| Storage | Plain text in etcd | **base64** in etcd (⚠️ encoding, NOT encryption) |
| Extra protection | — | Encryption at rest (opt-in / managed K8s), RBAC, not shown by `describe` |
| Size limit | 1 MiB | 1 MiB |

> ⚠️ **Secrets are only as secure as your cluster.** Anyone who can `get secrets` in a namespace, or create a pod there, can read them. Lock it down with RBAC (Day 093) and enable etcd encryption (on by default on EKS with KMS envelope encryption).
> namespace-এ যে `get secrets` বা পড তৈরি করতে পারে, সে Secret পড়তে পারে।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

```bash
cd ~/notes-stack/k8s
kubectl config set-context --current --namespace=notes
```

### Part 1: ConfigMap for app settings | পর্ব ১: অ্যাপ সেটিং-এর ConfigMap

`config.yaml`
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: notes-config
data:
  REDIS_URL: "redis://cache:6379/0"
  APP_VERSION: "k8s-dev"
  LOG_LEVEL: "info"
  # A whole file as a value | একটি সম্পূর্ণ ফাইল মান হিসেবে
  motd.txt: |
    Welcome to notes-stack on Kubernetes ☸️
    স্বাগতম!
```

### Part 2: Secret for the database | পর্ব ২: ডেটাবেসের Secret

**English:** Generate it, **don't hand-write base64**. And don't commit plain Secrets to Git (Part 5 solves this).
**বাংলা:** নিজে base64 লিখবেন না, জেনারেট করুন — আর সাধারণ Secret Git-এ কমিট করবেন না (পর্ব ৫ এর সমাধান)।

```bash
DB_PASS=$(openssl rand -hex 16)
kubectl create secret generic notes-db \
  --from-literal=POSTGRES_USER=notes \
  --from-literal=POSTGRES_PASSWORD="$DB_PASS" \
  --from-literal=POSTGRES_DB=notes \
  --from-literal=DATABASE_URL="postgresql://notes:${DB_PASS}@db:5432/notes"

kubectl get secret notes-db -o yaml | head -12          # base64 values
kubectl get secret notes-db -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 -d; echo   # 😬 trivially decoded
kubectl describe secret notes-db                         # sizes only, not values
echo "secret.yaml" >> ~/notes-stack/.gitignore
```

> 💡 `stringData:` in a Secret manifest lets you write plain values that Kubernetes encodes for you. Handy, but **never commit that file**.
> `stringData` সুবিধাজনক, কিন্তু সেই ফাইল কখনো কমিট করবেন না।

### Part 3: Use them | পর্ব ৩: ব্যবহার করুন

Update `db.yaml` (container section) | `db.yaml` আপডেট:
```yaml
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          envFrom:                          # all keys as env vars | সব কী env হিসেবে
            - secretRef:
                name: notes-db
```
> Postgres ignores unknown vars like `DATABASE_URL`. That's harmless. | অজানা ভেরিয়েবল উপেক্ষিত হয়।

Update `api.yaml` (container section) | `api.yaml` আপডেট:
```yaml
      containers:
        - name: api
          image: notes-api:dev
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8000
          envFrom:
            - configMapRef:
                name: notes-config          # REDIS_URL, APP_VERSION, LOG_LEVEL…
          env:
            - name: DATABASE_URL            # pick ONE key from the Secret | Secret থেকে একটি কী
              valueFrom:
                secretKeyRef:
                  name: notes-db
                  key: DATABASE_URL
          volumeMounts:
            - name: config-files
              mountPath: /etc/notes         # files from the ConfigMap | ConfigMap থেকে ফাইল
              readOnly: true
      volumes:
        - name: config-files
          configMap:
            name: notes-config
            items:
              - key: motd.txt
                path: motd.txt
```

```bash
kubectl apply -f config.yaml -f db.yaml -f api.yaml
kubectl rollout status deploy/db && kubectl rollout status deploy/api
kubectl exec deploy/api -- sh -c 'echo $LOG_LEVEL; cat /etc/notes/motd.txt'
curl -s localhost:8080/api/notes | jq length       # works with the new password ✅
```

> ⚠️ Changing `POSTGRES_PASSWORD` doesn't change the password of an **already initialized** database, because the image only uses it on first init. Our DB has no persistence yet, so the new pod initialized fresh (and your old notes are gone). Day 087 fixes persistence.
> ইতিমধ্যে চালু DB-র পাসওয়ার্ড env বদলালে বদলায় না।

### Part 4: Config changes and rollouts | পর্ব ৪: কনফিগ বদল ও রোলআউট

```bash
kubectl patch configmap notes-config --type merge -p '{"data":{"LOG_LEVEL":"debug","motd.txt":"Updated motd!\n"}}'
sleep 70
kubectl exec deploy/api -- sh -c 'echo $LOG_LEVEL; cat /etc/notes/motd.txt'
#   info            ← env vars are fixed at container start | env স্টার্টে স্থির
#   Updated motd!   ← mounted files update eventually (~1 min) | ফাইল আপডেট হয়
```

| Injection | Updates live? |
|-----------|---------------|
| `env` / `envFrom` | ❌ Only on pod restart |
| Volume mount (no `subPath`) | ✅ After a short delay (app must re-read the file) |
| Volume mount **with `subPath`** | ❌ Never |

**How to roll pods on config change | কনফিগ বদলে পড রোল করার উপায়:**
```bash
kubectl rollout restart deploy/api        # manual | হাতে
```
Automatic options: **Kustomize `configMapGenerator`** (name hash suffix → new name → new rollout, Day 096), or a **Helm checksum annotation** (Day 095).
স্বয়ংক্রিয়: Kustomize হ্যাশ সাফিক্স বা Helm checksum।

**Immutable ConfigMaps/Secrets | অপরিবর্তনীয়:** `immutable: true` protects against accidental edits and reduces API server load. Change = create a new one with a new name.

### Part 5: Secrets in Git with Sealed Secrets | পর্ব ৫: Sealed Secrets দিয়ে Git-এ Secret

```mermaid
flowchart LR
    DEV["👩‍💻 kubeseal<br/>(public key)"] -- "encrypt" --> SS["🔒 SealedSecret YAML<br/>safe to commit ✅"] --> GIT["📁 Git"] --> CL["☸️ cluster"]
    CTRL["🔑 sealed-secrets controller<br/>(private key, in-cluster only)"] -- "decrypt" --> SEC["🔐 Secret notes-db"]
    CL --> CTRL
```

```bash
# Install the controller (Helm: explained on Day 095) | কন্ট্রোলার ইনস্টল
helm repo add sealed-secrets https://bitnami-labs.github.io/sealed-secrets
helm install sealed-secrets sealed-secrets/sealed-secrets -n kube-system \
  --set fullnameOverride=sealed-secrets-controller

# Install the kubeseal CLI (check the latest version on GitHub) | kubeseal CLI
KS=$(curl -s https://api.github.com/repos/bitnami-labs/sealed-secrets/releases/latest | grep -oP '"tag_name": "v\K[^"]+')
curl -sL "https://github.com/bitnami-labs/sealed-secrets/releases/download/v${KS}/kubeseal-${KS}-linux-amd64.tar.gz" | tar xz kubeseal
sudo install -m 755 kubeseal /usr/local/bin/ && rm kubeseal

# Seal the existing secret | বিদ্যমান Secret সিল করুন
kubectl get secret notes-db -o yaml \
  | kubeseal --controller-namespace kube-system --format yaml > sealed-notes-db.yaml
cat sealed-notes-db.yaml | head -15       # encryptedData: AgB3x… (only the cluster can decrypt)
git -C ~/notes-stack add k8s/sealed-notes-db.yaml k8s/config.yaml k8s/db.yaml k8s/api.yaml

# Prove it: delete the Secret, apply the SealedSecret → controller recreates it | প্রমাণ
kubectl delete secret notes-db
kubectl apply -f sealed-notes-db.yaml
sleep 5 && kubectl get secret notes-db
```

| Approach | How (EN) | কীভাবে (বাংলা) |
|----------|----------|----------------|
| **Sealed Secrets** | Encrypt for one cluster; commit ciphertext | এক ক্লাস্টারের জন্য এনক্রিপ্ট |
| **SOPS** (+ age/KMS) | Encrypt values in YAML files; decrypt in CI/Argo CD | YAML-এর মান এনক্রিপ্ট |
| **External Secrets Operator** ⭐ | Sync from AWS Secrets Manager / Vault into K8s Secrets | বাইরের ভল্ট থেকে সিঙ্ক |
| **Secrets Store CSI driver** | Mount secrets from a vault as files (no K8s Secret) | ফাইল হিসেবে মাউন্ট |

> 💾 **Back up the Sealed Secrets private key** (`kubectl get secret -n kube-system -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml`). Without it, a rebuilt cluster can't decrypt your sealed files.
> প্রাইভেট কী ব্যাকআপ রাখুন — না হলে নতুন ক্লাস্টার ডিক্রিপ্ট করতে পারবে না।

```bash
git -C ~/notes-stack commit -m "feat(k8s): configmap, sealed secret for db credentials"
```

---

## ✅ Exercises | অনুশীলন

1. Mount the full `notes-config` ConfigMap as a directory and list the files. One file per key! | পুরো ConfigMap ডিরেক্টরি হিসেবে।
2. Create a `docker-registry` Secret for GHCR and reference it with `imagePullSecrets` in a Deployment that pulls a private image. | imagePullSecrets ব্যবহার।
3. Mark `notes-config` `immutable: true`, then try to patch it. What happens? | immutable-এ patch চেষ্টা।
4. Compare External Secrets Operator with Sealed Secrets for the Day 097 EKS cluster. Which would you choose and why? | কোনটি বেছে নেবেন?

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. ConfigMap vs Secret? | পার্থক্য?
2. Are Kubernetes Secrets encrypted? | Secret কি এনক্রিপ্টেড?
3. How do pods pick up config changes? | পড কীভাবে কনফিগ পরিবর্তন পায়?
4. How do you manage secrets in a GitOps workflow? | GitOps-এ সিক্রেট কীভাবে?
5. How do you pull images from a private registry? | প্রাইভেট রেজিস্ট্রি থেকে ইমেজ?

## 📚 Resources | রিসোর্স

- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) · [Good practices for Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) · [External Secrets Operator](https://external-secrets.io/)

---

[⬅️ Day 085](day-085-services.md) | [🏠 Home](../README.md) | [Day 087 ➡️](day-087-storage.md)
