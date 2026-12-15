# Day 098: GitOps with Argo CD | দিন ৯৮: Argo CD দিয়ে GitOps

> 🔴 **Level:** Advanced | **Time:** ~3-4 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 097](day-097-eks-terraform.md) | [🏠 Home](../README.md) | [Day 099 ➡️](day-099-service-mesh.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Explain the four GitOps principles and push vs pull deployment | GitOps-এর চার নীতি, push বনাম pull
- Install Argo CD and deploy `notes-gitops` overlays as Applications | Argo CD ইনস্টল ও Application
- See sync, self-heal, prune, drift detection and rollback-by-revert | sync, self-heal, prune, drift ও revert
- Connect CI to CD: CI builds the image, then commits the new tag to the GitOps repo | CI → GitOps রিপোতে ট্যাগ কমিট
- Manage many apps with app-of-apps | app-of-apps

---

## 🔁 1. What is GitOps? | GitOps কী?

**English:** **GitOps** = operating infrastructure and applications through **Git as the single source of truth**, with an **agent inside the cluster** that continuously makes reality match Git. It's the Kubernetes reconciliation loop (Day 081), extended to your Git repo.
**বাংলা:** **GitOps** = **Git-কে একমাত্র সত্যের উৎস** ধরে অবকাঠামো ও অ্যাপ পরিচালনা; **ক্লাস্টারের ভেতরের একটি এজেন্ট** ক্রমাগত বাস্তবতাকে Git-এর সাথে মেলায়। এটি Day 081-এর reconciliation loop — Git পর্যন্ত বিস্তৃত।

| OpenGitOps principle | Meaning (EN) | অর্থ (বাংলা) |
|----------------------|--------------|--------------|
| **Declarative** | Desired state is described, not scripted | ঘোষণামূলক |
| **Versioned & immutable** | Stored in Git: history, review, revert | Git-এ সংরক্ষিত |
| **Pulled automatically** | Agents pull desired state; no external push | এজেন্ট টেনে আনে |
| **Continuously reconciled** | Drift is detected and corrected | ক্রমাগত মেলানো |

```mermaid
flowchart LR
    subgraph PUSH["❌ Push-based CD (Month 3)"]
        CI1["CI runner"] -- "kubectl apply<br/>(needs cluster creds!)" --> K1["☸️ cluster"]
    end
    subgraph PULL["✅ Pull-based GitOps"]
        DEV["👩‍💻 PR merged"] --> APP["📦 notes-stack repo"] --> CI2["CI: test, build, push image"]
        CI2 -- "commit new tag" --> GIT["📁 notes-gitops repo"]
        ARGO["🐙 Argo CD (in cluster)"] -- "pull & compare<br/>every ~3 min / webhook" --> GIT
        ARGO -- "apply diff" --> K2["☸️ cluster"]
    end
```

| Benefit (EN) | সুবিধা (বাংলা) |
|--------------|----------------|
| CI needs **no cluster credentials** | CI-তে ক্লাস্টার ক্রেডেনশিয়াল লাগে না |
| Every change is a **reviewed commit**: audit trail for free | প্রতিটি পরিবর্তন রিভিউকৃত কমিট |
| **Rollback = `git revert`** | রোলব্যাক = git revert |
| Manual `kubectl edit` drift is **detected and undone** | হাতের পরিবর্তন শনাক্ত ও বাতিল |
| Disaster recovery: new cluster + point Argo CD at Git | DR সহজ |

**Argo CD vs Flux | তুলনা:** both are CNCF-graduated. **Argo CD** has a rich UI and the Application/ApplicationSet model. **Flux** is a lighter set of controllers, CLI-first. The concepts transfer.

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: Install Argo CD with Helm | ধাপ ১: Helm দিয়ে Argo CD ইনস্টল

`~/notes-stack/platform/argocd-values.yaml`
```yaml
configs:
  params:
    server.insecure: true            # TLS terminates at Traefik (lab) | Traefik-এ TLS
server:
  ingress:
    enabled: true
    ingressClassName: traefik
    hostname: argocd.localtest.me
dex:
  enabled: false                     # no SSO in the lab | ল্যাবে SSO নেই
```

```bash
helm repo add argo https://argoproj.github.io/argo-helm && helm repo update
helm install argocd argo/argo-cd -n argocd --create-namespace -f ~/notes-stack/platform/argocd-values.yaml
kubectl -n argocd rollout status deploy/argocd-server

# Initial admin password | প্রাথমিক অ্যাডমিন পাসওয়ার্ড
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
```

🌐 Open **http://argocd.localtest.me:8080** → user `admin` + the password. | ব্রাউজারে খুলুন।

CLI (optional) | CLI (ঐচ্ছিক):
```bash
# install: https://argo-cd.readthedocs.io/en/stable/cli_installation/
argocd login argocd.localtest.me:8080 --plaintext --grpc-web --username admin \
  --password "$(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d)"
argocd account update-password           # then delete argocd-initial-admin-secret | পাসওয়ার্ড বদলান
```

### Step 2: Your first Application | ধাপ ২: প্রথম Application

**English:** An **Application** says: *render this Git path, apply it to this cluster/namespace, and keep it in sync.*
**বাংলা:** **Application** বলে: *এই Git পাথ রেন্ডার করো, এই ক্লাস্টার/namespace-এ প্রয়োগ করো, সিঙ্কে রাখো।*

`~/notes-gitops/argocd/notes-dev.yaml`
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: notes-dev
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io   # deleting the app deletes its resources | অ্যাপ মুছলে রিসোর্সও
spec:
  project: default
  source:
    repoURL: https://github.com/your-github-user/notes-gitops.git
    targetRevision: main
    path: apps/notes/overlays/dev                # Kustomize detected automatically | স্বয়ংক্রিয় শনাক্ত
  destination:
    server: https://kubernetes.default.svc       # the cluster Argo CD runs in
    namespace: notes-dev
  syncPolicy:
    automated:
      prune: true          # delete what was removed from Git | Git থেকে মুছলে ক্লাস্টার থেকেও
      selfHeal: true       # undo manual drift | হাতের পরিবর্তন বাতিল
    syncOptions:
      - CreateNamespace=true
    retry:
      limit: 5
      backoff: { duration: 10s, factor: 2, maxDuration: 3m }
```

```bash
cd ~/notes-gitops
kubectl apply -f argocd/notes-dev.yaml
kubectl -n argocd get applications -w        # SYNC STATUS: Synced, HEALTH: Healthy ✅
```

> 📌 `notes-dev` already exists from Day 096's `kubectl apply -k`. Argo CD **adopts** those objects (same names) and from now on owns them. Private repo? Add credentials: `argocd repo add https://github.com/you/notes-gitops.git --username you --password <fine-grained token, read-only>`.
> Argo CD বিদ্যমান অবজেক্ট গ্রহণ করে। প্রাইভেট রিপোর জন্য read-only টোকেন দিন।

In the UI, click **notes-dev** to see the tree: Deployment → ReplicaSet → Pods, plus Services, Ingress, StatefulSet, PVCs, SealedSecret, NetworkPolicies, the hashed ConfigMap. | UI-তে রিসোর্স ট্রি দেখুন।

### Step 3: GitOps in action | ধাপ ৩: GitOps-এর কার্যকারিতা

**A. Self-heal: manual drift is reverted | হাতের পরিবর্তন বাতিল**
```bash
kubectl -n notes-dev scale deploy web --replicas=5
kubectl -n notes-dev get deploy web -w        # 5 → back to 2 within seconds ✅
kubectl -n notes-dev delete svc web
kubectl -n notes-dev get svc web              # recreated ✅
```

**B. Change via Git | Git দিয়ে পরিবর্তন**
```bash
cd ~/notes-gitops
cat >> apps/notes/overlays/dev/kustomization.yaml <<'EOF'
replicas:
  - name: web
    count: 3
EOF
git commit -am "dev: 3 web replicas" && git push
argocd app sync notes-dev 2>/dev/null || echo "or click Refresh in the UI (auto-poll ~3 min)"
kubectl -n notes-dev get deploy web           # 3/3 ✅
```

**C. Rollback = revert | রোলব্যাক = revert**
```bash
git revert --no-edit HEAD && git push
# → web back to 2. History shows who changed what and why. | ইতিহাসে সব থাকে
```

**D. Prune: delete in Git, deleted in cluster | Git-এ মুছলে ক্লাস্টারেও মুছে**
```bash
sed -i '/pdb.yaml/d' apps/notes/base/kustomization.yaml
git commit -am "test: remove pdb" && git push && argocd app sync notes-dev
kubectl -n notes-dev get pdb                 # gone ✅ (it would vanish from notes-prod too!)
git revert --no-edit HEAD && git push         # bring it back | ফিরিয়ে আনুন
```

> ⚠️ Prune deletes **everything** that leaves Git, PVCs included. Removing `backup-cronjob.yaml` would also delete the `db-backups` PVC and its backups. For precious objects add the annotation `argocd.argoproj.io/sync-options: Prune=false`.
> Prune সব মুছে দেয়, PVC-সহ — মূল্যবান অবজেক্টে `Prune=false` দিন।

> ⚠️ With selfHeal on, `kubectl edit` in production **won't stick**. That's the point. Emergency? Change Git (fast PR), or temporarily disable auto-sync for that app and document why.
> selfHeal চালু থাকলে `kubectl edit` টিকবে না — জরুরি অবস্থায় Git বদলান।

### Step 4: CI bumps the image tag | ধাপ ৪: CI ইমেজ ট্যাগ বাড়ায়

**English:** The final link: when `notes-stack` builds a new image, CI **commits the new tag to `notes-gitops`**. It never touches the cluster.
**বাংলা:** শেষ সংযোগ: `notes-stack` নতুন ইমেজ বানালে CI **`notes-gitops`-এ নতুন ট্যাগ কমিট করে** — ক্লাস্টার স্পর্শ করে না।

```mermaid
sequenceDiagram
    participant Dev as 👩‍💻 Developer
    participant App as notes-stack (GitHub)
    participant CI as GitHub Actions
    participant Reg as GHCR
    participant Ops as notes-gitops
    participant Argo as Argo CD
    participant K8s as kind cluster
    Dev->>App: merge PR to main
    App->>CI: release.yml (Day 044)
    CI->>Reg: push notes-api:sha-abc1234
    CI->>Ops: commit "dev: api → sha-abc1234"
    Argo->>Ops: poll / webhook: new commit
    Argo->>K8s: apply → rolling update
    K8s-->>Argo: Healthy ✅
```

1. Create a **fine-grained personal access token** with *Contents: read & write* on **only** `notes-gitops`. Save it in `notes-stack` → Settings → Secrets → Actions as `GITOPS_TOKEN`. (A GitHub App or deploy key is even better for teams.)
   শুধু `notes-gitops`-এ লেখার অনুমতিসহ fine-grained টোকেন বানিয়ে `GITOPS_TOKEN` নামে রাখুন।

2. Add a job to `notes-stack/.github/workflows/release.yml` | জব যোগ করুন:
```yaml
  gitops-bump:
    name: Bump image tag in notes-gitops
    needs: image                               # the Day 044 build job
    runs-on: ubuntu-latest
    concurrency: gitops-bump                   # one bump at a time | একবারে একটি
    steps:
      - uses: actions/checkout@v4
        with:
          repository: ${{ github.repository_owner }}/notes-gitops
          token: ${{ secrets.GITOPS_TOKEN }}

      - name: Choose environment and tag | এনভায়রনমেন্ট ও ট্যাগ
        id: t
        run: |
          if [[ "$GITHUB_REF" == refs/tags/v* ]]; then
            echo "env=prod" >> "$GITHUB_OUTPUT"
            echo "tag=${GITHUB_REF_NAME#v}" >> "$GITHUB_OUTPUT"     # v1.6.0 → 1.6.0 (metadata-action format)
          else
            echo "env=dev" >> "$GITHUB_OUTPUT"
            echo "tag=sha-${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"     # matches type=sha,prefix=sha-
          fi

      - name: kustomize edit set image
        working-directory: apps/notes/overlays/${{ steps.t.outputs.env }}
        run: |
          # kustomize is preinstalled on GitHub-hosted Ubuntu runners
          for s in api web; do
            kustomize edit set image "notes-$s=ghcr.io/${{ github.repository_owner }}/notes-$s:${{ steps.t.outputs.tag }}"
          done
          git diff

      - name: Commit & push
        run: |
          git config user.name  "notes-ci"
          git config user.email "notes-ci@users.noreply.github.com"
          git commit -am "${{ steps.t.outputs.env }}: notes → ${{ steps.t.outputs.tag }} (${GITHUB_SHA::7})" || exit 0
          git push
```

3. Push a change to `notes-stack` main and watch: Actions → new commit in `notes-gitops` → Argo CD rolls `notes-dev` to `ghcr.io/<you>/notes-api:sha-…`. | পরিবর্তন পুশ করে দেখুন।

```bash
kubectl -n notes-dev get deploy api -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
curl -s http://dev.notes.localtest.me:8080/api/notes | jq length
```

> 💡 **Promotion to prod** = a `v*` tag → CI bumps `overlays/prod`. Many teams instead have CI open a **pull request** against `notes-gitops` for prod, so a human approves production changes. **Argo CD Image Updater** can also watch registries and write tags back to Git.
> প্রোডাকশনে প্রোমোশন: `v*` ট্যাগ, অথবা prod-এর জন্য PR খুলে মানুষের অনুমোদন।

### Step 5: App-of-apps | ধাপ ৫: app-of-apps

**English:** One **root** Application points at the `argocd/` folder, which contains all other Applications. Add a file to Git → a new app appears. The whole cluster is bootstrapped from one `kubectl apply`.
**বাংলা:** একটি **root** Application `argocd/` ফোল্ডারকে নির্দেশ করে, যেখানে বাকি সব Application আছে। এক `kubectl apply`-এ পুরো ক্লাস্টার বুটস্ট্র্যাপ।

```mermaid
flowchart TB
    ROOT["🌳 root (bootstrap/root.yaml)"] --> D["notes-dev"] & P["notes-prod"] & S["sealed-secrets (Helm chart)"]
    D --> RD["apps/notes/overlays/dev"]
    P --> RP["apps/notes/overlays/prod"]
```

`~/notes-gitops/argocd/notes-prod.yaml`: copy `notes-dev.yaml`, change `name`, `path: apps/notes/overlays/prod` and `namespace: notes-prod`. | prod-এর জন্য কপি করে বদলান।

`~/notes-gitops/bootstrap/root.yaml`
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/your-github-user/notes-gitops.git
    targetRevision: main
    path: argocd                      # every *.yaml here is an Application
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated: { prune: true, selfHeal: true }
```

```bash
cd ~/notes-gitops
git add argocd bootstrap && git commit -m "feat: app-of-apps with notes-dev and notes-prod" && git push
kubectl apply -f bootstrap/root.yaml
kubectl -n argocd get applications            # root, notes-dev, notes-prod ✅
kubectl -n notes-prod rollout status deploy/api
curl -s http://prod.notes.localtest.me:8080/api/notes | jq length
```

### Step 6: Retire the hand-managed `notes` namespace | ধাপ ৬: হাতে-চালানো `notes` namespace অবসর

**English:** Move your notes data into `notes-prod`, then delete the old namespace. From now on, **only Git** changes the cluster.
**বাংলা:** পুরনো ডেটা `notes-prod`-এ সরান, তারপর পুরনো namespace মুছুন। এখন থেকে **শুধু Git** ক্লাস্টার বদলায়।

```bash
kubectl -n notes exec db-0 -- sh -c 'pg_dump -U "$POSTGRES_USER" --data-only "$POSTGRES_DB"' > /tmp/notes-data.sql
kubectl -n notes-prod exec -i db-0 -- sh -c 'psql -U "$POSTGRES_USER" "$POSTGRES_DB"' < /tmp/notes-data.sql
kubectl -n notes-prod exec deploy/cache -- redis-cli FLUSHALL     # drop stale cached list | পুরনো ক্যাশ মুছুন
curl -s http://prod.notes.localtest.me:8080/api/notes | jq length   # your notes ✅

helm uninstall notes -n notes
kubectl delete namespace notes
```

> 📝 `--data-only` works because the API already created the `notes` table in `notes-prod` on startup. The dump also resets the ID sequence, so new notes won't collide with imported ones.
> API আগেই টেবিল তৈরি করেছে; ডাম্প sequence-ও ঠিক করে।

### Sync waves & hooks (concept) | সিঙ্ক ওয়েভ ও হুক

```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "-1"        # db before api (lower first) | কম আগে
---
metadata:
  annotations:
    argocd.argoproj.io/hook: PreSync           # migration Job before every sync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
```

**Progressive delivery:** **Argo Rollouts** replaces a Deployment's rolling update with **canary/blue-green** steps gated by metrics (Day 099 shows the traffic-splitting half of that idea). | Argo Rollouts দিয়ে ক্যানারি/ব্লু-গ্রিন।

---

## ✅ Exercises | অনুশীলন

1. Configure a **GitHub webhook** to Argo CD so syncs happen in seconds instead of ~3 minutes. (kind isn't reachable from GitHub. Discuss how you'd do it on EKS.) | ওয়েবহুক।
2. Add the `sealed-secrets` controller as an Argo CD Application using the Helm chart as the source (pin `targetRevision` to the chart version from `helm list -A`). | Helm চার্ট উৎস হিসেবে।
3. Create an **AppProject** `notes` that only allows the `notes-*` namespaces and the `notes-gitops` repo, and move both apps into it. | AppProject দিয়ে সীমাবদ্ধতা।
4. Replace the two `notes-*.yaml` files with one **ApplicationSet** using a list generator (`env: [dev, prod]`). | ApplicationSet।

<details>
<summary>💡 Solution: Exercise 4 | সমাধান</summary>

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: notes
  namespace: argocd
spec:
  goTemplate: true
  generators:
    - list:
        elements:
          - env: dev
          - env: prod
  template:
    metadata:
      name: 'notes-{{.env}}'
    spec:
      project: default
      source:
        repoURL: https://github.com/your-github-user/notes-gitops.git
        targetRevision: main
        path: 'apps/notes/overlays/{{.env}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: 'notes-{{.env}}'
      syncPolicy:
        automated: { prune: true, selfHeal: true }
        syncOptions: [CreateNamespace=true]
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is GitOps? Push vs pull deployments? | GitOps কী?
2. How does Argo CD detect and handle drift? | drift কীভাবে সামলায়?
3. How do you roll back in a GitOps workflow? | GitOps-এ রোলব্যাক?
4. How do secrets work with GitOps? | GitOps-এ সিক্রেট?
5. How does CI hand off to CD in your pipeline? | CI কীভাবে CD-কে হস্তান্তর করে?
6. What's the app-of-apps pattern? ApplicationSet? | app-of-apps কী?

## 📚 Resources | রিসোর্স

- [OpenGitOps principles](https://opengitops.dev/)
- [Argo CD docs](https://argo-cd.readthedocs.io/)
- [Argo CD best practices](https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/)
- [Flux](https://fluxcd.io/) · [Argo Rollouts](https://argoproj.github.io/rollouts/)

---

[⬅️ Day 097](day-097-eks-terraform.md) | [🏠 Home](../README.md) | [Day 099 ➡️](day-099-service-mesh.md)
