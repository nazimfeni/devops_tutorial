# Day 047: Jenkins Pipelines (Jenkinsfile) | দিন ৪৭: Jenkins পাইপলাইন (Jenkinsfile)

> 🟠 **Level:** Intermediate → Advanced | **Time:** ~3 hours | **লেভেল:** মধ্যম → অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 046](day-046-jenkins-intro.md) | [🏠 Home](../README.md) | [Day 048 ➡️](day-048-jenkins-agents-shared-libraries.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Write a declarative `Jenkinsfile` stored in the repo | রিপোতে থাকা ডিক্লারেটিভ `Jenkinsfile` লেখা
- Use Docker agents, `parallel`, `when`, `environment`, `post` and `input` | গুরুত্বপূর্ণ নির্দেশনা
- Publish test reports and push images with credentials | টেস্ট রিপোর্ট ও ক্রেডেনশিয়ালসহ ইমেজ push
- Set up a Multibranch Pipeline with GitHub webhooks | মাল্টিব্রাঞ্চ পাইপলাইন ও webhook

---

## 📜 1. Declarative vs Scripted | ডিক্লারেটিভ বনাম স্ক্রিপ্টেড

| | **Declarative** ⭐ | **Scripted** |
|--|-------------------|--------------|
| Syntax | Structured `pipeline { stages { … } }` | Free-form Groovy `node { … }` |
| Learning curve | Easy, validated | Harder, very flexible |
| Recommended | ✅ Default choice | For complex logic (or inside `script { }`) |
| বাংলা | কাঠামোবদ্ধ, সহজ — ডিফল্ট পছন্দ | মুক্ত Groovy, জটিল লজিকের জন্য |

## 🧩 2. Declarative Building Blocks | ডিক্লারেটিভ উপাদান

```groovy
pipeline {
    agent { … }            // where to run | কোথায় চলবে
    options { … }          // timeout, timestamps, keep N builds
    environment { … }      // env vars & credentials | env ও ক্রেডেনশিয়াল
    parameters { … }       // build inputs | বিল্ড ইনপুট
    triggers { … }         // cron, pollSCM
    stages {
        stage('Name') {
            agent { … }    // per-stage agent | স্টেজভিত্তিক এজেন্ট
            when { … }     // condition | শর্ত
            steps { … }
            post { … }
        }
    }
    post { always / success / failure / cleanup { … } }
}
```

```mermaid
flowchart LR
    C["Checkout"] --> L["Lint"]
    C --> U["Unit tests"]
    C --> I["Integration<br/>(postgres + redis)"]
    L & U & I --> B["Build images"]
    B --> S["Trivy scan"]
    S --> P{"branch main<br/>or tag?"}
    P -- yes --> PU["Push to GHCR"]
    PU --> T{"tag v*?"}
    T -- yes --> A["⏸️ input: Deploy prod?"] --> D["🚀 Deploy"]
```

---

## 🛠️ Hands-on Lab: Jenkinsfile for notes-stack | হাতে-কলমে: notes-stack-এর Jenkinsfile

Create `Jenkinsfile` in the repo root | রিপোর রুটে তৈরি করুন:

```groovy
pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
        disableConcurrentBuilds()
    }

    environment {
        REGISTRY   = 'ghcr.io'
        OWNER      = 'your-github-user'                 // 👈 change | পরিবর্তন করুন
        SHORT_SHA  = "${env.GIT_COMMIT?.take(7) ?: 'local'}"
        COMPOSE_PROJECT_NAME = "notes-ci-${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checks') {
            parallel {
                stage('Lint') {
                    agent { docker { image 'python:3.12-slim'; reuseNode true } }
                    steps {
                        sh 'pip install --quiet ruff && cd api && ruff check . && ruff format --check .'
                    }
                }
                stage('Unit tests') {
                    agent { docker { image 'python:3.12-slim'; reuseNode true } }
                    environment { SKIP_DB_INIT = '1'; HOME = "${env.WORKSPACE}" }
                    steps {
                        sh '''
                          cd api
                          pip install --quiet --user -r requirements.txt pytest
                          python -m pytest tests/test_unit.py --junitxml=unit.xml
                        '''
                    }
                    post { always { junit 'api/unit.xml' } }
                }
                stage('Hadolint') {
                    steps {
                        sh 'docker run --rm -i hadolint/hadolint < api/Dockerfile'
                    }
                }
            }
        }

        stage('Start test services') {
            steps {
                sh 'docker compose -f compose.test.yaml up -d --wait'   // Postgres :55432, Redis :56379
            }
        }

        stage('Integration tests') {
            // --network host lets the test container reach the published ports
            // --network host দিয়ে টেস্ট কন্টেইনার publish করা পোর্টে পৌঁছায়
            agent { docker { image 'python:3.12-slim'; args '--network host'; reuseNode true } }
            environment {
                DATABASE_URL = 'postgresql://test:test@localhost:55432/test'
                REDIS_URL    = 'redis://localhost:56379/0'
                HOME         = "${env.WORKSPACE}"
            }
            steps {
                sh '''
                  cd api
                  pip install --quiet --user -r requirements.txt pytest
                  python -m pytest tests/test_integration.py --junitxml=int.xml
                '''
            }
            post { always { junit 'api/int.xml' } }
        }

        stage('Build images') {
            steps {
                sh '''
                  for svc in api web; do
                    docker build --build-arg GIT_SHA=$GIT_COMMIT \
                      -t $REGISTRY/$OWNER/notes-$svc:sha-$SHORT_SHA ./$svc
                  done
                '''
            }
        }

        stage('Scan') {
            steps {
                sh '''
                  docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest \
                    image --severity CRITICAL --ignore-unfixed --exit-code 1 $REGISTRY/$OWNER/notes-api:sha-$SHORT_SHA
                '''
            }
        }

        stage('Push') {
            when { anyOf { branch 'main'; buildingTag() } }
            steps {
                withCredentials([usernamePassword(credentialsId: 'ghcr',
                                 usernameVariable: 'REG_USER', passwordVariable: 'REG_TOKEN')]) {
                    sh '''
                      echo "$REG_TOKEN" | docker login $REGISTRY -u "$REG_USER" --password-stdin
                      for svc in api web; do
                        docker push $REGISTRY/$OWNER/notes-$svc:sha-$SHORT_SHA
                        if [ -n "$TAG_NAME" ]; then
                          docker tag  $REGISTRY/$OWNER/notes-$svc:sha-$SHORT_SHA $REGISTRY/$OWNER/notes-$svc:$TAG_NAME
                          docker push $REGISTRY/$OWNER/notes-$svc:$TAG_NAME
                        fi
                      done
                    '''
                }
            }
            post { always { sh 'docker logout $REGISTRY || true' } }
        }

        stage('Deploy production') {
            when { buildingTag() }
            steps {
                timeout(time: 1, unit: 'HOURS') {
                    input message: "Deploy ${env.TAG_NAME} to production? | প্রোডাকশনে ডিপ্লয় করবেন?",
                          ok: 'Deploy 🚀', submitter: 'admin'
                }
                echo "Deploying ${env.TAG_NAME}… (real deploy with Ansible on Day 060)"
            }
        }
    }

    post {
        success { echo "✅ ${env.JOB_NAME} #${env.BUILD_NUMBER} passed" }
        failure { echo "❌ Failed: ${env.BUILD_URL}" }
        cleanup {
            sh 'docker compose -f compose.test.yaml down -v || true'   // always remove test services | টেস্ট সার্ভিস মুছুন
            cleanWs()
        }
    }
}
```

> 💡 `agent { docker { image '…' } }` runs that stage **inside** a container, so you don't need to install Python on the agent. `reuseNode true` keeps the same workspace.
> ডকার এজেন্ট স্টেজটিকে কন্টেইনারের **ভেতরে** চালায় — এজেন্টে Python ইনস্টলের দরকার নেই।
>
> ⚠️ **Why not `docker run -v $PWD:/app` in an `sh` step?** Our Jenkins runs **inside a container** and talks to the **host's** Docker daemon. `$PWD` (`/var/jenkins_home/workspace/...`) exists in the Jenkins container, **not on the host**, so the mount would be empty. The Docker Pipeline plugin detects this and shares the workspace correctly (`--volumes-from`), which is why we use `agent { docker … }`.
> Jenkins কন্টেইনারের ভেতরে চলে এবং হোস্টের Docker ব্যবহার করে — `$PWD` হোস্টে নেই, তাই মাউন্ট খালি হতো। Docker Pipeline প্লাগইন এটা ঠিকভাবে সামলায়।

```bash
git add Jenkinsfile && git commit -m "ci: add Jenkinsfile" && git push
```

## 🌿 3. Multibranch Pipeline | মাল্টিব্রাঞ্চ পাইপলাইন

**English:** A **Multibranch Pipeline** scans your repo and automatically creates a job for **every branch, PR and tag** that contains a `Jenkinsfile`.
**বাংলা:** **মাল্টিব্রাঞ্চ পাইপলাইন** রিপো স্ক্যান করে `Jenkinsfile` থাকা **প্রতিটি ব্রাঞ্চ, PR ও ট্যাগের** জন্য স্বয়ংক্রিয়ভাবে জব তৈরি করে।

1. **New Item** → `notes-stack` → **Multibranch Pipeline**
2. **Branch Sources → GitHub** → repo URL (add a GitHub token credential for private repos / API rate limits)
3. **Behaviours:** Discover branches, Discover PRs, ➕ **Discover tags**
4. **Scan Multibranch Pipeline Triggers:** periodically (1 min), for labs without webhooks
5. Save → Jenkins finds `main` and runs it

```mermaid
flowchart LR
    R["🐙 GitHub repo"] --> MB["Jenkins Multibranch: notes-stack"]
    MB --> J1["job: main"]
    MB --> J2["job: PR-12"]
    MB --> J3["job: feature/tags"]
    MB --> J4["job: v1.3.0 (tag)"]
```

### Webhooks: instant builds | ওয়েবহুক: তাৎক্ষণিক বিল্ড

**English:** Polling is slow and wasteful. A **webhook** makes GitHub call Jenkins on every push: **Repo → Settings → Webhooks → Add** → URL `https://<jenkins>/github-webhook/`, content type `application/json`. A local Jenkins isn't reachable from GitHub, so use a tunnel (e.g. `ngrok http 8080`, `cloudflared`) for testing.
**বাংলা:** পোলিং ধীর ও অপচয়। **ওয়েবহুক** দিয়ে প্রতিটি push-এ GitHub Jenkins-কে কল করে। লোকাল Jenkins-এ GitHub পৌঁছাতে পারে না — পরীক্ষার জন্য টানেল ব্যবহার করুন।

> Tags are not built automatically by default. Click **Build** on the tag job, or add a "build strategy" plugin.
> ডিফল্টে ট্যাগ স্বয়ংক্রিয়ভাবে বিল্ড হয় না — ট্যাগ জবে ম্যানুয়ালি Build দিন।

## 🔣 4. Useful Snippets | দরকারি স্নিপেট

```groovy
parameters {
    choice(name: 'ENV', choices: ['staging', 'production'])
    booleanParam(name: 'SKIP_TESTS', defaultValue: false)
}
when { expression { return !params.SKIP_TESTS } }

// Retry flaky network steps | অনিয়মিত ব্যর্থতায় পুনরায় চেষ্টা
retry(3) { sh 'curl -fsS https://example.com/health' }

// Groovy logic inside declarative | ডিক্লারেটিভের ভেতরে Groovy
script {
    def version = sh(script: "git describe --tags --always", returnStdout: true).trim()
    currentBuild.displayName = "#${env.BUILD_NUMBER} ${version}"
}

// Save files | ফাইল সংরক্ষণ
archiveArtifacts artifacts: 'api/*.xml', fingerprint: true
```

**Tip:** use **Pipeline Syntax** (link on any pipeline job page) to generate snippets, and the **Replay** button to test Jenkinsfile edits without committing.
**টিপ:** **Pipeline Syntax** দিয়ে স্নিপেট তৈরি করুন; **Replay** দিয়ে কমিট ছাড়াই পরিবর্তন পরীক্ষা করুন।

---

## ✅ Exercises | অনুশীলন

1. Add a `parameters` block with `SKIP_SCAN` and skip the Scan stage when it's true. | স্ক্যান বাদ দেওয়ার প্যারামিটার যোগ করুন।
2. Make the Push stage also tag `main` builds as `:main`. | `:main` ট্যাগ যোগ করুন।
3. Open a PR and confirm Jenkins builds `PR-N` but **doesn't** push. | PR বিল্ড হয় কিন্তু push হয় না নিশ্চিত করুন।
4. Compare this Jenkinsfile with your GitHub Actions workflows. List 3 things that are easier in each. | তুলনা করুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Declarative vs scripted pipeline? | পার্থক্য কী?
2. What is a Multibranch Pipeline? | মাল্টিব্রাঞ্চ পাইপলাইন কী?
3. How do you use credentials safely in a Jenkinsfile? | Jenkinsfile-এ ক্রেডেনশিয়াল কীভাবে নিরাপদে ব্যবহার করবেন?
4. How do you add a manual approval step? | ম্যানুয়াল অনুমোদন কীভাবে যোগ করবেন?
5. Webhook vs polling? | ওয়েবহুক বনাম পোলিং?

## 📚 Resources | রিসোর্স

- [Pipeline syntax reference](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Using Docker with Pipeline](https://www.jenkins.io/doc/book/pipeline/docker/)
- [Multibranch Pipelines](https://www.jenkins.io/doc/book/pipeline/multibranch/)

---

[⬅️ Day 046](day-046-jenkins-intro.md) | [🏠 Home](../README.md) | [Day 048 ➡️](day-048-jenkins-agents-shared-libraries.md)
