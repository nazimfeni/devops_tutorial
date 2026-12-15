# Day 048: Jenkins Agents, Shared Libraries & JCasC | দিন ৪৮: Jenkins এজেন্ট, শেয়ার্ড লাইব্রেরি ও JCasC

> 🟠 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 047](day-047-jenkins-pipelines.md) | [🏠 Home](../README.md) | [Day 049 ➡️](day-049-gitlab-ci.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Add permanent agents (SSH) and use labels | স্থায়ী এজেন্ট (SSH) ও লেবেল
- Understand ephemeral agents (Docker / Kubernetes) | অস্থায়ী এজেন্ট বোঝা
- Write a Shared Library to reuse pipeline code across repos | শেয়ার্ড লাইব্রেরি দিয়ে পাইপলাইন কোড পুনঃব্যবহার
- Configure Jenkins as code with JCasC | JCasC দিয়ে কোড হিসেবে Jenkins কনফিগার

---

## 🖥️ 1. Agent Types | এজেন্টের ধরন

```mermaid
flowchart TB
    C["🧠 Controller<br/>(0 executors)"]
    C -- "SSH (controller → agent)" --> S["🖥️ Permanent SSH agent<br/>label: linux docker"]
    C -- "JNLP/WebSocket (agent → controller :50000)" --> I["🖥️ Inbound agent<br/>(behind firewall)"]
    C -- "create per build" --> K["☸️ Kubernetes pod agent<br/>destroyed after build"]
    C -- "create per build" --> D["🐳 Docker cloud agent"]
```

| Type | How it connects (EN) | কীভাবে যুক্ত হয় (বাংলা) | Pros / Cons |
|------|----------------------|---------------------------|-------------|
| **SSH agent** | Controller SSHes into the agent | কন্ট্রোলার SSH করে | Simple / always running |
| **Inbound (JNLP)** | Agent connects out to the controller | এজেন্ট নিজে সংযোগ করে | Works behind NAT/firewalls |
| **Docker cloud** | Plugin starts a container per build | প্রতি বিল্ডে কন্টেইনার | Clean / needs Docker host |
| **Kubernetes** ⭐ | Plugin starts a **pod** per build | প্রতি বিল্ডে পড | Clean, scalable, most modern |

**English:** **Labels** route builds to the right agents: `agent { label 'linux && docker' }`. A Windows build goes to `label 'windows'`.
**বাংলা:** **লেবেল** দিয়ে সঠিক এজেন্টে বিল্ড পাঠানো হয়: `agent { label 'linux && docker' }`।

---

## 🛠️ Hands-on Lab 1: Add an SSH Agent | হাতে-কলমে ১: SSH এজেন্ট যোগ

```bash
cd ~/jenkins-lab
ssh-keygen -t ed25519 -f agent_key -N "" -C jenkins-agent
```

Add to `compose.yaml` | যোগ করুন:
```yaml
  agent1:
    image: jenkins/ssh-agent:jdk21
    container_name: agent1
    environment:
      JENKINS_AGENT_SSH_PUBKEY: "${AGENT_PUBKEY}"
    restart: unless-stopped
```

```bash
echo "AGENT_PUBKEY=$(cat agent_key.pub)" >> .env
docker compose up -d
```

**In Jenkins | Jenkins-এ:**
1. **Credentials → Add** → *SSH Username with private key*, ID `agent-ssh`, username `jenkins`, paste `agent_key` (private).
2. **Manage Jenkins → Nodes → New Node** → `agent1`, Permanent Agent:
   - Remote root directory: `/home/jenkins/agent`
   - Labels: `linux python`
   - Launch method: **via SSH**, Host `agent1`, credentials `agent-ssh`, Host Key Verification: *Non verifying* (lab only!)
3. **Built-In Node → Configure → Number of executors: 0** ✅

```groovy
// Test pipeline | পরীক্ষামূলক পাইপলাইন
pipeline {
    agent { label 'linux' }
    stages { stage('Where am I?') { steps { sh 'hostname; whoami; java -version' } } }
}
```

> The `jenkins/ssh-agent` image has no Docker. For Docker builds, use agents with Docker or, better, Kubernetes pods with Kaniko/BuildKit.
> এই ইমেজে Docker নেই; Docker বিল্ডের জন্য আলাদা এজেন্ট ব্যবহার করুন।

## ☸️ 2. Kubernetes Pod Agents (preview) | Kubernetes পড এজেন্ট (ঝলক)

```groovy
pipeline {
    agent {
        kubernetes {
            yaml '''
              apiVersion: v1
              kind: Pod
              spec:
                containers:
                - name: python
                  image: python:3.12-slim
                  command: ["sleep"]
                  args: ["infinity"]
            '''
        }
    }
    stages {
        stage('Test') { steps { container('python') { sh 'python -V' } } }
    }
}
```

**English:** Each build gets a fresh pod, and it's deleted afterwards. That means no leftover state, and you scale out with the cluster. You'll have a cluster in Month 5.
**বাংলা:** প্রতিটি বিল্ড নতুন পড পায় এবং শেষে মুছে যায় — কোনো অবশিষ্ট স্টেট থাকে না। মাস ৫-এ ক্লাস্টার পাবেন।

## 📚 3. Shared Libraries | শেয়ার্ড লাইব্রেরি

**English:** 50 repos with nearly identical 150-line Jenkinsfiles is a maintenance nightmare. A **Shared Library** is a Git repo of Groovy code that pipelines import. The Jenkins equivalent of GitHub's reusable workflows (Day 045).
**বাংলা:** ৫০টি রিপোতে প্রায় একই ১৫০ লাইনের Jenkinsfile রক্ষণাবেক্ষণ দুঃস্বপ্ন। **শেয়ার্ড লাইব্রেরি** হলো Groovy কোডের একটি Git রিপো যা পাইপলাইনগুলো ইমপোর্ট করে — GitHub-এর রিইউজেবল ওয়ার্কফ্লোর Jenkins সংস্করণ।

```text
jenkins-shared-lib/
├── vars/                       # global steps, callable by file name | ফাইলের নামে কলযোগ্য
│   ├── dockerBuildPush.groovy
│   └── pythonPipeline.groovy
├── src/org/acme/Utils.groovy   # classes (optional) | ক্লাস (ঐচ্ছিক)
└── resources/                  # non-Groovy files (templates) | টেমপ্লেট
```

## 🛠️ Hands-on Lab 2: Build a Shared Library | হাতে-কলমে ২: শেয়ার্ড লাইব্রেরি

Create a new GitHub repo **`jenkins-shared-lib`** | নতুন রিপো তৈরি করুন:

`vars/dockerBuildPush.groovy`
```groovy
// Usage: dockerBuildPush(image: 'ghcr.io/me/notes-api', context: './api', tag: 'sha-abc', push: true)
def call(Map cfg) {
    String ref = "${cfg.image}:${cfg.tag}"
    sh "docker build -t ${ref} ${cfg.context ?: '.'}"
    if (cfg.push) {
        withCredentials([usernamePassword(credentialsId: cfg.credentialsId ?: 'ghcr',
                         usernameVariable: 'U', passwordVariable: 'P')]) {
            sh 'echo "$P" | docker login ghcr.io -u "$U" --password-stdin'
            sh "docker push ${ref}"
        }
    }
    return ref
}
```

`vars/pythonPipeline.groovy`: a whole standard pipeline | পুরো স্ট্যান্ডার্ড পাইপলাইন
```groovy
def call(Map cfg = [:]) {
    String owner = cfg.owner ?: error('owner is required')
    List services = cfg.services ?: ['api']
    pipeline {
        agent any
        options { timestamps(); timeout(time: 30, unit: 'MINUTES') }
        stages {
            stage('Lint & Unit') {
                agent { docker { image 'python:3.12-slim'; reuseNode true } }
                environment { SKIP_DB_INIT = '1'; HOME = "${env.WORKSPACE}" }
                steps {
                    sh '''
                      cd api
                      pip install -q --user ruff pytest -r requirements.txt
                      python -m ruff check .
                      python -m pytest tests/test_unit.py
                    '''
                }
            }
            stage('Build & Push') {
                steps {
                    script {
                        String tag = "sha-${env.GIT_COMMIT.take(7)}"
                        boolean push = env.BRANCH_NAME == 'main' || env.TAG_NAME
                        services.each { svc ->
                            dockerBuildPush(image: "ghcr.io/${owner}/notes-${svc}", context: "./${svc}", tag: tag, push: push)
                        }
                    }
                }
            }
        }
        post { cleanup { cleanWs() } }
    }
}
```

**Register it | নিবন্ধন:** *Manage Jenkins → System → Global Trusted Pipeline Libraries → Add* → Name `acme-lib`, default version `main`, Retrieval: Modern SCM → GitHub → `jenkins-shared-lib` repo.

**Now the notes-stack `Jenkinsfile` can be 2 lines | এখন Jenkinsfile মাত্র ২ লাইন:**
```groovy
@Library('acme-lib@main') _
pythonPipeline(owner: 'your-github-user', services: ['api', 'web'])
```

> 🏷️ Pin the library version in production (`@Library('acme-lib@v1.2')`) so a library change can't silently break every pipeline.
> প্রোডাকশনে লাইব্রেরির ভার্সন পিন করুন।

## ⚙️ 4. Jenkins Configuration as Code (JCasC) | কোড হিসেবে Jenkins কনফিগারেশন

**English:** Clicking through "Manage Jenkins" is not reproducible. The **JCasC** plugin reads a YAML file at startup that defines security, credentials (from env/secrets), agents, libraries and tools. Combined with the plugin list in the Dockerfile, your whole Jenkins becomes **rebuildable from Git**.
**বাংলা:** "Manage Jenkins"-এ ক্লিক করা পুনরুৎপাদনযোগ্য নয়। **JCasC** প্লাগইন স্টার্টআপে একটি YAML পড়ে — সিকিউরিটি, ক্রেডেনশিয়াল, এজেন্ট, লাইব্রেরি সব। Dockerfile-এর প্লাগইন তালিকার সাথে মিলিয়ে পুরো Jenkins **Git থেকে আবার তৈরি করা যায়**।

`casc.yaml`
```yaml
jenkins:
  systemMessage: "Configured by JCasC 🤖 — do not edit in the UI"
  numExecutors: 0
  securityRealm:
    local:
      allowsSignup: false
      users:
        - id: admin
          password: ${ADMIN_PASSWORD}        # from env, not Git | env থেকে
  authorizationStrategy: loggedInUsersCanDoAnything
unclassified:
  globalLibraries:
    libraries:
      - name: acme-lib
        defaultVersion: main
        retriever:
          modernSCM:
            scm:
              git:
                remote: https://github.com/your-github-user/jenkins-shared-lib.git
credentials:
  system:
    domainCredentials:
      - credentials:
          - usernamePassword:
              id: ghcr
              username: your-github-user
              password: ${GHCR_TOKEN}
```

```dockerfile
# Dockerfile additions | Dockerfile-এ যোগ
RUN jenkins-plugin-cli --plugins configuration-as-code
ENV CASC_JENKINS_CONFIG=/var/jenkins_home/casc.yaml \
    JAVA_OPTS=-Djenkins.install.runSetupWizard=false
COPY casc.yaml /var/jenkins_home/casc.yaml
```

---

## ✅ Exercises | অনুশীলন

1. Add a second SSH agent with label `docker` and route only the Build stage to it. | দ্বিতীয় এজেন্ট যোগ করে Build স্টেজ সেখানে পাঠান।
2. Add a `notifySlack(status)` step to the shared library and call it from `post`. | লাইব্রেরিতে নোটিফিকেশন স্টেপ যোগ করুন।
3. Rebuild your Jenkins from scratch with `docker compose down -v && docker compose up -d --build` using JCasC. Is everything back? | JCasC দিয়ে নতুন করে তৈরি করুন — সব ফিরে এসেছে?
4. Write a unit test for a shared library function using [JenkinsPipelineUnit](https://github.com/jenkinsci/JenkinsPipelineUnit) (advanced). | শেয়ার্ড লাইব্রেরির টেস্ট (অ্যাডভান্সড)।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How do Jenkins agents connect to the controller? SSH vs inbound? | এজেন্ট কীভাবে যুক্ত হয়?
2. Why use ephemeral (Kubernetes) agents? | কেন অস্থায়ী এজেন্ট?
3. What is a Jenkins Shared Library? Show its structure. | শেয়ার্ড লাইব্রেরি কী? কাঠামো দেখান।
4. How do you make Jenkins configuration reproducible? | Jenkins কনফিগারেশন কীভাবে পুনরুৎপাদনযোগ্য করবেন?
5. How do you scale Jenkins for 500 builds per day? | দিনে ৫০০ বিল্ডের জন্য কীভাবে স্কেল করবেন?

## 📚 Resources | রিসোর্স

- [Managing nodes](https://www.jenkins.io/doc/book/managing/nodes/)
- [Extending with Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/)
- [Jenkins Configuration as Code](https://www.jenkins.io/projects/jcasc/)
- [Kubernetes plugin](https://plugins.jenkins.io/kubernetes/)

---

[⬅️ Day 047](day-047-jenkins-pipelines.md) | [🏠 Home](../README.md) | [Day 049 ➡️](day-049-gitlab-ci.md)
