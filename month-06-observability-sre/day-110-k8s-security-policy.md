# Day 110: Kubernetes Security & Policy (Kyverno/OPA) | দিন ১১০: Kubernetes সিকিউরিটি ও পলিসি

> 🔴 **Level:** Advanced | **Time:** ~3-4 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 109](day-109-secrets-management.md) | [🏠 Home](../README.md) | [Day 111 ➡️](day-111-sre-slo-error-budgets.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Layer Kubernetes security: cluster, workload, network, supply chain, runtime | স্তরভিত্তিক নিরাপত্তা
- Write **Kyverno** policies: validate, mutate, generate, verifyImages | Kyverno পলিসি
- Roll out policies safely: Audit → reports → Enforce, tested in CI | নিরাপদে পলিসি চালু
- Know OPA Gatekeeper and built-in ValidatingAdmissionPolicy (CEL) | Gatekeeper ও VAP
- Benchmark with kube-bench and detect runtime threats with Falco | kube-bench ও Falco

---

## 🏰 1. Defense in Depth for Kubernetes | গভীর প্রতিরক্ষা

| Layer | Controls in this course | Day |
|-------|------------------------|-----|
| **Cluster** | Private API endpoint, access entries/RBAC, audit logs, upgrades, CIS benchmark | 093, 097, 110 |
| **Workload** | securityContext, Pod Security Admission, resource limits | 089, 093 |
| **Network** | NetworkPolicies, mTLS mesh | 094, 099 |
| **Supply chain** | Scanning, SBOM, signing, **admission verification** | 107, 108, **110** |
| **Secrets** | Sealed Secrets, ESO/Vault, encryption at rest (KMS) | 086, 109 |
| **Runtime** | Falco/Tetragon detection, read-only FS, no shells | **110** |

## 🚪 2. Admission Control & Policy Engines | অ্যাডমিশন কন্ট্রোল

```mermaid
flowchart LR
    REQ["kubectl apply /<br/>Argo CD sync"] --> AUTH["🪪 authn/authz (RBAC)"]
    AUTH --> MUT["✏️ Mutating admission<br/>(Kyverno mutate: add defaults,<br/>image → digest)"]
    MUT --> SCH["📐 schema validation"]
    SCH --> VAL["✅ Validating admission<br/>PSA · Kyverno validate/verifyImages ·<br/>Gatekeeper · ValidatingAdmissionPolicy"]
    VAL -- "allowed" --> ETCD["💾 etcd"]
    VAL -- "denied + message" --> X["❌ error back to user / Argo CD"]
    ETCD -.-> BG["🔄 background scan → PolicyReports<br/>(existing resources)"]
```

| | **Kyverno** | **OPA Gatekeeper** | **ValidatingAdmissionPolicy** (built-in) |
|--|-------------|-------------------|------------------------------------------|
| Language | YAML (+ CEL) | Rego | CEL |
| Validate | ✅ | ✅ | ✅ |
| Mutate / generate | ✅ / ✅ | ✅ / ❌ | ❌ (MutatingAdmissionPolicy is newer) |
| Image signature verification | ✅ built-in | via external data | ❌ |
| Extra component | Yes | Yes | **No** (GA since K8s 1.30) |
| বাংলা | YAML-এ সহজ, সব ফিচার | Rego শিখতে হয় | বিল্ট-ইন, সহজ নিয়ম |

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: Install Kyverno | ধাপ ১: Kyverno ইনস্টল

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/ && helm repo update
helm install kyverno kyverno/kyverno -n kyverno --create-namespace
kubectl -n kyverno get pods                      # admission, background, cleanup, reports controllers
```

Policies live in Git, synced by a new Argo CD app (like Day 102's `platform-monitoring`) | Git-এ, Argo CD দিয়ে:
```bash
mkdir -p ~/notes-gitops/platform/policies
sed -e 's/platform-monitoring/platform-policies/' -e 's#platform/monitoring#platform/policies#' \
    -e 's/namespace: monitoring/namespace: kyverno/' \
    ~/notes-gitops/argocd/platform-monitoring.yaml > ~/notes-gitops/argocd/platform-policies.yaml
```

### Step 2: Validate: start in **Audit** | ধাপ ২: Validate, প্রথমে Audit

`platform/policies/disallow-latest-tag.yaml`
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-latest-tag
  annotations:
    policies.kyverno.io/title: Disallow latest tag
    policies.kyverno.io/description: Pinned tags make deployments reproducible and rollbacks possible.
spec:
  background: true
  rules:
    - name: require-pinned-tag
      match:
        any:
          - resources: { kinds: [Pod] }
      exclude:
        any:
          - resources: { namespaces: [kube-system, kyverno] }
      validate:
        failureAction: Audit          # report only, for now | এখন শুধু রিপোর্ট
        message: "Image '{{ request.object.spec.containers[0].image }}': use a pinned tag, not ':latest' or no tag."
        pattern:
          spec:
            containers:
              - image: "*:* & !*:latest"
```

`platform/policies/require-requests-limits.yaml`
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-requests-limits
spec:
  background: true
  rules:
    - name: containers-need-resources
      match:
        any:
          - resources:
              kinds: [Pod]
              namespaces: ["notes-*"]
      validate:
        failureAction: Audit
        message: "Every container needs cpu/memory requests and a memory limit (Day 089)."
        pattern:
          spec:
            containers:
              - resources:
                  requests: { cpu: "?*", memory: "?*" }
                  limits: { memory: "?*" }
```

`platform/policies/restrict-registries.yaml`
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: restrict-registries
spec:
  background: true
  rules:
    - name: allowed-images-in-notes
      match:
        any:
          - resources:
              kinds: [Pod]
              namespaces: ["notes-*"]
      validate:
        failureAction: Audit
        message: "Only our GHCR images and approved base images are allowed in notes-* namespaces."
        pattern:
          spec:
            containers:
              - image: "ghcr.io/your-github-user/* | postgres:16-alpine | redis:7-alpine"
```

> 📝 In Kyverno ≥ 1.13 `failureAction` is set per rule (as above). Older versions use `spec.validationFailureAction: Audit|Enforce`.
> পুরনো Kyverno-তে `spec.validationFailureAction`।

```bash
cd ~/notes-gitops && git add argocd platform/policies && git commit -m "sec: kyverno policies (audit)" && git push
sleep 60
kubectl get policyreport -A                                  # PASS / FAIL counts per namespace
kubectl get policyreport -n notes-dev -o json \
  | jq -r '.items[].results[] | select(.result=="fail") | "\(.policy): \(.resources[0].kind)/\(.resources[0].name)"'
```

**English:** Fix every FAIL. For example, a leftover pod using a Docker Hub image in `notes-dev`, or a container without a memory limit. When reports are clean, switch `failureAction: Enforce` in Git. This **Audit → fix → Enforce** sequence is how policy rollouts avoid outages.
**বাংলা:** প্রতিটি FAIL ঠিক করুন; রিপোর্ট পরিষ্কার হলে Git-এ `Enforce` করুন। **Audit → ঠিক → Enforce** — এভাবেই পলিসি আউটেজ ঘটায় না।

```bash
# after switching disallow-latest-tag to Enforce:
kubectl -n notes-dev run bad --image=nginx:latest
# Error from server: admission webhook "validate.kyverno.svc-fail" denied the request:
#   policy Pod/notes-dev/bad for resource violation: disallow-latest-tag … ✅
kubectl -n notes-dev create deployment bad2 --image=nginx       # Deployments are blocked too (autogen rules)
```

### Step 3: Generate: secure defaults for every new namespace | ধাপ ৩: Generate

`platform/policies/default-deny-new-namespaces.yaml`
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: default-deny-new-namespaces
spec:
  rules:
    - name: add-default-deny
      match:
        any:
          - resources:
              kinds: [Namespace]
              selector:
                matchLabels: { zero-trust: "true" }
      generate:
        apiVersion: networking.k8s.io/v1
        kind: NetworkPolicy
        name: default-deny
        namespace: "{{ request.object.metadata.name }}"
        synchronize: true                 # recreate if someone deletes it | মুছলে আবার তৈরি
        data:
          spec:
            podSelector: {}
            policyTypes: ["Ingress", "Egress"]
```
```bash
# commit & push, then:
kubectl create namespace team-a && kubectl label namespace team-a zero-trust=true
kubectl -n team-a get networkpolicy          # default-deny appeared ✅
```

> ⚠️ Kyverno needs RBAC permission to create the generated kind. The chart grants NetworkPolicy creation in recent versions; if generation fails, check `kubectl -n kyverno logs deploy/kyverno-background-controller`.
> জেনারেট ব্যর্থ হলে background controller-এর লগ দেখুন।

### Step 4: verifyImages: only signed images in prod | ধাপ ৪: শুধু সাইনড ইমেজ

**English:** This closes the loop from Day 108: images in `notes-prod` must be signed **by our release workflow**. Kyverno also rewrites the tag to the **verified digest**.
**বাংলা:** Day 108-এর চক্র সম্পূর্ণ: `notes-prod`-এ ইমেজ **আমাদের রিলিজ ওয়ার্কফ্লো দিয়ে সাইনড** হতে হবে; Kyverno ট্যাগকে যাচাইকৃত digest-এ বদলায়।

`platform/policies/verify-notes-images.yaml`
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verify-notes-images
spec:
  webhookTimeoutSeconds: 30
  rules:
    - name: signed-by-release-workflow
      match:
        any:
          - resources:
              kinds: [Pod]
              namespaces: [notes-prod]
      verifyImages:
        - imageReferences: ["ghcr.io/your-github-user/notes-*"]
          failureAction: Enforce
          mutateDigest: true
          attestors:
            - entries:
                - keyless:
                    issuer: https://token.actions.githubusercontent.com
                    subject: "https://github.com/your-github-user/notes-stack/.github/workflows/release.yml@*"
                    rekor:
                      url: https://rekor.sigstore.dev
```

```bash
# commit & push. First make sure notes-prod runs a SIGNED release (≥ 1.6.0)! | আগে সাইনড রিলিজ নিশ্চিত করুন
kubectl -n notes-prod run unsigned --image=ghcr.io/your-github-user/notes-api:1.5.0 \
  --overrides='{"spec":{"containers":[{"name":"unsigned","image":"ghcr.io/your-github-user/notes-api:1.5.0","resources":{"requests":{"cpu":"10m","memory":"32Mi"},"limits":{"memory":"64Mi"}}}]}}'
# ❌ denied: … no matching signatures ✅  (1.5.0 was built before Day 108)
kubectl -n notes-prod get pod -l app=notes-api -o jsonpath='{.items[0].spec.containers[0].image}'; echo
# ghcr.io/…/notes-api:1.6.0@sha256:…   ← digest added by Kyverno ✅
```

### Step 5: Test policies before they hit the cluster | ধাপ ৫: CI-তে পলিসি টেস্ট

```bash
# Kyverno CLI: https://kyverno.io/docs/kyverno-cli/  (e.g. `kubectl krew install kyverno`)
kubectl kustomize ~/notes-gitops/apps/notes/overlays/prod > /tmp/prod.yaml
kyverno apply ~/notes-gitops/platform/policies/ --resource /tmp/prod.yaml --policy-report
```
Add the same command as a PR check in `notes-gitops` so a bad manifest fails **in review**, not during an Argo CD sync. | PR চেক হিসেবে যোগ করুন।

### Step 6: Built-in CEL policy (no extra components) | ধাপ ৬: বিল্ট-ইন CEL পলিসি

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata: { name: max-replicas }
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: ["apps"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["deployments"]
  validations:
    - expression: "!has(object.spec.replicas) || object.spec.replicas <= 20"
      message: "Deployments may not exceed 20 replicas (cost guardrail)."
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata: { name: max-replicas }
spec:
  policyName: max-replicas
  validationActions: ["Deny"]
  matchResources:
    namespaceSelector:
      matchExpressions:
        - { key: kubernetes.io/metadata.name, operator: In, values: [notes-dev, notes-prod] }
```
```bash
kubectl apply -f vap.yaml
kubectl -n notes-dev create deployment big --image=busybox:1.36 --replicas=50 -- sleep 1d   # ❌ denied ✅
```

### Step 7: Benchmark & runtime detection | ধাপ ৭: বেঞ্চমার্ক ও রানটাইম শনাক্তকরণ

**CIS benchmark with kube-bench | kube-bench:**
```bash
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job.yaml
kubectl wait --for=condition=complete job/kube-bench --timeout=120s
kubectl logs job/kube-bench | grep -E "^\[FAIL\]|== Summary" | head -20
kubectl delete job kube-bench
```

**Falco (optional, needs eBPF support in your kernel) | Falco (ঐচ্ছিক):**
```bash
helm repo add falcosecurity https://falcosecurity.github.io/charts && helm repo update
helm install falco falcosecurity/falco -n falco --create-namespace --set driver.kind=modern_ebpf --set tty=true
kubectl -n falco rollout status ds/falco
kubectl -n notes-dev exec -it deploy/api -- sh -c 'cat /etc/shadow; exit' 2>/dev/null
kubectl -n falco logs ds/falco | grep -E "Terminal shell|sensitive file"
# Warning A shell was spawned in a container with an attached terminal … container=api ✅
```

**English:** Falco watches system calls and alerts on suspicious behavior: shells in containers, reads of sensitive files, unexpected outbound connections. Route its alerts to Alertmanager or Slack with **Falcosidekick**.
**বাংলা:** Falco সিস্টেম কল দেখে সন্দেহজনক আচরণে সতর্ক করে — কন্টেইনারে শেল, সংবেদনশীল ফাইল পড়া। Falcosidekick দিয়ে অ্যালার্ট পাঠান।

---

## ✅ Exercises | অনুশীলন

1. Write a **mutate** policy that adds `seccompProfile: RuntimeDefault` to pods that don't set it. | mutate পলিসি।
2. Enforce `restricted` Pod Security on `notes-prod` (Day 093 exercise 1) and confirm Kyverno + PSA reports are all green. | restricted PSA।
3. Rewrite `disallow-latest-tag` as a Gatekeeper `ConstraintTemplate` in Rego, and compare readability. | Gatekeeper-এ লিখুন।
4. Enable Kubernetes **audit logging** on kind (kubeadm `extraArgs` + a policy file) and find who deleted a pod. | অডিট লগিং।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is an admission controller? Mutating vs validating? | অ্যাডমিশন কন্ট্রোলার কী?
2. Kyverno vs OPA Gatekeeper vs ValidatingAdmissionPolicy? | তুলনা?
3. How do you roll out a new policy without breaking production? | নিরাপদ রোলআউট?
4. How do you ensure only signed images run in your cluster? | শুধু সাইনড ইমেজ?
5. How would you detect a compromised container at runtime? | রানটাইমে আক্রান্ত কন্টেইনার শনাক্ত?

## 📚 Resources | রিসোর্স

- [Kyverno docs](https://kyverno.io/docs/) · [Kyverno policy library](https://kyverno.io/policies/)
- [OPA Gatekeeper](https://open-policy-agent.github.io/gatekeeper/)
- [ValidatingAdmissionPolicy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)
- [kube-bench](https://github.com/aquasecurity/kube-bench) · [Falco](https://falco.org/)
- [Kubernetes security checklist](https://kubernetes.io/docs/concepts/security/security-checklist/)

---

[⬅️ Day 109](day-109-secrets-management.md) | [🏠 Home](../README.md) | [Day 111 ➡️](day-111-sre-slo-error-budgets.md)
