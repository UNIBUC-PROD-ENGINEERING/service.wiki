# Lab 7 - Continuous Delivery (and Kubernetes - Bonus)

## Introduction

Welcome to Lab 7! In the previous lab, you set up a Continuous Integration pipeline with Jenkins that automatically builds, tests, versions, and publishes your application as a Docker image to Docker Hub. Your code is now automatically built and tested on every push. But building and publishing an image is only half the story — the image still sits in a registry, waiting for someone to manually deploy it.

This is where **Continuous Delivery (CD)** comes in. In this lab, you'll extend your Jenkins pipeline to automatically deploy your application after a successful build, run integration tests against the live deployment, and publish test results.

By the end of this lab, your pipeline will build, test, publish, deploy, and verify your application end-to-end.

As a **bonus**, you can also explore **Kubernetes** — the industry-standard container orchestration platform — and deploy your application to a local Kubernetes cluster using Minikube.

For this lab, continue working on the `jenkins` branch from Lab 6:

```bash
git checkout jenkins && git pull origin jenkins
```

### Objectives

- Understand Continuous Delivery principles and how they extend CI
- Configure Docker networking so Jenkins can reach host services
- Deploy applications with Docker Compose from the Jenkins pipeline
- Run integration tests automatically after deployment
- Publish test results (JUnit + HTML reports) in Jenkins
- **(Bonus)** Understand Kubernetes architecture and core concepts
- **(Bonus)** Install and configure Minikube for local Kubernetes development
- **(Bonus)** Write and understand Kubernetes manifests (Deployments and Services)
- **(Bonus)** Deploy a multi-container application to Kubernetes
- **(Bonus)** Perform common Kubernetes operations: scaling, updating, rolling back, debugging

### Prerequisites

- Completed Lab 6 (working Jenkins pipeline with Docker Hub publishing)
- Docker Hub account with at least one published image
- GitHub repository with version tags
- Docker installed and running
- **(Bonus)** `kubectl` command-line tool (installed with Minikube or separately)

---

## Part 1: Understanding Continuous Delivery

### Task 1.1: What is Continuous Delivery?

**Continuous Delivery (CD)** is a software engineering practice where code changes are automatically built, tested, and prepared for release to production. It extends Continuous Integration by ensuring that every change that passes all pipeline stages is deployable at any time.

**Without CD:**

```
Developer pushes code → CI builds & tests → Image published to registry
                                                       ↓
                                          Manual deployment by ops team
                                          (days or weeks later)
                                                       ↓
                                          "It worked in CI, why not in production?"
```

**With CD:**

```
Developer pushes code → CI builds & tests → Image published → Auto-deployed → Integration tests
                                                                                    ↓
                                                                          Ready for production ✅
```

The key difference: with CD, deployment is automated and verified, so you always have a release candidate that has been tested in an environment that mirrors production.

### Task 1.2: CI vs CD — What Changes?

It's common to confuse CI and CD, or to assume they are the same thing. They are complementary but distinct practices:


| Aspect                    | Continuous Integration (CI)       | Continuous Delivery (CD)                                 |
| ------------------------- | --------------------------------- | -------------------------------------------------------- |
| **Goal**                  | Detect integration problems early | Ensure code is always deployable                         |
| **Scope**                 | Build + unit tests                | Build + test + deploy + verify                           |
| **Output**                | A tested artifact (Docker image)  | A deployed, verified application                         |
| **Deploys?**              | No — artifact is published only   | Yes — artifact is deployed to an environment             |
| **Tests**                 | Unit tests, static analysis       | Unit + integration + smoke tests                         |
| **Speed**                 | Minutes                           | Minutes to tens of minutes                               |
| **Who triggers release?** | N/A                               | Human decision (CD) or automatic (Continuous Deployment) |


> **Note:** There is a further distinction between **Continuous Delivery** and **Continuous Deployment**. In Continuous Delivery, a human makes the final decision to push to production. In Continuous Deployment, every change that passes all stages is automatically released to production. Most teams start with Continuous Delivery and evolve toward Continuous Deployment as confidence in the pipeline grows.

### Task 1.3: Deployment Strategies

Before automating deployments, it's worth understanding the common strategies used in production environments:


| Strategy           | Description                                            | Risk                                  | Downtime |
| ------------------ | ------------------------------------------------------ | ------------------------------------- | -------- |
| **Recreate**       | Stop old version, start new version                    | High — all users affected if it fails | Yes      |
| **Rolling Update** | Gradually replace old pods with new ones               | Low — partial rollout                 | No       |
| **Blue-Green**     | Run two identical environments, switch traffic         | Low — instant rollback                | No       |
| **Canary**         | Route a small percentage of traffic to the new version | Very low — limited blast radius       | No       |


In this lab, we use the **Recreate** strategy with Docker Compose (stop old containers, start new ones) and the **Rolling Update** strategy with Kubernetes (the default behavior for Kubernetes Deployments).

### Task 1.4: The Complete CI/CD Pipeline

With CD added, your pipeline now looks like this:

```
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│  Source  │──>│  Build   │──>│   Test   │──>│ Package  │──>│ Publish  │──>│  Deploy  │──>│  Verify  │
│  (Git)   │   │(Compile) │   │  (Unit)  │   │ (Docker) │   │(Registry)│   │ (Server) │   │(Int Test)│
└──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘
               └──────────── CI ────────────────────────────────────────┘
               └──────────────────────────── CD ────────────────────────────────────────────────────────┘
```

The CI portion (Build → Test → Package → Publish) was completed in Lab 6. In this lab, you'll add the CD portion (Deploy → Verify).

**Exercise:**

Think about your own team's workflow. After you push code and CI succeeds, how does your application get deployed today? What steps are manual? What could go wrong between a successful CI build and a production deployment?

---

## Part 2: Docker Networking for Jenkins

### Task 2.1: Why Jenkins Needs Host Access

Recall from Lab 6 that Jenkins runs inside a Docker container. When Jenkins deploys your application using Docker Compose, those containers are started on the **host** Docker daemon (via the mounted Docker socket). This means:

```
┌─────────────────────────────────────────────────────┐
│                   Host Machine                      │
│                                                     │
│   ┌──────────────┐    ┌──────────────┐              │
│   │   Jenkins    │    │App (prod-eng)│              │
│   │  Container   │    │  Container   │              │
│   │              │    │              │              │
│   │  Runs tests  │─X──│  Port 8080   │              │
│   │  against app │    │              │              │
│   └──────────────┘    └──────────────┘              │
│                                                     │
│   Jenkins cannot reach "localhost:8080" because     │
│   localhost inside Jenkins is the Jenkins container │
│   itself, NOT the host machine.                     │
└─────────────────────────────────────────────────────┘
```

When Jenkins runs integration tests, it needs to connect to the application (e.g., `http://localhost:8080`). But inside a container, `localhost` refers to the container itself — not the host. Docker provides a special DNS name, `host.docker.internal`, that resolves to the host machine's IP address.

### Task 2.2: Configure `extra_hosts`

The `extra_hosts` directive in Docker Compose adds entries to the container's `/etc/hosts` file, allowing hostname resolution to custom addresses.

Add the following to the `jenkins` service in `docker-compose.yml`:

```yaml
services:
  jenkins:
    # ... existing configuration ...
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

**What this does:**


| Directive              | Purpose                                                     |
| ---------------------- | ----------------------------------------------------------- |
| `extra_hosts`          | Adds custom entries to `/etc/hosts` inside the container    |
| `host.docker.internal` | A hostname that resolves to the host machine                |
| `host-gateway`         | A Docker magic value that resolves to the host's gateway IP |


After this change, any process inside the Jenkins container can reach host services using `host.docker.internal` instead of `localhost`.

Restart the stack to apply the change:

```bash
./stop.sh
./start.sh
```

**Verify the change:**

```bash
docker exec service-jenkins-1 cat /etc/hosts | grep host.docker.internal
```

You should see an entry mapping `host.docker.internal` to the host's IP address (e.g., `172.17.0.1`).

<details>
<summary><strong>Deep Dive: Docker Networking Models (Click to expand)</strong></summary>

Docker supports several networking modes. Understanding them helps you debug connectivity issues:


| Network Mode         | Description                                                               | Use Case                                   |
| -------------------- | ------------------------------------------------------------------------- | ------------------------------------------ |
| **bridge** (default) | Containers get their own network namespace, communicate via Docker bridge | Most containers                            |
| **host**             | Container shares the host's network namespace                             | When you need raw host network performance |
| **none**             | No networking                                                             | Security-sensitive containers              |
| **overlay**          | Multi-host networking via Docker Swarm                                    | Distributed applications                   |


With the default **bridge** network, containers can reach each other by service name (Docker Compose sets up DNS automatically), but cannot reach the host's `localhost`. That's why `host.docker.internal` is necessary.

**Alternative approaches:**

- `network_mode: host` — eliminates the problem but removes network isolation
- `--add-host` flag in `docker run` — same as `extra_hosts` but for standalone containers
- Using the container's gateway IP directly — fragile, changes between environments

</details>

---

## Part 3: Deploying with Docker Compose from Jenkins

### Task 3.1: Modify Docker Compose to Use Docker Hub Image

Currently, `docker-compose.yml` builds the application image locally with `build: .`. For CD, we want to pull the versioned image from Docker Hub instead. This ensures you deploy exactly the image that was tested and published in CI.

Modify the `prod-eng` service in `docker-compose.yml`:

```yaml
services:
  prod-eng:
    image: ${PROD_ENG_IMAGE:-prod-eng-img}
    # Remove the 'build: .' line — we no longer build locally
    ports:
      - 8080:8080
      - 5005:5005
    environment:
      ENVIRONMENT_NAME: local
      MONGODB_CONECTION_URL: mongodb://root:example@mongo:27017/
    restart: always
    profiles:
      - "prod-eng-service"
```

**What changed and why:**


| Before                | After                                                  | Reason                                                                 |
| --------------------- | ------------------------------------------------------ | ---------------------------------------------------------------------- |
| `image: prod-eng-img` | `image: ${PROD_ENG_IMAGE:-prod-eng-img}` | Uses `PROD_ENG_IMAGE` when set by Jenkins, falls back to local `prod-eng-img` |
| `build: .`            | *(removed)*                                            | No need to build locally — the image is already built and tested by CI |


The `PROD_ENG_IMAGE` variable will be set by Jenkins at deployment time to the full Docker Hub image reference (e.g. `youruser/prod-eng-img:1.2.0`). When running locally without setting it, docker-compose falls back to the local `prod-eng-img` image, so `docker compose up` keeps working.

### Task 3.2: Add Deployment Stage to Jenkinsfile

Add a new stage to your Jenkinsfile (in `infrastructure/Jenkinsfile`) after the "Push to Docker Hub" stage:

```groovy
stage('Deploy Application') {
    steps {
        script {
            sh '''
                docker ps -q --filter "name=prod-eng" | xargs -r docker stop
                docker ps -q --filter "name=mongo" | xargs -r docker stop
            '''
            sh """
                PROD_ENG_IMAGE=${DOCKER_HUB_USERNAME}/prod-eng-img:${env.IMAGE_TAG} docker compose up -d prod-eng mongo
            """
            sleep 30
        }
    }
}
```

**Line-by-line explanation:**


| Line                                 | Purpose                                                           |
| ------------------------------------ | ----------------------------------------------------------------- |
| `docker ps -q --filter "name=prod-eng"` | Find container IDs matching "prod-eng" (`-q` = quiet, IDs only)      |
| `xargs -r docker stop`                  | Stop those containers (`-r` = don't run if input is empty)           |
| `PROD_ENG_IMAGE=...`                    | Pass the full Docker Hub image reference to Docker Compose           |
| `docker compose up -d prod-eng mongo`   | Start the `prod-eng` and `mongo` services in detached mode           |
| `sleep 30`                           | Wait 30 seconds for the application to start and be ready         |


**Why stop containers first?** Docker Compose will try to recreate containers if the image tag changes, but stopping them first ensures a clean deployment without port conflicts or stale containers.

### Task 3.3: Adapt Integration Tests for CD

The integration tests use **Testcontainers** to spin up an ephemeral MongoDB instance. This works well for local development, but in a CD pipeline the goal is different — we want to test against the **already deployed** application and its real database, not an isolated Testcontainers instance.

To make this work, modify `src/test/java/ro/unibuc/prodeng/IntegrationTestBase.java` so that Testcontainers is skipped when a real MongoDB connection URL is already provided via the `MONGODB_CONECTION_URL` environment variable:

```java
static {
    if (System.getenv("MONGODB_CONECTION_URL") == null) {
        mongoDBContainer.start();
    }
}

@DynamicPropertySource
static void setProperties(DynamicPropertyRegistry registry) {
    if (mongoDBContainer.isRunning()) {
        String mongoUrl = "mongodb://localhost:" + mongoDBContainer.getMappedPort(27017);
        registry.add("mongodb.connection.url", () -> mongoUrl);
    }
}
```

**What changed:** Two `if` guards were added — nothing else. When `MONGODB_CONECTION_URL` is set (by Jenkins), Testcontainers is skipped and the application reads the connection URL from the environment, as it already does in `application.properties`. When running locally without the env var, Testcontainers starts as before.

### Task 3.4: Add Integration Test Stage

After the Deploy stage, add a stage that runs integration tests against the live deployment. Pass the `MONGODB_CONECTION_URL` so the tests connect to the deployed MongoDB via `host.docker.internal`:

```groovy
stage('Integration Tests') {
    steps {
        sh 'MONGODB_CONECTION_URL=mongodb://root:example@host.docker.internal:27017 ./gradlew testIT'
    }
}
```

**Why `host.docker.internal`?** The integration test code runs inside the Jenkins container. The application and MongoDB run as separate containers on the host. From Jenkins' perspective, they are reachable at `host.docker.internal`, not `localhost`.

### Task 3.5: Publish Test Results

Jenkins can collect and display test results from JUnit XML reports and HTML test reports. This gives you visibility into test outcomes directly in the Jenkins UI without reading console logs.

**Install the HTML Publisher plugin:**

0. Go to Jenkins UI, if you are asked for `user:password` use `admin` and as password type in terminal `docker exec service-jenkins-1 cat /var/jenkins_home/secrets/initialAdminPassword`
1. Go to **Manage Jenkins → Plugins → Available plugins**
2. Search for **HTML Publisher**
3. Install it and restart Jenkins if prompted

Update the `post` section of your Jenkinsfile:

```groovy
post {
    always {
        junit '**/build/test-results/**/*.xml'
        publishHTML([
            allowMissing: true,
            alwaysLinkToLastBuild: false,
            keepAll: true,
            reportDir: 'build/reports/tests/test',
            reportFiles: 'index.html',
            reportName: 'Test Report'
        ])
        sh 'docker logout'
    }
}
```

**What each directive does:**


| Directive                                | Purpose                                                                  |
| ---------------------------------------- | ------------------------------------------------------------------------ |
| `junit '**/build/test-results/**/*.xml'` | Collects JUnit XML files and displays pass/fail counts, trends over time |
| `publishHTML(...)`                       | Publishes the Gradle HTML test report as a browsable page in Jenkins     |
| `reportDir`                              | Directory containing the HTML report                                     |
| `reportFiles`                            | Entry point file for the report                                          |
| `reportName`                             | Display name in the Jenkins sidebar                                      |


After a build completes, you'll see a "Test Report" link in the Jenkins build page and a test trend graph on the job page.

### Task 3.6: Complete Jenkinsfile

Here is the complete Jenkinsfile with all CI and CD stages. Compare it with your Lab 6 version to see what was added:

<details>
<summary><strong>Complete Jenkinsfile (Click to expand)</strong></summary>

```groovy
pipeline {
    agent any

    tools {
        jdk 'jdk21'
        gradle 'gradle-8'
    }

    environment {
        DOCKER_HUB_USERNAME = 'YOUR_DOCKERHUB_USERNAME'
        DOCKER_PASSWORD = credentials('docker_password')
        GITHUB_TOKEN = credentials('github_token')
    }

    stages {
        stage('Build') {
            steps {
                sh './gradlew clean build'
            }
        }

        stage('Test') {
            steps {
                sh './gradlew test'
            }
        }

        stage('Version & Tag') {
            steps {
                script {
                    sh 'git fetch --tag'
                    env.MAJOR_VERSION = sh(
                        script: 'git tag | sort -V | tail -1 | cut -d . -f 1',
                        returnStdout: true
                    ).trim()
                    env.MINOR_VERSION = sh(
                        script: 'git tag | sort -V | tail -1 | cut -d . -f 2',
                        returnStdout: true
                    ).trim()
                    env.PATCH_VERSION = sh(
                        script: 'git tag | sort -V | tail -1 | cut -d . -f 3',
                        returnStdout: true
                    ).trim()
                    def minorInt = env.MINOR_VERSION.toInteger()
                    env.IMAGE_TAG = "${env.MAJOR_VERSION}.${minorInt + 1}.${env.PATCH_VERSION}"
                    echo "Building version: ${env.IMAGE_TAG}"
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${DOCKER_HUB_USERNAME}/prod-eng-img:${env.IMAGE_TAG} ."
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh """
                    echo ${DOCKER_PASSWORD} | docker login -u ${DOCKER_HUB_USERNAME} --password-stdin
                    docker push ${DOCKER_HUB_USERNAME}/prod-eng-img:${env.IMAGE_TAG}
                """
            }
        }

        stage('Deploy Application') {
            steps {
                script {
                    sh '''
                        docker ps -q --filter "name=prod-eng" | xargs -r docker stop
                        docker ps -q --filter "name=mongo" | xargs -r docker stop
                    '''
                    sh """
                        PROD_ENG_IMAGE=${DOCKER_HUB_USERNAME}/prod-eng-img:${env.IMAGE_TAG} docker compose up -d prod-eng mongo
                    """
                    sleep 30
                }
            }
        }

        stage('Integration Tests') {
            steps {
                sh 'MONGODB_CONECTION_URL=mongodb://root:example@host.docker.internal:27017 ./gradlew testIT'
            }
        }

        stage('Tag Release') {
            steps {
                sh """
                    git tag ${env.IMAGE_TAG}
                    git push https://${GITHUB_TOKEN}@github.com/YOUR-ORG/service.git ${env.IMAGE_TAG}
                """
            }
        }
    }

    post {
        always {
            junit '**/build/test-results/**/*.xml'
            publishHTML([
                allowMissing: true,
                alwaysLinkToLastBuild: false,
                keepAll: true,
                reportDir: 'build/reports/tests/test',
                reportFiles: 'index.html',
                reportName: 'Test Report'
            ])
            sh 'docker logout'
        }
    }
}
```

</details>

Replace `YOUR_DOCKERHUB_USERNAME` and `YOUR-ORG/service.git` with your actual values.

**Commit and push:**

```bash
git add infrastructure/Jenkinsfile docker-compose.yml src/test/java/ro/unibuc/prodeng/IntegrationTestBase.java
git commit -m "[CD] Add deployment and integration test stages"
git push origin jenkins
```

Trigger a scan in Jenkins and verify all stages pass, including the new Deploy and Integration Tests stages.

**Exercise:**

After the pipeline succeeds, open the Jenkins build page and explore:

1. Click on each stage to see its console output
2. Find the "Test Report" link and browse the HTML report
3. Look at the test trend graph — how many tests passed?
4. Check Docker Hub for the new image version

<details>
<summary><strong>Troubleshooting: Deployment Stage Failures (Click to expand)</strong></summary>

**"Cannot connect to the Docker daemon":**

- Verify the Docker socket is mounted in `docker-compose.yml`: `/var/run/docker.sock:/var/run/docker.sock`
- Check Jenkins is running as root: `user: 0:0`

**Port already in use:**

- Another container is using port 8080. Stop it: `docker stop $(docker ps -q --filter "publish=8080")`
- Or check what's using the port: `docker ps --format "{{.Names}} {{.Ports}}" | grep 8080`

**Integration tests fail with connection refused:**

- Verify `extra_hosts` is configured in `docker-compose.yml`
- Check that `application.properties` for tests uses `host.docker.internal`
- Increase `sleep` time — the application may need more time to start
- Verify the app is actually running: `docker ps | grep prod-eng`

**"No such service: prod-eng":**

- The service name in your `docker-compose.yml` must match `prod-eng`. Verify the service name and adjust the stage accordingly.

</details>

---

## Part 4: Kubernetes Fundamentals (Bonus)

### Task 4.1: What is Kubernetes and Why?

So far, you've deployed your application with Docker Compose on a single machine. This works well for development and small-scale deployments, but what happens when:

- Your application needs to handle more traffic than one machine can serve?
- A server crashes at 3 AM and nobody is awake to restart it?
- You need to deploy a new version without any downtime?
- You want to run your application across multiple data centers?

**Kubernetes** (often abbreviated **K8s**) is an open-source container orchestration platform that solves these problems. Originally designed by Google and now maintained by the Cloud Native Computing Foundation (CNCF), Kubernetes automates the deployment, scaling, and management of containerized applications.

**What Kubernetes does for you:**


| Problem               | Without Kubernetes               | With Kubernetes                      |
| --------------------- | -------------------------------- | ------------------------------------ |
| **Server crashes**    | Manual restart, downtime         | Automatic restart, self-healing      |
| **Scaling**           | Manual container management      | `kubectl scale --replicas=10`        |
| **Updates**           | Stop old, start new (downtime)   | Rolling updates with zero downtime   |
| **Rollback**          | Manual, error-prone              | `kubectl rollout undo` (one command) |
| **Load balancing**    | Configure nginx/HAProxy manually | Built-in Service load balancing      |
| **Service discovery** | Hardcode IPs or use consul       | Built-in DNS-based discovery         |


### Task 4.2: Docker Compose vs Kubernetes

You already know Docker Compose. Understanding how it compares to Kubernetes helps bridge the conceptual gap:


| Aspect             | Docker Compose                 | Kubernetes                                 |
| ------------------ | ------------------------------ | ------------------------------------------ |
| **Scope**          | Single machine                 | Cluster of machines                        |
| **Scaling**        | Limited (`replicas` in v3)     | First-class feature, auto-scaling          |
| **Self-healing**   | `restart: always` (basic)      | Monitors health, replaces failed pods      |
| **Networking**     | Simple service discovery       | Advanced: Services, Ingress, NetworkPolicy |
| **Storage**        | Volume mounts                  | PersistentVolumes, StorageClasses          |
| **Updates**        | Stop and restart               | Rolling updates, canary deployments        |
| **Config format**  | `docker-compose.yml`           | Kubernetes manifests (YAML)                |
| **Best for**       | Development, small deployments | Production, multi-machine deployments      |
| **Learning curve** | Low                            | Moderate to high                           |


> **Key insight:** Docker Compose and Kubernetes are not competitors — they serve different stages of the application lifecycle. Use Docker Compose for local development and CI, use Kubernetes for staging and production.

### Task 4.3: Kubernetes Architecture

Kubernetes follows a master-worker architecture. The **control plane** makes global decisions about the cluster, while **worker nodes** run your application workloads.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          Kubernetes Cluster                             │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                       Control Plane                             │    │
│  │                                                                 │    │
│  │  ┌──────────────┐  ┌──────────┐  ┌────────────┐  ┌───────────┐  │    │
│  │  │  API Server  │  │ Scheduler│  │ Controller │  │   etcd    │  │    │
│  │  │              │  │          │  │  Manager   │  │ (storage) │  │    │
│  │  │ kubectl talks│  │ Assigns  │  │ Maintains  │  │ Stores    │  │    │
│  │  │ to this      │  │ pods to  │  │ desired    │  │ cluster   │  │    │
│  │  │              │  │ nodes    │  │ state      │  │ state     │  │    │
│  │  └──────────────┘  └──────────┘  └────────────┘  └───────────┘  │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ┌────────────────────────────┐   ┌────────────────────────────┐        │
│  │        Worker Node 1       │   │        Worker Node 2       │        │
│  │                            │   │                            │        │
│  │  ┌────────┐  ┌────────┐    │   │  ┌────────┐  ┌────────┐    │        │
│  │  │ Pod A  │  │ Pod B  │    │   │  │ Pod C  │  │ Pod D  │    │        │
│  │  │┌──────┐│  │┌──────┐│    │   │  │┌──────┐│  │┌──────┐│    │        │
│  │  ││ App  ││  ││ App  ││    │   │  ││ App  ││  ││ DB   ││    │        │
│  │  │└──────┘│  │└──────┘│    │   │  │└──────┘│  │└──────┘│    │        │
│  │  └────────┘  └────────┘    │   │  └────────┘  └────────┘    │        │
│  │                            │   │                            │        │
│  │  ┌─────────┐ ┌──────────┐  │   │  ┌─────────┐ ┌──────────┐  │        │
│  │  │ kubelet │ │kube-proxy│  │   │  │ kubelet │ │kube-proxy│  │        │
│  │  └─────────┘ └──────────┘  │   │  └─────────┘ └──────────┘  │        │
│  └────────────────────────────┘   └────────────────────────────┘        │
└─────────────────────────────────────────────────────────────────────────┘
```

**Control plane components:**


| Component              | Role                                                                                |
| ---------------------- | ----------------------------------------------------------------------------------- |
| **API Server**         | The front door to Kubernetes. All commands (`kubectl`) go through it                |
| **Scheduler**          | Decides which node should run a new pod based on resource availability              |
| **Controller Manager** | Runs controllers that maintain desired state (e.g., ensures 3 replicas are running) |
| **etcd**               | Distributed key-value store that persists all cluster state                         |


**Worker node components:**


| Component             | Role                                                                |
| --------------------- | ------------------------------------------------------------------- |
| **kubelet**           | Agent on each node that ensures containers are running as specified |
| **kube-proxy**        | Handles networking rules so pods can communicate                    |
| **Container runtime** | Runs containers (Docker, containerd, CRI-O)                         |


### Task 4.4: Core Concepts in Depth

Understanding these six concepts is essential before working with Kubernetes:

**1. Cluster**

A cluster is the top-level concept — a set of machines (nodes) managed by Kubernetes. When you run `minikube start`, you create a single-node cluster on your local machine. In production, clusters span dozens or hundreds of nodes across availability zones.

**2. Node**

A node is a single machine (physical or virtual) in the cluster. Each node runs a `kubelet` agent and a container runtime. Nodes are where your application pods actually execute.

```bash
kubectl get nodes
```

**3. Pod**

A pod is the smallest deployable unit in Kubernetes. It wraps one or more containers that share networking and storage. In most cases, a pod runs a single container (your application), but sidecar patterns use multiple containers per pod (e.g., a logging agent alongside your app).

Key pod characteristics:

- Pods are **ephemeral** — they can be created and destroyed at any time
- Each pod gets its own **IP address**
- Containers within a pod share `localhost`
- Pods are never created directly in production — Deployments manage them

**4. Deployment**

A Deployment tells Kubernetes: "I want N replicas of this pod running at all times." The Deployment controller continuously monitors the actual state and reconciles it with the desired state.

```
Desired state: 3 replicas of app v1.2.0
Actual state:  2 replicas running

Deployment controller: "Need 1 more replica" → Creates a new pod
```

Deployments also manage updates: when you change the image version, the Deployment performs a rolling update — starting new pods with the new version while gradually terminating old ones.

**5. Service**

Pods are ephemeral and get new IP addresses when recreated. A Service provides a stable endpoint (DNS name + IP) that routes traffic to the correct pods, regardless of how many there are or what IPs they have.

```
             ┌───────────┐
             │  Service  │
             │ "prod-eng"│
             │ port 8080 │
             └─────┬─────┘
                   │
          ┌────────┼────────┐
          │        │        │
     ┌────▼──┐ ┌──▼────┐ ┌─▼─────┐
     │ Pod 1 │ │ Pod 2 │ │ Pod 3 │
     │10.0.1 │ │10.0.2 │ │10.0.3 │
     └───────┘ └───────┘ └───────┘
```

Service types:


| Type                    | Description                                | Accessible From                           |
| ----------------------- | ------------------------------------------ | ----------------------------------------- |
| **ClusterIP** (default) | Internal cluster IP only                   | Inside the cluster                        |
| **NodePort**            | Exposes on each node's IP at a static port | Outside the cluster via `NodeIP:NodePort` |
| **LoadBalancer**        | Provisions a cloud load balancer           | External traffic (cloud environments)     |


**6. Namespace**

Namespaces are virtual clusters within a physical cluster. They provide isolation for teams, environments, or applications. The default namespace is called `default`.

```bash
kubectl get namespaces
```

Common namespace patterns: `dev`, `staging`, `production`, or per-team: `team-frontend`, `team-backend`.

**Exercise:**

Draw your own diagram mapping Docker Compose concepts to Kubernetes concepts. For example: a Docker Compose `service` maps to a Kubernetes `Deployment` + `Service`. A Docker Compose `volume` maps to a Kubernetes `PersistentVolumeClaim`.

---

## Part 5: Setting Up Minikube (Bonus)

### Task 5.1: What is Minikube?

**Minikube** is a tool that runs a single-node Kubernetes cluster on your local machine. It's designed for learning and development — you get a fully functional Kubernetes environment without needing cloud infrastructure.

Minikube supports multiple drivers (Docker, VirtualBox, HyperKit, etc.) and comes bundled with `kubectl`, the Kubernetes command-line tool.

### Task 5.2: Installation

Minikube and `kubectl` are not pre-installed in GitHub Codespaces. Follow the instructions for your platform:

**Linux / GitHub Codespaces:**

```bash
# Install minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
rm minikube-linux-amd64

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install kubectl /usr/local/bin/kubectl
rm kubectl
```

**macOS:**

```bash
brew install minikube kubectl
```

Verify the installation:

```bash
minikube version
kubectl version --client
```

### Task 5.3: Starting the Cluster

Start a Minikube cluster:

```bash
minikube start
```

This command:

1. Downloads the Kubernetes ISO (first time only)
2. Creates a virtual machine or Docker container
3. Installs Kubernetes components
4. Configures `kubectl` to point to the new cluster

Verify the cluster is running:

```bash
kubectl get nodes
```

Expected output:

```
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   30s   v1.xx.x
```

**Exercise:**

Run the following commands and observe what they tell you about your cluster:

```bash
kubectl cluster-info
kubectl get namespaces
kubectl get pods --all-namespaces
```

The `--all-namespaces` flag shows system pods that Kubernetes itself runs (API server, DNS, proxy, etc.).

### Task 5.4: kubectl Basics

`kubectl` is the command-line tool for interacting with Kubernetes. It follows a consistent pattern:

```
kubectl <verb> <resource> [flags]
```


| Verb       | Description                  | Example                                |
| ---------- | ---------------------------- | -------------------------------------- |
| `get`      | List resources               | `kubectl get pods`                     |
| `describe` | Show detailed info           | `kubectl describe pod my-pod`          |
| `apply`    | Create or update from file   | `kubectl apply -f manifest.yaml`       |
| `delete`   | Remove resources             | `kubectl delete pod my-pod`            |
| `logs`     | View container logs          | `kubectl logs my-pod`                  |
| `exec`     | Run a command in a container | `kubectl exec -it my-pod -- /bin/sh` |


<details>
<summary><strong>kubectl Cheat Sheet (Click to expand)</strong></summary>

**Cluster Information:**

```bash
kubectl cluster-info                    # Cluster endpoint info
kubectl get nodes                       # List all nodes
kubectl get nodes -o wide               # Nodes with extra details (IP, OS, etc.)
kubectl top nodes                       # Node resource usage (requires metrics-server)
```

**Working with Pods:**

```bash
kubectl get pods                        # List pods in default namespace
kubectl get pods -A                     # List pods in all namespaces
kubectl get pods -o wide                # Pods with extra details (node, IP)
kubectl get pods -l app=prod-eng        # Filter by label
kubectl describe pod <name>             # Detailed pod info + events
kubectl logs <name>                     # View stdout logs
kubectl logs <name> -f                  # Follow/stream logs
kubectl logs <name> --previous          # Logs from previous crashed container
kubectl exec -it <name> -- /bin/sh      # Interactive shell
kubectl port-forward <name> 8080:8080   # Forward local port to pod port
```

**Working with Deployments:**

```bash
kubectl get deployments                 # List deployments
kubectl describe deployment <name>      # Deployment details
kubectl scale deployment <name> --replicas=3  # Scale up/down
kubectl set image deployment/<name> <container>=<image>  # Update image
kubectl rollout status deployment/<name>      # Watch rollout progress
kubectl rollout history deployment/<name>     # View rollout history
kubectl rollout undo deployment/<name>        # Rollback to previous version
```

**Working with Services:**

```bash
kubectl get services                    # List services
kubectl describe service <name>         # Service details + endpoints
kubectl get endpoints <name>            # Pods backing a service
```

**Applying and Deleting:**

```bash
kubectl apply -f manifest.yaml          # Create/update resources from file
kubectl apply -f directory/             # Apply all manifests in a directory
kubectl delete -f manifest.yaml         # Delete resources defined in file
kubectl delete pod <name>               # Delete a specific pod
kubectl delete deployment <name>        # Delete a deployment (and its pods)
```

</details>

---

## Part 6: Deploying to Kubernetes (Bonus)

### Task 6.1: Understanding the Kubernetes Manifests

Your project includes Kubernetes manifests in the `infrastructure/kubernetes/` directory. These YAML files describe the desired state of your application in the cluster.

**Manifest structure overview:**

```
infrastructure/kubernetes/
├── mongo.yaml              # MongoDB Deployment + Service
└── prod-eng-service.yaml   # Application Deployment + Service
```

Each file contains two resources separated by `---`: a **Deployment** (what to run) and a **Service** (how to access it).

### Task 6.2: MongoDB Manifest Walkthrough

Let's examine `infrastructure/kubernetes/mongo.yaml` field by field:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    mongo-service: mongo
  name: mongo
spec:
  replicas: 1
  selector:
    matchLabels:
      mongo-service: mongo
  template:
    metadata:
      labels:
        mongo-service: mongo
    spec:
      containers:
        - env:
            - name: MONGO_INITDB_ROOT_PASSWORD
              value: example
            - name: MONGO_INITDB_ROOT_USERNAME
              value: root
          image: mongo:5.0.2
          name: mongo
          ports:
            - containerPort: 27017
      restartPolicy: Always
---
apiVersion: v1
kind: Service
metadata:
  labels:
    mongo-service: mongo
  name: mongo
spec:
  type: ClusterIP
  ports:
    - name: "27017"
      port: 27017
      targetPort: 27017
  selector:
    mongo-service: mongo
```

**Deployment section explained:**


| Field                           | Value                  | Purpose                                                   |
| ------------------------------- | ---------------------- | --------------------------------------------------------- |
| `apiVersion: apps/v1`           | —                      | API group and version for Deployments                     |
| `kind: Deployment`              | —                      | Resource type                                             |
| `metadata.name`                 | `mongo`                | Name of this Deployment                                   |
| `metadata.labels`               | `mongo-service: mongo` | Labels for organizing and selecting this resource         |
| `spec.replicas`                 | `1`                    | Run exactly one MongoDB pod                               |
| `spec.selector.matchLabels`     | `mongo-service: mongo` | The Deployment manages pods with this label               |
| `spec.template`                 | —                      | Pod template — describes each pod this Deployment creates |
| `spec.template.metadata.labels` | `mongo-service: mongo` | Labels applied to each pod (must match selector)          |
| `containers[0].image`           | `mongo:5.0.2`          | Docker image to run                                       |
| `containers[0].env`             | Username/password      | Environment variables for MongoDB initialization          |
| `containers[0].ports`           | `27017`                | Port the container exposes                                |
| `restartPolicy`                 | `Always`               | Restart the container if it exits                         |


**Service section explained:**


| Field                   | Value                  | Purpose                                                                  |
| ----------------------- | ---------------------- | ------------------------------------------------------------------------ |
| `kind: Service`         | —                      | Resource type                                                            |
| `spec.type`             | `ClusterIP`            | Internal-only access (other pods can reach it, but not external traffic) |
| `spec.ports.port`       | `27017`                | Port the Service listens on                                              |
| `spec.ports.targetPort` | `27017`                | Port on the pod to forward to                                            |
| `spec.selector`         | `mongo-service: mongo` | Route traffic to pods with this label                                    |


> **How does the app find MongoDB?** Kubernetes creates a DNS entry for each Service. The name `mongo` resolves to the Service's ClusterIP inside the cluster. So `mongodb://root:example@mongo:27017/` works just like in Docker Compose.

### Task 6.3: Application Manifest Walkthrough

Now examine `infrastructure/kubernetes/prod-eng-service.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    prod-eng-service: prod-eng
  name: prod-eng
spec:
  replicas: 1
  selector:
    matchLabels:
      prod-eng-service: prod-eng
  template:
    metadata:
      labels:
        prod-eng-service: prod-eng
    spec:
      containers:
        - env:
            - name: ENVIRONMENT_NAME
              value: local
            - name: MONGODB_CONECTION_URL
              value: mongodb://root:example@mongo:27017/
          image: YOUR_DOCKERHUB_USERNAME/prod-eng-img:YOUR_VERSION  # ⚠️ Replace with your image
          name: prod-eng
          ports:
            - containerPort: 8080
      restartPolicy: Always
---
apiVersion: v1
kind: Service
metadata:
  labels:
    prod-eng-service: prod-eng
  name: prod-eng
spec:
  type: LoadBalancer
  ports:
    - name: "8080"
      port: 8080
      targetPort: 8080
  selector:
    prod-eng-service: prod-eng
```

**Key differences from the MongoDB manifest:**


| Aspect                      | MongoDB                      | Application                                               |
| --------------------------- | ---------------------------- | --------------------------------------------------------- |
| Service type                | `ClusterIP` (internal only)  | `LoadBalancer` (external access)                          |
| Image                       | `mongo:5.0.2` (public image) | `YOUR_DOCKERHUB_USERNAME/prod-eng-img:YOUR_VERSION` (your image) |
| Port                        | `27017`                      | `8080`                                                    |
| Connects to other services? | No                           | Yes — connects to MongoDB via `MONGODB_CONECTION_URL`     |


**Before deploying, update the image** in `prod-eng-service.yaml` to point to your own Docker Hub image:

```yaml
          image: YOUR_DOCKERHUB_USERNAME/prod-eng-img:YOUR_VERSION
```

Replace `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username and `YOUR_VERSION` with a tag that exists in your repository (e.g., `1.2.0`).

### Task 6.4: Deploy MongoDB

Apply the MongoDB manifest first, since the application depends on it:

```bash
kubectl apply -f infrastructure/kubernetes/mongo.yaml
```

Expected output:

```
deployment.apps/mongo created
service/mongo created
```

Verify the deployment:

```bash
kubectl get pods -l mongo-service=mongo
```

Wait until the pod shows `Running` and `1/1 READY`:

```
NAME                     READY   STATUS    RESTARTS   AGE
mongo-7b4d5c9f8b-x2k9p   1/1     Running   0          30s
```

If the pod is not `Running`, check what's happening:

```bash
kubectl describe pod -l mongo-service=mongo
```

Look at the "Events" section at the bottom for clues (image pull errors, resource issues, etc.).

### Task 6.5: Deploy the Application

Apply the application manifest:

```bash
kubectl apply -f infrastructure/kubernetes/prod-eng-service.yaml
```

Verify both pods are running:

```bash
kubectl get pods
```

Expected output:

```
NAME                        READY   STATUS    RESTARTS   AGE
mongo-7b4d5c9f8b-x2k9p      1/1     Running   0          2m
prod-eng-6d8f9b7c4a-k3m2n   1/1     Running   0          30s
```

Verify the services:

```bash
kubectl get services
```

Expected output:

```
NAME         TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
kubernetes   ClusterIP      10.96.0.1       <none>        443/TCP          10m
mongo        ClusterIP      10.96.45.123    <none>        27017/TCP        2m
prod-eng     LoadBalancer   10.96.78.234    <pending>     8080:31234/TCP   30s
```

### Task 6.6: Access the Application

With Minikube, `LoadBalancer` services don't get a real external IP (that requires a cloud provider). Use `minikube service` to open a tunnel:

```bash
minikube service prod-eng --url
```

This returns a URL like `http://192.168.49.2:31234`. Use it to test your application:

```bash
curl $(minikube service prod-eng --url)/hello-world or curl $(minikube service prod-eng --url)/api/users
```

Alternatively, use port forwarding to access the service on `localhost`:

```bash
kubectl port-forward service/prod-eng 8070:8080
```

Then in another terminal:

```bash
curl http://localhost:8070/hello-world or curl http://localhost:8070/api/users
```

**Exercise:**

1. Access the application using both methods (`minikube service` and `port-forward`)
2. Create a record via the API and verify it was stored in MongoDB
3. Delete the application pod (`kubectl delete pod -l prod-eng-service=prod-eng`) and watch Kubernetes automatically recreate it — this is self-healing in action

---

## Part 7: Kubernetes Operations (Bonus)

### Task 7.1: Scaling

One of Kubernetes' most powerful features is scaling. You can change the number of replicas with a single command:

```bash
kubectl scale deployment prod-eng --replicas=3
```

Watch the new pods come up:

```bash
kubectl get pods -l prod-eng-service=prod-eng -w
```

The `-w` flag watches for changes in real time. You should see pods transitioning from `Pending` to `ContainerCreating` to `Running`.

Verify the Service now load-balances across all three pods:

```bash
kubectl get endpoints prod-eng
```

This shows the IP addresses of all pods backing the Service.

**Scale back down:**

```bash
kubectl scale deployment prod-eng --replicas=1
```

### Task 7.2: Updating

To deploy a new version of your application, update the image:

```bash
kubectl set image deployment/prod-eng prod-eng=YOUR_DOCKERHUB_USERNAME/prod-eng-img:NEW_VERSION
```

Watch the rolling update:

```bash
kubectl rollout status deployment/prod-eng
```

Kubernetes will:

1. Create a new pod with the new image
2. Wait for it to be `Ready`
3. Terminate the old pod
4. Repeat if there are multiple replicas

### Task 7.3: Rollback

If the new version has problems, roll back to the previous version:

```bash
kubectl rollout undo deployment/prod-eng
```

View rollout history:

```bash
kubectl rollout history deployment/prod-eng
```

This shows all revisions. You can roll back to a specific revision:

```bash
kubectl rollout undo deployment/prod-eng --to-revision=1
```

### Task 7.4: Debugging

When pods aren't behaving as expected, these commands help diagnose the issue:

**View logs:**

```bash
kubectl logs -l prod-eng-service=prod-eng
```

Add `-f` to follow logs in real time, or `--previous` to see logs from a crashed container.

**Describe a pod** (shows events, conditions, configuration):

```bash
kubectl describe pod -l prod-eng-service=prod-eng
```

The "Events" section at the bottom is especially useful — it shows image pulls, scheduling decisions, health check failures, and more.

**Get cluster events** (sorted by time):

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

**Shell into a running pod:**

```bash
kubectl exec -it $(kubectl get pod -l prod-eng-service=prod-eng -o jsonpath='{.items[0].metadata.name}') -- /bin/sh
```

<details>
<summary><strong>Common Debugging Scenarios (Click to expand)</strong></summary>

**Pod stuck in `Pending`:**

- Usually a resource issue — the node doesn't have enough CPU or memory
- Check: `kubectl describe pod <name>` → look for "Insufficient" in Events
- Fix: Increase Minikube resources: `minikube stop && minikube start --cpus=4 --memory=4096`

**Pod stuck in `CrashLoopBackOff`:**

- The container starts but crashes immediately, Kubernetes keeps restarting it
- Check: `kubectl logs <name> --previous` → see why it crashed
- Common causes: missing environment variables, wrong database URL, application error

**Pod stuck in `ImagePullBackOff`:**

- Kubernetes cannot download the Docker image
- Check: `kubectl describe pod <name>` → look at the image name
- Common causes: typo in image name/tag, private repository without credentials, image doesn't exist on Docker Hub

**Pod is `Running` but not accessible:**

- Check: `kubectl get endpoints <service-name>` → are there endpoints?
- If no endpoints: labels on pods don't match the Service selector
- If endpoints exist: try `kubectl port-forward pod/<name> 8080:8080` to bypass the Service

</details>

### Task 7.5: Cleanup

When you're done experimenting, clean up all resources:

```bash
kubectl delete -f infrastructure/kubernetes/prod-eng-service.yaml
kubectl delete -f infrastructure/kubernetes/mongo.yaml
```

Verify everything is gone:

```bash
kubectl get pods
kubectl get services
```

Stop Minikube (preserves the cluster for later):

```bash
minikube stop
```

Or delete the cluster entirely:

```bash
minikube delete
```

---

<details>
<summary><strong>Advanced Kubernetes Topics (Click to expand)</strong></summary>

### Namespaces

Namespaces provide logical isolation within a cluster. Use them to separate environments or teams:

```bash
kubectl create namespace staging
kubectl apply -f infrastructure/kubernetes/prod-eng-service.yaml -n staging
kubectl get pods -n staging
```

Resources in different namespaces are isolated by default. To access a service in another namespace, use the fully qualified DNS name: `<service-name>.<namespace>.svc.cluster.local`.

### ConfigMaps and Secrets

Hardcoding configuration in manifests is inflexible. ConfigMaps and Secrets externalize configuration:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_name: prod-eng-db
  log_level: INFO
---
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
data:
  db_password: cGFzc3dvcmQxMjM=  # base64 encoded
```

> **Important:** Secrets are base64-encoded, not encrypted. For real secrets management, use tools like HashiCorp Vault or Sealed Secrets.

Reference them in your Deployment:

```yaml
env:
- name: DB_NAME
  valueFrom:
    configMapKeyRef:
      name: app-config
      key: database_name
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: app-secrets
      key: db_password
```

To create a secret from the command line:

```bash
echo -n 'password123' | base64
# Output: cGFzc3dvcmQxMjM=
```

### Health Checks (Probes)

Kubernetes can monitor your application's health and take action when it's unhealthy:

```yaml
containers:
- name: prod-eng
  image: username/prod-eng-img:1.0.0
  livenessProbe:
    httpGet:
      path: /actuator/health
      port: 8080
    initialDelaySeconds: 30
    periodSeconds: 10
  readinessProbe:
    httpGet:
      path: /actuator/health
      port: 8080
    initialDelaySeconds: 10
    periodSeconds: 5
```


| Probe              | Purpose                                  | On Failure                                                       |
| ------------------ | ---------------------------------------- | ---------------------------------------------------------------- |
| **livenessProbe**  | Is the container alive?                  | Kubernetes restarts the container                                |
| **readinessProbe** | Is the container ready to serve traffic? | Kubernetes removes it from the Service (no traffic routed to it) |
| **startupProbe**   | Has the container started?               | Disables liveness/readiness checks until it succeeds             |


**Why both?** A container can be alive (process running) but not ready (still loading data, warming caches). Readiness probes prevent traffic from reaching pods that aren't ready to handle requests.

### Resource Requests and Limits

Control how much CPU and memory each container can use:

```yaml
containers:
- name: prod-eng
  resources:
    requests:
      memory: "256Mi"
      cpu: "250m"
    limits:
      memory: "512Mi"
      cpu: "500m"
```


| Field          | Meaning                                                                           |
| -------------- | --------------------------------------------------------------------------------- |
| `requests`     | Minimum resources guaranteed to the container. Used for scheduling.               |
| `limits`       | Maximum resources the container can use. Exceeding memory limits causes OOM kill. |
| `250m` CPU     | 250 millicores = 0.25 CPU cores                                                   |
| `256Mi` memory | 256 mebibytes of RAM                                                              |

</details>

---

## Homework Assignment

### Requirements

By the next lab, each team must have:

- **Complete CD pipeline in Jenkins**
  - Deploys application after build using Docker Compose
  - Runs integration tests against the deployed application
  - All pipeline stages passing (Build → Test → Version → Docker Build → Push → Deploy → Integration Tests → Tag)
  - Test results published (JUnit XML + HTML report visible in Jenkins)
- **Docker Compose deployment uses Docker Hub images**
  - `docker-compose.yml` updated to use `${IMAGE_TAG}` variable
  - No local `build: .` for the application service in the deployment path
  - `extra_hosts` configured for Jenkins container

**Bonus:**

- **Kubernetes deployment working in Minikube**
  - MongoDB deployed and running (`kubectl get pods` shows Running)
  - Application deployed and running
  - Service accessible (via `minikube service` or `port-forward`)
  - Successfully scaled to 3 replicas and back to 1
  - Successfully performed a rolling update and rollback

### Deliverables

- Updated Jenkinsfile with deployment and integration test stages committed to repository
- Updated `docker-compose.yml` using Docker Hub images with version variables
- Screenshots of: successful pipeline run (all stages green), application accessible via browser/curl
- Each team member can explain the difference between CI and CD

**Bonus deliverables:**

- Kubernetes manifests in `infrastructure/kubernetes/` directory
- Screenshots of: running pods (`kubectl get pods`), application accessible via Kubernetes
- Each team member can explain the difference between Docker Compose and Kubernetes

---

## Useful Resources

### Kubernetes

- [Kubernetes Documentation](https://kubernetes.io/docs/home/)
- [Kubernetes Concepts](https://kubernetes.io/docs/concepts/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Kubernetes API Reference](https://kubernetes.io/docs/reference/kubernetes-api/)
- [Learn Kubernetes Basics (Interactive Tutorial)](https://kubernetes.io/docs/tutorials/kubernetes-basics/)

### Minikube

- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)
- [Minikube Drivers](https://minikube.sigs.k8s.io/docs/drivers/)
- [Minikube Tutorials](https://minikube.sigs.k8s.io/docs/tutorials/)

### Docker

- [Docker Compose Reference](https://docs.docker.com/compose/compose-file/)
- [Docker Networking Overview](https://docs.docker.com/network/)
- [Docker Hub Documentation](https://docs.docker.com/docker-hub/)

### CI/CD

- [Continuous Delivery (Martin Fowler)](https://martinfowler.com/bliki/ContinuousDelivery.html)
- [CI/CD Best Practices](https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment)
- [Jenkins Pipeline Best Practices](https://www.jenkins.io/doc/book/pipeline/pipeline-best-practices/)
- [Deployment Strategies](https://thenewstack.io/deployment-strategies/)

---

<details>
<summary><strong>Summary (Click to expand)</strong></summary>

In this lab, you learned:

- **Continuous Delivery** principles and how CD extends CI with automated deployment and verification
- Deployment strategies (recreate, rolling, blue-green, canary) and when to use each
- Configuring **Docker networking** (`extra_hosts`, `host.docker.internal`) so Jenkins can reach host services
- Deploying applications with **Docker Compose from Jenkins** using versioned Docker Hub images
- Running **integration tests** in the pipeline and publishing test results (JUnit + HTML)
- Writing a complete **Jenkinsfile** that covers the full CI/CD lifecycle

Your pipeline now builds, tests, publishes, deploys, and verifies your application automatically.

**Bonus topics covered:**

- **Kubernetes architecture**: control plane, worker nodes, and their components
- Core Kubernetes concepts: **Cluster, Node, Pod, Deployment, Service, Namespace**
- The difference between Docker Compose (single machine) and Kubernetes (cluster orchestration)
- Setting up **Minikube** for local Kubernetes development
- Reading and writing **Kubernetes manifests** (Deployments and Services) field by field
- Deploying a multi-container application (app + MongoDB) to Kubernetes
- Kubernetes operations: **scaling**, **rolling updates**, **rollback**, and **debugging**

**Next lab:** Monitoring and observability with Prometheus and Grafana.

</details>

---

