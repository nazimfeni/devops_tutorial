# Day 046: Jenkins Introduction & Setup | দিন ৪৬: Jenkins পরিচিতি ও সেটআপ

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 045](day-045-reusable-workflows-oidc.md) | [🏠 Home](../README.md) | [Day 047 ➡️](day-047-jenkins-pipelines.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand Jenkins architecture: controller, agents, executors, plugins | Jenkins আর্কিটেকচার
- Run Jenkins in Docker with the Docker CLI available to jobs | Docker-এ Jenkins চালানো
- Create freestyle and pipeline jobs, manage credentials and plugins | জব, ক্রেডেনশিয়াল ও প্লাগইন
- Apply basic Jenkins security | Jenkins-এর মৌলিক নিরাপত্তা

---

## 📖 1. Why Learn Jenkins? | কেন Jenkins শিখবেন?

**English:** Jenkins is the oldest and most widely deployed open-source automation server. Banks, telecoms and large enterprises, including many in Bangladesh and India, run it because it is **self-hosted** (code and secrets stay inside their network) and extremely **flexible** (1,800+ plugins). Many DevOps job posts list Jenkins. Even if your next company uses GitHub Actions, you'll probably meet a Jenkins server someday.

**বাংলা:** Jenkins সবচেয়ে পুরনো ও সবচেয়ে বেশি ব্যবহৃত ওপেন-সোর্স অটোমেশন সার্ভার। ব্যাংক, টেলিকম ও বড় প্রতিষ্ঠান (বাংলাদেশ ও ভারতের অনেকগুলোসহ) এটি চালায় কারণ এটি **সেলফ-হোস্টেড** (কোড ও সিক্রেট নিজেদের নেটওয়ার্কে থাকে) এবং অত্যন্ত **নমনীয়** (১৮০০+ প্লাগইন)। অনেক DevOps চাকরির বিজ্ঞাপনে Jenkins থাকে।

## 🏗️ 2. Architecture | আর্কিটেকচার

```mermaid
flowchart LR
    U["👤 Users (web UI :8080)"] --> C
    GH["🐙 GitHub webhook"] --> C
    subgraph C["🧠 Jenkins Controller"]
        Q["Build queue"]
        P["Plugins"]
        CR["🔐 Credentials store"]
        H["JENKINS_HOME<br/>(jobs, config, history)"]
    end
    C -- "schedule builds" --> A1["🖥️ Agent: linux-docker<br/>2 executors"]
    C --> A2["🖥️ Agent: windows"]
    C --> A3["☸️ Ephemeral K8s pod agents"]
```

| Term | Meaning (EN) | অর্থ (বাংলা) |
|------|--------------|--------------|
| **Controller** | Main server: UI, scheduling, config (formerly "master") | মূল সার্ভার |
| **Agent / node** | Machine that runs builds (formerly "slave") | বিল্ড চালানোর মেশিন |
| **Executor** | A build slot on a node (2 executors = 2 parallel builds) | একটি নোডে বিল্ডের স্লট |
| **Job / Project** | Configured task (freestyle, pipeline, multibranch) | কনফিগার করা কাজ |
| **Build** | One run of a job (#1, #2 …) | জবের একটি রান |
| **Plugin** | Extension (Git, Docker, Kubernetes, Slack…) | এক্সটেনশন |
| **Workspace** | Folder on the agent where a build runs | বিল্ডের ফোল্ডার |

> ⚠️ **Best practice:** set the controller's executors to **0**. Builds run only on agents, so a malicious or heavy build can't harm the controller (Day 048).
> কন্ট্রোলারে এক্সিকিউটর **০** রাখুন — বিল্ড শুধু এজেন্টে চলবে।

---

## 🛠️ Hands-on Lab 1: Run Jenkins in Docker | হাতে-কলমে ১: Docker-এ Jenkins

```bash
mkdir -p ~/jenkins-lab && cd ~/jenkins-lab
```

`Dockerfile`: Jenkins LTS + Docker CLI + plugins | Jenkins + Docker CLI + প্লাগইন:
```dockerfile
FROM jenkins/jenkins:lts-jdk21

USER root
# Docker CLI & buildx copied from official images (no daemon inside) | শুধু CLI, ডেমন নয়
COPY --from=docker:27-cli /usr/local/bin/docker /usr/local/bin/docker
COPY --from=docker/buildx-bin /buildx /usr/libexec/docker/cli-plugins/docker-buildx
COPY --from=docker/compose-bin /docker-compose /usr/libexec/docker/cli-plugins/docker-compose
USER jenkins

# Pre-install plugins | প্লাগইন আগে থেকে ইনস্টল
RUN jenkins-plugin-cli --plugins \
    workflow-aggregator git github-branch-source docker-workflow \
    credentials-binding junit pipeline-stage-view timestamper ws-cleanup
```

`compose.yaml`
```yaml
services:
  jenkins:
    build: .
    container_name: jenkins
    ports:
      - "8080:8080"      # web UI
      - "50000:50000"    # inbound agents | এজেন্ট কানেকশন
    volumes:
      - jenkins_home:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock   # ⚠️ see security note | নিরাপত্তা নোট দেখুন
    group_add:
      - "${DOCKER_GID}"  # let 'jenkins' user use the socket | jenkins ইউজারকে socket অনুমতি
    restart: unless-stopped
volumes:
  jenkins_home:
```

```bash
echo "DOCKER_GID=$(stat -c %g /var/run/docker.sock)" > .env
docker compose up -d --build
docker compose logs -f jenkins     # wait for "Jenkins is fully up and running"
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
docker exec jenkins docker ps      # ✅ Jenkins can use Docker
```

**English:** Open **http://localhost:8080**, paste the initial password, choose **"Install suggested plugins"**, and create an admin user.
**বাংলা:** **http://localhost:8080** খুলুন, প্রাথমিক পাসওয়ার্ড দিন, **"Install suggested plugins"** বেছে নিন, অ্যাডমিন ইউজার তৈরি করুন।

> 🔐 **Security note | নিরাপত্তা নোট:** mounting `docker.sock` gives Jenkins (and every job!) root-equivalent access to the host (Day 036). It's fine for a **local lab**. In production, use dedicated agents, rootless builders (BuildKit, Kaniko, Buildah) or Kubernetes pod agents (Day 048).
> `docker.sock` মাউন্ট করলে Jenkins ও প্রতিটি জব হোস্টে root-সমান অ্যাক্সেস পায় — শুধু লোকাল ল্যাবে ঠিক আছে।

## 🛠️ Hands-on Lab 2: Freestyle Job (the old way) | হাতে-কলমে ২: ফ্রিস্টাইল জব

1. **New Item** → name `hello-freestyle` → **Freestyle project**
2. **Build Steps → Execute shell**:
   ```bash
   echo "Build #$BUILD_NUMBER on $NODE_NAME"
   echo "Workspace: $WORKSPACE"
   docker run --rm alpine echo "Hello from a container launched by Jenkins 🐳"
   ```
3. **Save → Build Now** → click the build → **Console Output**

**English:** Freestyle jobs are configured by clicking in the UI. Their config isn't in Git, can't be reviewed and is hard to reproduce. **Avoid them for real projects. Use Pipelines (Day 047).**
**বাংলা:** ফ্রিস্টাইল জব UI-তে ক্লিক করে কনফিগার হয় — Git-এ থাকে না, রিভিউ হয় না, পুনরুৎপাদন কঠিন। **আসল প্রজেক্টে এড়িয়ে চলুন — Pipeline ব্যবহার করুন (Day 047)।**

## 🛠️ Hands-on Lab 3: First Pipeline Job | হাতে-কলমে ৩: প্রথম পাইপলাইন জব

**New Item** → `hello-pipeline` → **Pipeline** → paste into *Pipeline script* | পেস্ট করুন:

```groovy
pipeline {
    agent any
    options { timestamps() }
    stages {
        stage('Hello') {
            steps { echo "Hello, Jenkins Pipeline! | হ্যালো, Jenkins পাইপলাইন!" }
        }
        stage('Info') {
            steps {
                sh 'uname -a && docker --version'
            }
        }
        stage('Parallel work') {
            parallel {
                stage('A') { steps { sh 'sleep 3; echo A done' } }
                stage('B') { steps { sh 'sleep 3; echo B done' } }
            }
        }
    }
    post {
        success { echo '✅ Success' }
        failure { echo '❌ Failed' }
    }
}
```

**Build Now** → look at the **Stage View** (stages as boxes with timings). | স্টেজ ভিউ দেখুন।

## 🔐 3. Credentials | ক্রেডেনশিয়াল

**English:** Never put passwords in jobs. Store them in **Manage Jenkins → Credentials → System → Global → Add Credentials**. Jenkins encrypts them on disk and **masks** them in logs.
**বাংলা:** জবে কখনো পাসওয়ার্ড লিখবেন না — **Manage Jenkins → Credentials**-এ রাখুন। Jenkins ডিস্কে এনক্রিপ্ট করে ও লগে **লুকিয়ে** রাখে।

| Kind | Example use |
|------|-------------|
| **Username with password** | Registry login (GHCR user + token) |
| **Secret text** | API token, Slack webhook |
| **SSH Username with private key** | Git over SSH, deploy to servers |
| **Secret file** | kubeconfig, `.env` |

**Add now (for Day 047) | এখনই যোগ করুন:** *Username with password*, ID **`ghcr`**, username = your GitHub user, password = a GitHub token with `write:packages`.

## 🛡️ 4. Jenkins Security Basics | মৌলিক নিরাপত্তা

- ✅ Keep Jenkins **and plugins** updated; most CVEs are in plugins | আপডেট রাখুন
- ✅ Enable authentication + **matrix/role-based authorization** | অথরাইজেশন
- ✅ Controller executors = 0; builds on agents | কন্ট্রোলারে বিল্ড নয়
- ✅ Put it behind HTTPS (reverse proxy, Day 022) and never expose it openly to the internet | HTTPS ও ইন্টারনেটে খোলা নয়
- ✅ Back up `JENKINS_HOME` regularly | নিয়মিত ব্যাকআপ
- ✅ Manage config as code: **JCasC** (Day 048) | কনফিগ কোড হিসেবে

```bash
# Back up JENKINS_HOME volume (Day 033 technique) | ভলিউম ব্যাকআপ
docker run --rm -v jenkins-lab_jenkins_home:/data -v "$PWD":/backup alpine \
  tar czf /backup/jenkins_home_$(date +%F).tar.gz -C /data .
```

---

## ✅ Exercises | অনুশীলন

1. Add a **Build periodically** trigger (`H/15 * * * *`) to `hello-freestyle`. What does `H` mean? | `H` মানে কী?
2. Create a pipeline that uses `withCredentials` to print the **length** of a secret text, not its value. | সিক্রেটের দৈর্ঘ্য প্রিন্ট করুন।
3. Explore **Manage Jenkins → Script Console** and run `println Jenkins.instance.pluginManager.plugins.size()`. Why is the Script Console dangerous? | Script Console কেন বিপজ্জনক?
4. Put Jenkins behind your Day 022 Nginx config with HTTPS. | Nginx ও HTTPS-এর পেছনে রাখুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Explain the Jenkins controller/agent architecture. | কন্ট্রোলার/এজেন্ট আর্কিটেকচার ব্যাখ্যা করুন।
2. Freestyle job vs Pipeline job? | পার্থক্য কী?
3. How does Jenkins store and protect credentials? | ক্রেডেনশিয়াল কীভাবে সুরক্ষিত রাখে?
4. How do you secure a Jenkins server? | Jenkins সার্ভার কীভাবে সুরক্ষিত করবেন?
5. Why shouldn't builds run on the controller? | কেন কন্ট্রোলারে বিল্ড চালানো উচিত নয়?

## 📚 Resources | রিসোর্স

- [Jenkins User Handbook](https://www.jenkins.io/doc/book/)
- [Jenkins Docker image](https://github.com/jenkinsci/docker)
- [Securing Jenkins](https://www.jenkins.io/doc/book/security/)

---

[⬅️ Day 045](day-045-reusable-workflows-oidc.md) | [🏠 Home](../README.md) | [Day 047 ➡️](day-047-jenkins-pipelines.md)
