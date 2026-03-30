# Lab 6 - Continuous Integration with Jenkins

## Introduction

Welcome to Lab 6! In the previous labs, you built your application, wrote unit tests, integration tests, and performance tests. Your code works and is well-tested locally. But what happens when multiple team members push code changes throughout the day? How do you ensure that every change builds correctly, passes all tests, and produces a deployable artifact?

This is where **Continuous Integration (CI)** comes in. In this lab, you'll set up Jenkins as your CI server, automate your build process, implement semantic versioning with Git tags, and publish Docker images to Docker Hub. By the end, you'll have an automated pipeline that builds, tests, and publishes your application every time code changes are pushed.

For this lab, create a new branch named `jenkins` and push it to remote. All changes should be done on this branch.

```bash
git checkout main && git pull origin main
git checkout -b jenkins
git push origin jenkins
```

### Objectives

- Understand Continuous Integration principles and benefits
- Install and configure Jenkins in Docker
- Create and run a freestyle build job
- Implement semantic versioning with Git tags
- Build and publish Docker images to Docker Hub
- Write a Jenkinsfile for pipeline-as-code
- Set up an Organization Folder for automatic pipeline discovery

### Prerequisites

- Completed Labs 1-5 (working application with tests)
- Docker installed and running
- GitHub repository with your application
- [Docker Hub](https://hub.docker.com) account (free tier)

---

## Part 1: Understanding Continuous Integration

### Task 1.1: What is Continuous Integration?

**Continuous Integration (CI)** is a development practice where team members integrate their code changes into a shared repository frequently — ideally several times a day. Each integration is verified by an automated build and test process to detect problems early.

**Without CI:**

```
Developer A pushes code on Monday
Developer B pushes code on Friday
Merge conflicts, broken builds, and integration bugs discovered late
Hours spent debugging integration issues
```

**With CI:**

```
Developer A pushes code → CI builds & tests → ✅ Passes → Merged
Developer B pushes code → CI builds & tests → ❌ Fails → Fix immediately
Problems caught within minutes, not days
```

**Key Principles:**

1. **Maintain a single source repository** — all code lives in one place (your GitHub repo)
2. **Automate the build** — no manual steps to compile and package
3. **Make the build self-testing** — unit and integration tests run automatically
4. **Everyone commits frequently** — small, frequent changes reduce risk
5. **Every commit triggers a build** — immediate feedback on every change
6. **Fix broken builds immediately** — a broken build is the team's top priority
7. **Keep the build fast** — feedback should come in minutes, not hours

**Benefits of CI:**


| Benefit                | Without CI              | With CI                         |
| ---------------------- | ----------------------- | ------------------------------- |
| **Bug detection**      | Found days/weeks later  | Found in minutes                |
| **Integration issues** | Painful merge conflicts | Small, manageable merges        |
| **Build reliability**  | "Works on my machine"   | Consistent, reproducible builds |
| **Team confidence**    | Afraid to merge         | Merge with confidence           |
| **Release readiness**  | Weeks of stabilization  | Always deployable               |


### Task 1.2: CI Pipeline Stages

A typical CI pipeline follows these stages:

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Source  │───>│  Build   │───>│   Test   │───>│ Package  │───>│ Publish  │
│  (Git)   │    │(Compile) │    │  (Unit)  │    │ (Docker) │    │(Registry)│
└──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
```

1. **Source** — Developer pushes code to Git. CI server detects the change.
2. **Build** — The project is compiled. Dependencies are resolved.
3. **Test** — Unit tests run. If any test fails, the pipeline stops.
4. **Package** — The application is packaged into a deployable artifact (Docker image).
5. **Publish** — The Docker image is pushed to a registry (Docker Hub).

### Task 1.3: What is Jenkins?

**Jenkins** is the most widely-used open-source automation server. It provides hundreds of plugins to support building, deploying, and automating any project.

**Key concepts:**


| Concept               | Description                                                                          |
| --------------------- | ------------------------------------------------------------------------------------ |
| **Job**               | A task Jenkins executes (build, test, deploy). Also called a "project".              |
| **Build**             | A single execution of a job. Each build has a number and a result (success/failure). |
| **Pipeline**          | A series of stages defined in code (Jenkinsfile).                                    |
| **Freestyle Project** | A simple, UI-configured job. Good for getting started.                               |
| **Pipeline Project**  | A code-defined job using a Jenkinsfile. Better for complex workflows.                |
| **Workspace**         | The directory where Jenkins checks out code and runs builds.                         |
| **Plugin**            | An extension that adds functionality (Git, Docker, Gradle, etc.).                    |


**Freestyle vs Pipeline:**


| Aspect          | Freestyle Project                | Pipeline (Jenkinsfile)            |
| --------------- | -------------------------------- | --------------------------------- |
| Configuration   | Through Jenkins web UI           | Written as code in repository     |
| Version control | Not version controlled           | Version controlled with your code |
| Complexity      | Simple, limited                  | Supports complex workflows        |
| Reusability     | Must be recreated manually       | Portable across Jenkins instances |
| Code review     | Not possible                     | Can be reviewed in PRs            |
| Best for        | Quick prototyping, simple builds | Production CI/CD pipelines        |


We'll start with a Freestyle project to understand the basics, then migrate to a Jenkinsfile.

---

## Part 2: Jenkins Setup

### Task 2.1: Understanding the Jenkins Container

Jenkins is already configured in your project's `docker-compose.yml`. Let's understand the configuration:

```yaml
jenkins:
  image: jenkins/jenkins
  ports:
    - 8082:8080       # Jenkins web UI
    - 50000:50000     # Agent communication port
  restart: on-failure
  volumes:
    - type: bind
      source: ${JENKINS_CONFIG_ROOT:-/workspaces/jenkins_config}
      target: /var/jenkins_home                                    # Persist Jenkins data
    - /var/run/docker.sock:/var/run/docker.sock         # Allow Jenkins to use host Docker
    - /usr/bin/docker:/usr/bin/docker                   # Docker CLI binary
    - ./Dockerfile:/Dockerfile                          # Access to Dockerfile
    - /usr/libexec/docker/cli-plugins/docker-compose:/usr/libexec/docker/cli-plugins/docker-compose
  profiles:
    - "prod-eng-service"
  user: 0:0           # Run as root (needed for Docker socket access)
```

**Key volume mounts explained:**

- `**jenkins_config:/var/jenkins_home`** — Persists Jenkins configuration, jobs, and plugins between container restarts. Without this, you'd lose everything when the container stops. The path defaults to `/workspaces/jenkins_config` (for Codespaces) and can be overridden via the `JENKINS_CONFIG_ROOT` environment variable.
- `**/var/run/docker.sock`** — The Docker socket. This allows Jenkins (running inside a container) to communicate with the host's Docker daemon and build/run Docker images. This is called "Docker-in-Docker" (DinD) via socket mounting.
- `**/usr/bin/docker`** — Makes the Docker CLI available inside the Jenkins container.
- `**./Dockerfile:/Dockerfile`** — Makes your application's Dockerfile accessible to Jenkins for building images.

### Task 2.2: Starting Jenkins

Before starting Jenkins, you need a local Docker image for your service:

```bash
./build.sh
./start.sh
```

> **Running locally (outside Codespaces):** The default Jenkins home path (`/workspaces/jenkins_config`) only exists in Codespaces. When running on your own machine, pass the `JENKINS_CONFIG_ROOT` variable so Jenkins data is stored in your project directory:
>
> ```bash
> ./build.sh
> mkdir -p jenkins_config
> JENKINS_CONFIG_ROOT=$(pwd)/jenkins_config ./start.sh
> ```

> **Apple Silicon (M1/M2/M3) Macs — Docker inside Jenkins:** The `docker-compose.yml` bind-mounts `/usr/bin/docker` and the Docker Compose plugin from the host. These are macOS (darwin) binaries and cannot run inside the Linux-based Jenkins container, so Docker commands in Jenkins jobs will fail with "Permission denied".
>
> After starting Jenkins, install a native Docker CLI inside the container:
>
> ```bash
> docker exec service-jenkins-1 bash -c "curl -fsSL https://download.docker.com/linux/static/stable/\$(uname -m)/docker-27.5.1.tgz | tar xz --strip-components=1 -C /usr/local/bin docker/docker"
> ```
>
> This downloads a native Linux Docker binary to `/usr/local/bin/docker`, which takes precedence in PATH over the broken macOS binary mounted at `/usr/bin/docker`. You need to re-run this command if you recreate the container (`docker compose down` + `up`), but not after a simple restart.

Verify Jenkins is running:

```bash
docker ps | grep jenkins
```

You should see a container with the Jenkins image mapping port 8082 to 8080.

**Exercise:**

Run `docker ps` and identify all running containers. Note how Jenkins, your application, and MongoDB are all running together through Docker Compose profiles.

### Task 2.3: First Time Setup

After starting the Jenkins container, there is a first-time setup wizard to activate the Jenkins server.

**Steps:**

1. **Access Jenkins UI:**
  - In Codespaces: go to the PORTS tab, find port `8082`, and click the globe icon to open in browser
  - Locally: navigate to `http://localhost:8082`
2. **Unlock Jenkins:**
  - The web page will prompt for an initial admin password
  - Retrieve it by running: `docker exec service-jenkins-1 cat /var/jenkins_home/secrets/initialAdminPassword`
  - Copy and paste the password into the web page
3. **Install plugins:**
  - Select "Install suggested plugins"
  - Wait for all plugins to finish installing (this may take a few minutes)
  - The suggested plugins include everything we need: Git, Pipeline, Credentials, etc.
4. **Skip admin user creation:**
  - Click "Skip and continue as admin"
  - You can reuse the initial admin password for future logins
5. **Configure Jenkins URL:**
  - Leave the Jenkins URL as the default value
  - Click "Save and Finish" → "Start using Jenkins"

Congratulations! You now have a working Jenkins server.

### Task 2.4: Configure Build Tools

Jenkins needs to know about the build tools your project uses. We need to configure Gradle and JDK.

**Why configure tools in Jenkins?** Jenkins runs builds inside its own container, which doesn't have Gradle or JDK pre-installed. By configuring these tools, Jenkins will automatically download and install them when a job first needs them.

**Configure Gradle:**

1. Go to "Manage Jenkins" (top-right gear icon, or append `/manage` to the URL) → "Tools"
2. Scroll to "Gradle installations" → Click "Add Gradle"
3. Configure:
  - **Name:** `gradle-8` (this name will be referenced in job configurations)
  - **Version:** `Gradle 8.13`
  - **Install automatically:** Leave checked

**Configure JDK:**

1. Still in "Tools", scroll to "JDK installations" → Click "Add JDK"
2. Configure:
  - **Name:** `jdk21`
  - **Install automatically:** Check this box
  - Click "Add Installer" → Select "Extract *.zip/*.tar.gz"
  - **Download URL:** `https://cdn.azul.com/zulu/bin/zulu21.40.17-ca-jdk21.0.6-linux_x64.tar.gz`
  - **Subdirectory of extracted archive:** `zulu21.40.17-ca-jdk21.0.6-linux_x64`
3. Click "Save" at the bottom of the page

> **Apple Silicon (M1/M2/M3) users:** The URL above is for x86_64 Linux and will not work if your Jenkins container runs on ARM64. Use the aarch64 variant instead:
>
> - **Download URL:** `https://cdn.azul.com/zulu/bin/zulu21.40.17-ca-jdk21.0.6-linux_aarch64.tar.gz`
> - **Subdirectory of extracted archive:** `zulu21.40.17-ca-jdk21.0.6-linux_aarch64`

> **Note:** Jenkins will download and install these tools the first time a job uses them. The first build will take longer because of this one-time setup.

---

## Part 3: Creating Your First Jenkins Job

### Task 3.1: Create a Folder and Freestyle Project

**Why use folders?** Folders help organize jobs, especially when you have multiple projects or teams. They work like directories in a file system.

**Steps:**

1. Go to Jenkins Dashboard
2. Click "New Item"
3. Enter name `ProductionEngineering`, select "Folder", click "OK"
4. Save with default settings
5. Inside the folder, click "New Item" again
6. Enter name `build-application`, select "Freestyle project", click "OK"

### Task 3.2: Configure Source Code Management

In the `build-application` job configuration:

1. Scroll to "Source Code Management"
2. Select "Git"
3. Configure:
  - **Repository URL:** `https://github.com/YOUR-ORG/service.git` (replace with your fork's URL)
  - **Branches to build:** Change `*/master` to `*/jenkins`

**What this does:** Jenkins will clone your repository and check out the `jenkins` branch before every build. This is how Jenkins gets your latest code.

### Task 3.3: Add Build Steps

Still in the job configuration:

1. Scroll to "Build Steps"
2. Click "Add build step" → "Invoke Gradle script"
3. Configure:
  - Select "Invoke Gradle" (not "Use Gradle Wrapper")
  - **Gradle Version:** Select `gradle-8` (the one you configured earlier)
  - **Tasks:** `clean build`

**What `clean build` does:**

- `clean` — Removes previous build artifacts (ensures a fresh build)
- `build` — Compiles code, runs unit tests, and packages the application into a JAR file

1. Click "Save"

### Task 3.4: Run and Verify the Build

1. Click "Build Now" in the left sidebar
2. A new build appears in the "Build History" section (bottom-left)
3. Click on the build number (e.g., `#1`) to see details
4. Click "Console Output" to see the full build log

**Expected output (first build):**

The first build takes several minutes because Jenkins is:

1. Downloading and installing Gradle 8.13
2. Downloading and installing JDK 21
3. Cloning your repository
4. Downloading all Gradle dependencies
5. Compiling your code
6. Running unit tests
7. Packaging the JAR

The console output should end with:

```
BUILD SUCCESSFUL in Xs
...
Finished: SUCCESS
```

**Exercise:**

1. Read through the console output to understand what Jenkins did
2. Find where Gradle was installed
3. Find where your tests ran and how many passed
4. Trigger a second build — notice how much faster it is (tools and dependencies are cached)

**Troubleshooting: Common Build Failures (Click to expand)**

**Repository not found:**

- Verify the repository URL is correct
- For private repos, you'll need to add credentials (covered in Part 6)

**Branch not found:**

- Ensure you've pushed the `jenkins` branch: `git push origin jenkins`
- Check that the branch name matches exactly (case-sensitive)

**Gradle build fails:**

- Check console output for specific error messages
- Ensure your code compiles locally with `./gradlew clean build`
- Try `clean build -x test` to skip tests temporarily

**Out of memory:**

- Add to Jenkins job: Build Environment → Inject environment variables → `GRADLE_OPTS=-Xmx2048m`

---

## Part 4: Docker Image Versioning

### Task 4.1: Understanding Semantic Versioning

Before we build Docker images, we need a versioning strategy. **Semantic Versioning (SemVer)** is the industry standard format: `MAJOR.MINOR.PATCH`.

```
    1.2.3
    │ │ │
    │ │ └── PATCH: Bug fixes, backwards compatible
    │ └──── MINOR: New features, backwards compatible
    └────── MAJOR: Breaking changes
```

**When to increment each number:**


| Version Change            | When                               | Example                                       |
| ------------------------- | ---------------------------------- | --------------------------------------------- |
| **MAJOR** (1.0.0 → 2.0.0) | Breaking API changes               | Removing an endpoint, changing request format |
| **MINOR** (1.0.0 → 1.1.0) | New features, backwards compatible | Adding a new endpoint                         |
| **PATCH** (1.0.0 → 1.0.1) | Bug fixes, backwards compatible    | Fixing a null pointer exception               |


**Real-world examples:**

- `1.0.0` → Initial release
- `1.1.0` → Added search functionality
- `1.1.1` → Fixed search returning duplicates
- `2.0.0` → Redesigned API (breaking change)

### Task 4.2: Creating Git Tags

Git tags mark specific commits with a version number. They act as release markers in your repository.

**Create your first tag:**

```bash
git tag 1.0.0
git push --tags
```

**Verify the tag:**

```bash
# List all tags
git tag

# Show tag details
git show 1.0.0
```

You should also see `1.0.0` under "Tags" in your GitHub repository page.

**Exercise:**

Navigate to your repository on GitHub. Click on "Tags" (next to "Branches" dropdown). Verify that `1.0.0` appears. Click on it to see which commit it points to.

### Task 4.3: Automated Version Bumping in Jenkins

Now let's configure Jenkins to automatically determine the next version and build a Docker image with that tag.

Go to your `build-application` job → "Configure" → "Build Steps" → "Add build step" → "Execute shell":

```bash
# Fetch all tags from remote
git fetch --tags

# Extract version components from the latest tag
# sort -V sorts by version number (1.2.0 < 1.10.0)
# tail -1 gets the last (highest) version
export MAJOR_VERSION=$(git tag | sort -V | tail -1 | cut -d . -f 1)
export MINOR_VERSION=$(git tag | sort -V | tail -1 | cut -d . -f 2)
export PATCH_VERSION=$(git tag | sort -V | tail -1 | cut -d . -f 3)

# Increment the minor version for the new build
export NEW_MINOR_VERSION=$((MINOR_VERSION + 1))

# Construct the new image version string
export IMAGE_VERSION=$MAJOR_VERSION.$NEW_MINOR_VERSION.$PATCH_VERSION

echo "Current tag: $MAJOR_VERSION.$MINOR_VERSION.$PATCH_VERSION"
echo "Building image version: $IMAGE_VERSION"

# Build a Docker image with the new version tag
docker build -t prod-eng-img:$IMAGE_VERSION -f /Dockerfile .
```

**Line-by-line explanation:**


| Line                                   | Purpose                                                 |
| -------------------------------------- | ------------------------------------------------------- |
| `git fetch --tags`                     | Ensures Jenkins has all tags from the remote repository |
| `git tag                               | sort -V                                                 |
| `cut -d . -f 1`                        | Extracts the first field using `.` as delimiter (MAJOR) |
| `cut -d . -f 2`                        | Extracts the second field (MINOR)                       |
| `cut -d . -f 3`                        | Extracts the third field (PATCH)                        |
| `$((MINOR_VERSION + 1))`               | Bash arithmetic to increment the minor version          |
| `docker build -t ... -f /Dockerfile .` | Builds a Docker image with the version tag              |


Run the Jenkins job again. It should finish with `SUCCESS` and produce a tagged Docker image.

---

## Part 5: Publishing to Docker Hub

### Task 5.1: Setting Up Docker Hub

**What is Docker Hub?** Docker Hub is a cloud-based registry for Docker images — think of it as "GitHub for Docker images." You push images to Docker Hub so they can be pulled by any machine that needs to deploy your application.

**Steps:**

1. Go to [hub.docker.com](https://hub.docker.com) and create a free account
2. Note your username (it will be used in image names)
3. Optionally, create a repository named `prod-eng-img` (Docker Hub will create it automatically on first push if you don't)

### Task 5.2: Update the Build Script

Modify the "Execute shell" build step in your Jenkins job to include Docker Hub publishing:

```bash
git fetch --tags

export MAJOR_VERSION=$(git tag | sort -V | tail -1 | cut -d . -f 1)
export MINOR_VERSION=$(git tag | sort -V | tail -1 | cut -d . -f 2)
export PATCH_VERSION=$(git tag | sort -V | tail -1 | cut -d . -f 3)
export NEW_MINOR_VERSION=$((MINOR_VERSION + 1))
export IMAGE_VERSION=$MAJOR_VERSION.$NEW_MINOR_VERSION.$PATCH_VERSION

echo "Building image version: $IMAGE_VERSION"

# Build with your Docker Hub username as prefix
docker build -t YOUR_DOCKERHUB_USERNAME/prod-eng-img:$IMAGE_VERSION -f /Dockerfile .

# Log in to Docker Hub
# WARNING: Plain text password here is temporary — we fix this with Jenkinsfile credentials below
docker login docker.io -u YOUR_DOCKERHUB_USERNAME -p YOUR_DOCKERHUB_PASSWORD

# Push the image to Docker Hub
docker push YOUR_DOCKERHUB_USERNAME/prod-eng-img:$IMAGE_VERSION
```

Replace `YOUR_DOCKERHUB_USERNAME` and `YOUR_DOCKERHUB_PASSWORD` with your actual credentials.

> **Security warning:** Storing passwords in plain text in a build script is a bad practice. We'll fix this in Part 6 using Jenkins credentials management. This is temporary to demonstrate the concept.

### Task 5.3: Verify the Push

1. Run the Jenkins job ("Build Now")docker
2. Check the console output for successful login and push
3. Go to [Docker Hub](https://hub.docker.com/repositories) and verify your image appears with the correct version tag

**Exercise:**

Browse your Docker Hub repository. Click on the image tag. Note the image size, architecture, and creation timestamp. These details help verify that the correct image was built and pushed.

---

## Part 6: Pipeline as Code with Jenkinsfile

### Task 6.1: Why Pipeline as Code?

So far, you've configured your Jenkins job through the web UI. This has several drawbacks:

- **Not version controlled** — if someone changes the job configuration, there's no history
- **Not reviewable** — team members can't review changes via pull requests
- **Not portable** — recreating the job on another Jenkins instance requires manual work
- **Not scalable** — complex pipelines become unwieldy in the UI

**Pipeline as Code** solves these problems by defining your entire CI pipeline in a `Jenkinsfile` — a text file committed to your repository alongside your source code.

**Benefits:**


| Benefit                | Description                                                  |
| ---------------------- | ------------------------------------------------------------ |
| **Version controlled** | Pipeline changes are tracked in Git history                  |
| **Code reviewable**    | Pipeline changes go through the same PR process as code      |
| **Portable**           | Move to a new Jenkins instance by simply scanning your repo  |
| **Self-documenting**   | Anyone can read the Jenkinsfile to understand the CI process |
| **Branch-specific**    | Different branches can have different pipelines              |


### Task 6.2: Store Credentials Securely

Before writing the Jenkinsfile, let's store sensitive credentials properly in Jenkins instead of hardcoding them.

Go to "Manage Jenkins" → "Credentials" → "(global)" → "Add Credentials":

**1. Docker Hub credentials:**


| Field       | Value                    |
| ----------- | ------------------------ |
| Kind        | Username with password   |
| Username    | Your Docker Hub username |
| Password    | Your Docker Hub password |
| ID          | `docker_password`        |
| Description | Docker Hub credentials   |


**2. GitHub Personal Access Token:**

First, generate a token:

1. Go to [GitHub Settings → Developer settings → Personal Access Tokens → Tokens (classic)](https://github.com/settings/tokens)
2. Click "Generate new token (classic)"
3. Select scopes: `repo` (full control of private repositories)
4. Copy the generated token

Then add it to Jenkins:


| Field       | Value                        |
| ----------- | ---------------------------- |
| Kind        | Username with password       |
| Username    | Your GitHub username         |
| Password    | Your GitHub token            |
| ID          | `github_token`               |
| Description | GitHub Personal Access Token |


> **Why "Username with password" instead of "Secret text"?** The GitHub Organization Folder plugin requires credentials of type "Username with password" to authenticate with the GitHub API when scanning for repositories. If you store the token as "Secret text", the Organization Folder configuration won't be able to select it in the credentials dropdown.

### Task 6.3: Understanding the Jenkinsfile

The project includes a starter Jenkinsfile at `infrastructure/Jenkinsfile`. Let's expand it into a complete CI pipeline.

Update the file with the following content:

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
                sh 'docker build -t $DOCKER_HUB_USERNAME/prod-eng-img:$IMAGE_TAG .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh '''
                    echo $DOCKER_PASSWORD_PSW | docker login -u $DOCKER_HUB_USERNAME --password-stdin
                    docker push $DOCKER_HUB_USERNAME/prod-eng-img:$IMAGE_TAG
                '''
            }
        }

        stage('Tag Release') {
            steps {
                sh '''
                    git tag $IMAGE_TAG
                    git push https://$GITHUB_TOKEN_PSW@github.com/YOUR-ORG/service.git $IMAGE_TAG
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout'
        }
    }
}
```

Replace `YOUR_DOCKERHUB_USERNAME` and `YOUR-ORG/service.git` with your actual values.

**Let's break down each section:**

**Jenkinsfile Section-by-Section Explanation (Click to expand)**

`**pipeline { agent any }`**

- `pipeline` — Defines this as a Declarative Pipeline (as opposed to Scripted Pipeline)
- `agent any` — Run the pipeline on any available Jenkins agent/executor

`**tools { ... }`**

- Tells Jenkins which pre-configured tools this pipeline needs
- Jenkins will install them if not already available
- Names must match what you configured in "Manage Jenkins" → "Tools"

`**environment { ... }`**

- Defines environment variables available to all stages
- `credentials('docker_password')` — Securely retrieves the credential you stored earlier
- `credentials('github_token')` — For "Username with password" credentials, Jenkins automatically creates three variables: `GITHUB_TOKEN` (as `username:password`), `GITHUB_TOKEN_USR` (username), and `GITHUB_TOKEN_PSW` (password/token). We use `GITHUB_TOKEN_PSW` in the `git push` URL.
- The credential values are masked in console output (shown as `**`**)

`**stage('Build')` and `stage('Test')**`

- `sh './gradlew clean build'` — Runs Gradle to compile and package
- `sh './gradlew test'` — Runs unit tests
- If any stage fails, the pipeline stops and is marked as FAILED

`**stage('Version & Tag')**`

- Uses `script { }` block for more complex Groovy logic
- `returnStdout: true` — Captures shell command output into a Groovy variable
- `.trim()` — Removes whitespace/newlines from captured output
- `.toInteger()` — Converts string to integer for arithmetic

`**stage('Build Docker Image')**`

- Builds a Docker image using the version tag calculated in the previous stage
- `$DOCKER_HUB_USERNAME/prod-eng-img:$IMAGE_TAG` — Image name format: `username/repository:tag`
- Uses single quotes so shell variables are expanded by the shell, not Groovy

`**stage('Push to Docker Hub')**`

- Uses single quotes (`'''`) to avoid Groovy string interpolation of secrets (Jenkins warns about this as a security risk with double quotes)
- `$DOCKER_PASSWORD_PSW` — The password portion of the "Username with password" credential (not `$DOCKER_PASSWORD`, which contains `username:password`)
- `--password-stdin` — More secure than `-p` flag (doesn't show password in process list)
- `docker push` — Uploads the image to Docker Hub

`**stage('Tag Release')**`

- Creates a new Git tag with the version number
- `$GITHUB_TOKEN_PSW` — The token portion of the "Username with password" credential
- Pushes the tag to GitHub using the personal access token for authentication
- This means every successful build creates a corresponding Git tag

`**post { always { ... } }**`

- `post` — Actions to run after the pipeline completes
- `always` — Runs regardless of whether the pipeline succeeded or failed
- `docker logout` — Cleans up Docker Hub authentication

### Task 6.4: Commit and Push the Jenkinsfile

```bash
git add infrastructure/Jenkinsfile
git commit -m "[CI] Add Jenkinsfile with complete pipeline"
git push origin jenkins
```

### Task 6.5: Create Organization Folder

An **Organization Folder** is a Jenkins feature that automatically discovers repositories and branches that contain a Jenkinsfile. Instead of manually creating a job for each repository, Jenkins scans your GitHub organization and creates jobs automatically.

**Why use Organization Folders?**

- Automatic discovery of new repositories and branches
- No manual job creation needed
- Jenkinsfile changes are picked up automatically
- Clean organization of jobs by repository and branch

**Steps:**

1. Go to Jenkins Dashboard → "New Item"
2. Enter your GitHub organization name, select "Organization Folder", click "OK"
3. Under "Projects" → Select "GitHub Organization"
4. Configure:
  - **Owner:** Your GitHub organization name
  - **Credentials:** Select the `github_token` credential you created earlier
5. Under "Project Recognizers" → "Script Path":
  - Set to `infrastructure/Jenkinsfile` (this is where your Jenkinsfile lives)
6. Click "Save"

**Filtering (if needed):**

If the organization has multiple repositories and you only want to scan your service repo:

1. Under "Behaviours" → Click "Add" → "Filter by name (with regular expression)"
2. In the repository filter regex: `.*service` (matches only repos containing "service")

Click "Scan Organization Now" and verify:

- Your repository is discovered
- The `jenkins` branch is found
- A pipeline job is created and starts running

**Exercise:**

1. Watch the pipeline execute in the Jenkins Blue Ocean view (if available) or the classic pipeline view
2. Click on each stage to see its console output
3. Verify the Docker image appears on Docker Hub with the correct version tag
4. Check your GitHub repository for the new Git tag

**Troubleshooting: Organization Folder Issues (Click to expand)**

**"API rate limit exceeded" error:**
GitHub limits unauthenticated API calls. Ensure you added the `github_token` credential to the Organization Folder configuration, not just globally.

**Repository not discovered:**

- Check the owner name matches your GitHub organization exactly (case-sensitive)
- Verify the token has `repo` scope
- Check the "Filter by name" regex isn't too restrictive

**Jenkinsfile not found:**

- Verify the "Script Path" is set to `infrastructure/Jenkinsfile`
- Ensure the Jenkinsfile is pushed to the `jenkins` branch

**Pipeline fails at Docker stage:**

- Verify Docker socket is mounted in `docker-compose.yml`
- Check Docker permissions: `docker exec -it service-jenkins-1 docker ps`

---

## Part 7: Verify the Complete Pipeline

### Task 7.1: End-to-End Verification

After the Organization Folder scan completes, verify the full pipeline:

1. **Jenkins:** Go to Organization Folder → your repository → `jenkins` branch. You should see a pipeline view with all stages: Build, Test, Version & Tag, Build Docker Image, Push to Docker Hub, Tag Release.
2. **Docker Hub:** Go to [Docker Hub](https://hub.docker.com/repositories). Your repository should show the new image tag.
3. **GitHub:** Go to your repository → Tags. You should see a new tag matching the image version.

### Task 7.2: Test Automatic Builds

Make a small code change to verify that pushing triggers a new build:

```bash
# Make a small change (e.g., update a comment or add a health log)
git add .
git commit -m "[CI] Test automatic pipeline trigger"
git push origin jenkins
```

Then click "Scan Organization Now" in Jenkins (or wait for the periodic scan) to trigger discovery of the new commit. Verify:

- A new build starts automatically
- The version is incremented correctly
- A new image appears on Docker Hub
- A new tag appears on GitHub

**Exercise:**

Create two small commits and push them. Observe that each push results in:

- A new build in Jenkins
- A new version tag
- A new Docker Hub image

This demonstrates the CI loop: code change → automatic build → automatic test → automatic publish.

---

## Homework Assignment

### Requirements

By the next lab, each team must have:

1. ✅ **Jenkins configured and running**
  - Gradle 8 and JDK 21 configured in Jenkins tools
  - Credentials stored securely (Docker Hub + GitHub token)
2. ✅ **Working Jenkinsfile pipeline**
  - Builds the application
  - Runs unit tests
  - Creates versioned Docker images
  - Pushes images to Docker Hub
  - Creates Git tags
3. ✅ **Organization Folder configured**
  - Automatically discovers your repository
  - Pipeline triggers on code changes
4. ✅ **At least 3 successful builds**
  - Visible on Docker Hub as tagged images
  - Corresponding tags visible on GitHub

### Deliverables

- Jenkinsfile committed to repository
- Docker Hub repository with tagged images
- GitHub repository with corresponding version tags
- Each team member understands the pipeline and can explain each stage

---

## Useful Resources

### Jenkins

- [Jenkins User Documentation](https://www.jenkins.io/doc/book/)
- [Pipeline Syntax Reference](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Using Credentials](https://www.jenkins.io/doc/book/using/using-credentials/)
- [Organization Folders](https://www.jenkins.io/doc/book/pipeline-as-code/#organization-folders)

### Docker

- [Docker Hub Documentation](https://docs.docker.com/docker-hub/)
- [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)
- [Docker Build Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)

### CI/CD

- [Continuous Integration (Martin Fowler)](https://martinfowler.com/articles/continuousIntegration.html)
- [Semantic Versioning](https://semver.org/)
- [CI/CD Best Practices](https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment)

---

**Summary (Click to expand)**

In this lab, you learned:

- Continuous Integration principles and why CI matters
- Setting up and configuring Jenkins in Docker
- Creating freestyle jobs for quick prototyping
- Implementing semantic versioning with Git tags
- Building and publishing Docker images to Docker Hub
- Writing a Jenkinsfile for pipeline-as-code
- Using credentials management for secure secret handling
- Setting up Organization Folders for automatic pipeline discovery

Your CI pipeline now automatically builds, tests, versions, and publishes your application on every code change.

**Next lab:** Continuous Delivery — deploying your application with Docker Compose from the pipeline and introducing Kubernetes.

---

