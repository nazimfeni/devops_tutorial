# Day 117: MLOps & AI in DevOps | দিন ১১৭: MLOps ও DevOps-এ AI

> 🟠 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 116](day-116-platform-engineering.md) | [🏠 Home](../README.md) | [Day 118 ➡️](day-118-capstone-part1.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand how ML systems differ from normal software in delivery and operations | ML সিস্টেম কীভাবে আলাদা
- Know the MLOps lifecycle and tools: tracking, registry, pipelines, serving, monitoring | MLOps জীবনচক্র ও টুল
- Train, track, register and serve a model with **MLflow** | MLflow দিয়ে মডেল ট্রেন, ট্র্যাক ও সার্ভ
- Understand LLMOps: evaluation, cost/latency observability, guardrails | LLMOps
- Use AI assistants and agents in DevOps work **safely** | AI নিরাপদে ব্যবহার

---

## 🤖 1. Why ML Needs Its Own "Ops" | কেন ML-এর আলাদা "Ops"

**English:** In normal software, behavior is defined by **code**. In ML, behavior comes from **code + data + training process**. A model can break without any code change, when the real world drifts away from the training data. So MLOps adds **data and model versioning**, **experiment tracking**, **reproducible training pipelines**, a **model registry** with approvals, and **monitoring for drift and quality**, on top of everything you already know.
**বাংলা:** সাধারণ সফটওয়্যারে আচরণ ঠিক করে **কোড**। ML-এ **কোড + ডেটা + ট্রেনিং**। কোড না বদলেও মডেল নষ্ট হতে পারে — বাস্তব ডেটা ট্রেনিং ডেটা থেকে সরে গেলে। তাই MLOps যোগ করে ডেটা/মডেল ভার্সনিং, এক্সপেরিমেন্ট ট্র্যাকিং, মডেল রেজিস্ট্রি ও ড্রিফট মনিটরিং।

```mermaid
flowchart LR
    D["📊 Data<br/>(versioned: DVC, lakeFS)"] --> T["🧪 Train & experiment<br/>(tracked: MLflow, W&B)"]
    T --> E{"📏 Evaluate<br/>better than prod?<br/>fair? robust?"}
    E -- "yes" --> R["📚 Model registry<br/>version + stage/alias"]
    E -- "no" --> T
    R --> S["🚀 Serve<br/>(KServe, BentoML, SageMaker, API)"]
    S --> M["👀 Monitor<br/>latency · errors · drift · accuracy"]
    M -- "drift detected" --> D
```

| DevOps concept | MLOps equivalent |
|----------------|------------------|
| Source code in Git | Code in Git **+ data versions + hyperparameters** |
| Build artifact (image) | **Trained model** (+ its image) |
| Unit/integration tests | + **data validation**, model **evaluation** vs a baseline, bias checks |
| Artifact registry | **Model registry** (versions, aliases `champion`/`challenger`) |
| Canary deploy | **Shadow** / A/B / canary model rollout |
| Monitoring (RED) | + **data drift**, prediction distribution, ground-truth accuracy |

| Tool | Role |
|------|------|
| **MLflow** | Tracking, registry, packaging, serving (open source) |
| **DVC** | Git-like versioning for data & pipelines |
| **Kubeflow / Argo Workflows / Airflow** | Training pipelines on Kubernetes |
| **KServe / Seldon / BentoML / Ray Serve** | Model serving on Kubernetes (autoscale, canary, GPU) |
| **Evidently / WhyLabs** | Drift & data quality monitoring |
| **SageMaker / Vertex AI / Azure ML** | Managed end-to-end platforms |

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Part 1: Track, register, serve with MLflow | পর্ব ১: MLflow

```bash
mkdir -p ~/ml-demo && cd ~/ml-demo
python3 -m venv .venv && source .venv/bin/activate
pip install mlflow scikit-learn
mlflow server --host 127.0.0.1 --port 5000 &       # tracking server + UI → http://127.0.0.1:5000
```

`train.py`
```python
"""Train an iris classifier, track the run, register the model | মডেল ট্রেন, ট্র্যাক ও রেজিস্টার"""
import sys
import mlflow
import mlflow.sklearn
from sklearn.datasets import load_iris
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, f1_score
from sklearn.model_selection import train_test_split

mlflow.set_tracking_uri("http://127.0.0.1:5000")
mlflow.set_experiment("iris")

n_estimators = int(sys.argv[1]) if len(sys.argv) > 1 else 100
max_depth = int(sys.argv[2]) if len(sys.argv) > 2 else 3

X, y = load_iris(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42, stratify=y)

with mlflow.start_run():
    model = RandomForestClassifier(n_estimators=n_estimators, max_depth=max_depth, random_state=42)
    model.fit(X_train, y_train)
    pred = model.predict(X_test)
    acc, f1 = accuracy_score(y_test, pred), f1_score(y_test, pred, average="macro")

    mlflow.log_params({"n_estimators": n_estimators, "max_depth": max_depth})
    mlflow.log_metrics({"accuracy": acc, "f1_macro": f1})
    mlflow.sklearn.log_model(model, "model", registered_model_name="iris-classifier")
    print(f"accuracy={acc:.3f} f1={f1:.3f}")
```

```bash
python train.py 10 1
python train.py 100 3
python train.py 300 5
```
🌐 **http://127.0.0.1:5000** → experiment **iris**: compare runs (params vs metrics), open **Models → iris-classifier** (versions 1-3). Which version would you promote, and why? | কোন ভার্সন প্রোমোট করবেন?

Serve a version as a REST API | একটি ভার্সন REST API হিসেবে:
```bash
export MLFLOW_TRACKING_URI=http://127.0.0.1:5000
mlflow models serve -m "models:/iris-classifier/2" -p 5001 --env-manager local &
sleep 10
curl -s -X POST localhost:5001/invocations -H 'Content-Type: application/json' \
  -d '{"inputs": [[5.1, 3.5, 1.4, 0.2], [6.7, 3.0, 5.2, 2.3]]}'
# {"predictions": [0, 2]}  → setosa, virginica 🌸
```

> 🐳 **To production | প্রোডাকশনে:** `mlflow models build-docker -m models:/iris-classifier/2 -n ghcr.io/you/iris:2` builds an image you can sign (Day 108) and deploy with your golden path (Day 116), or on **KServe** (`InferenceService` with autoscaling and canary traffic).
> ইমেজ বানিয়ে সাইন করে গোল্ডেন পাথে বা KServe-এ ডিপ্লয়।

### Part 2: A model CI gate (concept) | পর্ব ২: মডেল CI গেট (ধারণা)

```yaml
# .github/workflows/model.yml: promote only if the candidate beats the current champion
jobs:
  train-and-evaluate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install -r requirements.txt
      - run: python validate_data.py            # schema, nulls, ranges (Great Expectations / pandera)
      - run: python train.py
      - run: python evaluate.py --candidate latest --champion champion --min-improvement 0.01
      #        exits 1 if worse → no promotion | খারাপ হলে প্রোমোশন নয়
      - run: python promote.py --alias challenger   # canary/shadow first, then champion
```

## 🧠 2. LLMOps: Running LLM-Powered Features | LLMOps

**English:** Apps that call large language models (chatbots, summarizers, RAG search) bring new operational concerns. Treat **prompts, model versions and retrieval configs as versioned artifacts**, and observe them like any dependency.
**বাংলা:** LLM-ব্যবহারকারী অ্যাপে নতুন অপারেশনাল বিষয় আসে — **প্রম্পট, মডেল ভার্সন, রিট্রিভাল কনফিগ** ভার্সনযুক্ত রাখুন ও পর্যবেক্ষণ করুন।

| Concern | What to do (EN) | কী করবেন (বাংলা) |
|---------|-----------------|------------------|
| **Quality** | Offline **eval sets** run in CI on every prompt/model change; LLM-as-judge + human review | CI-তে ইভ্যালুয়েশন |
| **Cost** | Track tokens per request/user/feature; budgets & alerts; caching | টোকেন ও খরচ ট্র্যাক |
| **Latency** | p95 incl. time-to-first-token; streaming; timeouts & fallbacks | লেটেন্সি ও ফলব্যাক |
| **Observability** | OpenTelemetry **GenAI semantic conventions** (model, tokens, finish reason) → the same Tempo/Grafana stack | OTel GenAI |
| **Safety** | Guardrails: input/output filtering, PII redaction, **prompt-injection** defenses, least-privilege tools for agents | গার্ডরেইল |
| **Provider risk** | Pin model versions, handle deprecations, rate limits, multi-provider fallback | মডেল ভার্সন পিন |

## 🛠️ 3. AI in DevOps Work | DevOps কাজে AI

| Use | Example | Watch out |
|-----|---------|-----------|
| Coding assistants | Write Terraform/K8s YAML, Dockerfiles, tests | Verify against docs: APIs change (you saw versioned APIs all course!) |
| AI code review | PR summaries, bug hints, security suggestions | Supplements, not replaces, human review & scanners |
| Incident support | Summarize alerts/logs, draft timelines & postmortems | Never paste secrets/customer data into unapproved tools |
| **AIOps** | Anomaly detection, alert correlation, noise reduction | Black-box alerts erode trust: keep explainable rules for paging |
| **Agents** in CI/CD/terminals | Run commands, open PRs, fix failing builds | **Least privilege**, sandboxing, human approval for prod, audit logs |

**Team AI-usage checklist | টিমের AI-ব্যবহার চেকলিস্ট:**
- [ ] Approved tools list; data classification (what may be shared) | অনুমোদিত টুল ও ডেটা শ্রেণি
- [ ] No secrets/credentials/customer data in prompts; pre-commit + secret scanning still apply | প্রম্পটে সিক্রেট নয়
- [ ] AI-generated code goes through the **same** PR review, tests and scanners | একই রিভিউ ও টেস্ট
- [ ] Watch for **hallucinated packages** (typosquatting risk): verify every new dependency exists and is reputable | কাল্পনিক প্যাকেজ সাবধান
- [ ] Agents get scoped tokens, can't touch prod without approval, and every action is logged | এজেন্টের সীমিত অধিকার
- [ ] Untrusted content (issues, web pages, logs) can carry **prompt injection**: don't let it trigger privileged actions | প্রম্পট ইনজেকশন

---

## ✅ Exercises | অনুশীলন

1. Write `evaluate.py` that compares the latest registered version with the one aliased `champion` and sets the alias only if accuracy improves. | evaluate.py লিখুন।
2. Deploy the MLflow model image to kind with your golden-path script (Day 116) and add a `/metrics`-based ServiceMonitor (or a sidecar exporter). | kind-এ মডেল ডিপ্লয়।
3. Simulate **drift**: send iris inputs scaled ×1.5 and compute how the prediction distribution changes compared with training. Which alert would you write? | ড্রিফট সিমুলেশন।
4. Draft your team's one-page **AI usage policy** from the checklist above. | AI নীতি লিখুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How is MLOps different from DevOps? | পার্থক্য?
2. What is a model registry and why do you need one? | মডেল রেজিস্ট্রি কী?
3. What is data/model drift and how do you detect it? | ড্রিফট কী?
4. How would you deploy a new model version safely? | নিরাপদে নতুন মডেল?
5. What operational risks come with LLM features, and how do you monitor them? | LLM ফিচারের ঝুঁকি?
6. How do you use AI tools in your DevOps work without creating security risks? | AI নিরাপদে ব্যবহার?

## 📚 Resources | রিসোর্স

- [MLflow docs](https://mlflow.org/docs/latest/)
- [Google: MLOps continuous delivery and automation pipelines](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)
- [KServe](https://kserve.github.io/website/) · [DVC](https://dvc.org/) · [Evidently](https://www.evidentlyai.com/)
- [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/)

---

[⬅️ Day 116](day-116-platform-engineering.md) | [🏠 Home](../README.md) | [Day 118 ➡️](day-118-capstone-part1.md)
