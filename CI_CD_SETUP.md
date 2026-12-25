# CI/CD Setup Guide

This project uses **GitHub Actions** for Continuous Integration (CI): every push or pull request is built, tested and reported on automatically. See [CI vs CD](#-ci-vs-cd-what-this-repo-covers) for why there is no CD part.

## 📋 Workflows

### 1. **CI/CD Pipeline** (`.github/workflows/ci-cd-github-actions.yml`)

**Triggers:**
- Push to `main` or `develop` branches
- Pull requests to `main` or `develop` branches
- Manual trigger via GitHub Actions UI

**What it does:**
1. ✅ Checks out code
2. ✅ Sets up Java 17
3. ✅ Caches Maven dependencies
4. ✅ Installs Playwright browsers
5. ✅ Runs tests in headless mode
6. ✅ Generates Allure reports
7. ✅ Uploads test results and reports as artifacts
8. ✅ Publishes test results as comments on PRs
9. ✅ Deploys Allure report to GitHub Pages (main branch only)

### 2. **Nightly Tests** (`.github/workflows/nightly-tests.yml`)

**Triggers:**
- Daily at 2:00 AM UTC
- Manual trigger via GitHub Actions UI

**What it does:**
- Runs full test suite nightly
- Generates and stores reports for 90 days
- Useful for regression testing

## 🚀 Setup Instructions

### Step 1: Enable GitHub Pages (for Allure Reports)

1. Go to your repository on GitHub
2. Click **Settings** → **Pages**
3. Under **Source**, select:
   - **Source**: `gh-pages` branch
   - **Folder**: `/ (root)`
4. Click **Save**

### Step 2: Push the Workflow Files

```bash
git add .github/workflows/
git add src/test/java/PlayWrightTest.java
git commit -m "Add CI/CD workflows with GitHub Actions"
git push origin main
```

### Step 3: Verify CI/CD is Working

1. Go to your repository on GitHub
2. Click the **Actions** tab
3. You should see the workflow running
4. Click on a workflow run to see details

## 📊 Viewing Results

### Test Results
- **GitHub Actions**: Go to **Actions** tab → Click on a workflow run
- **Artifacts**: Download from the workflow run page
- **PR Comments**: Test results are automatically posted on Pull Requests

### Allure Reports
- **GitHub Pages**: `https://<username>.github.io/<repository-name>/allure-report/`
- **Artifacts**: Download from workflow run page

## 🔧 Configuration

### Environment Variables

The CI/CD pipeline uses these environment variables:

- `HEADLESS=true` - Runs browser in headless mode (required for CI)

### Customization

You can customize the workflows by editing:
- `.github/workflows/ci-cd-github-actions.yml` - Main CI/CD pipeline
- `.github/workflows/nightly-tests.yml` - Nightly test schedule

### Common Customizations

#### Change Java Version
```yaml
java-version: [17, 21]  # Test on multiple Java versions
```

#### Change Test Schedule
```yaml
schedule:
  - cron: '0 2 * * *'  # Daily at 2 AM UTC
  - cron: '0 0 * * 0'  # Weekly on Sunday
```

#### Add More Browsers
```yaml
- name: Install Playwright browsers
  run: |
    npx playwright install --with-deps chromium firefox webkit
```

#### Run Tests in Parallel
```yaml
strategy:
  matrix:
    browser: [chromium, firefox, webkit]
```

## 📦 Artifacts

The CI/CD pipeline generates and stores:

1. **Allure Results** (`target/allure-results/`)
   - JSON test results
   - Retained for 30 days

2. **Allure Report** (`target/site/allure-maven-plugin/`)
   - HTML report
   - Retained for 30 days
   - Published to GitHub Pages (main branch)

3. **Test Results** (`target/surefire-reports/`)
   - XML test results
   - Retained for 30 days

## 🔍 Monitoring

### Workflow Status Badge

Add this to your README.md:

```markdown
![CI/CD](https://github.com/<username>/<repository>/workflows/CI/CD%20Pipeline/badge.svg)
```

### Notifications

GitHub will notify you:
- ✅ When workflows succeed
- ❌ When workflows fail
- 📧 Via email (if configured in GitHub settings)

## 🐛 Troubleshooting

### Tests Fail in CI but Pass Locally

1. **Check headless mode**: CI runs in headless mode
2. **Check timeouts**: CI might be slower
3. **Check environment**: CI uses Ubuntu, not macOS

### Playwright Browsers Not Installing

The workflow uses `continue-on-error: true` for browser installation.
Playwright Java will download browsers automatically on first test run.

### GitHub Pages Not Updating

1. Check if `gh-pages` branch exists
2. Verify GitHub Pages is enabled in Settings
3. Check workflow logs for deployment errors

## 🔄 CI vs CD: what this repo covers

### Why this repo is CI

CI (Continuous Integration) means every code change is checked automatically. This repo's workflow does exactly that on every push or pull request:

1. Checks out the code
2. Sets up Java 17 and builds the project with Maven
3. Installs Chromium
4. Runs the Playwright + TestNG tests
5. Generates the Allure and Extent reports and posts the results on the pull request

Publishing the Allure report to GitHub Pages after a merge into `main` is an automatic deployment, but it deploys **test reports**, not an application. So the workflow is still CI.

### What the CD part is

CD takes an application that has passed CI and releases it to users:

| Stage | What happens | In this repo |
| --- | --- | --- |
| **CI**: Continuous Integration | Build and test every change automatically | ✅ Yes |
| **CD**: Continuous Delivery | Package the app and deploy it to staging; production needs one manual approval | ❌ No |
| **CD**: Continuous Deployment | Deploy the app to production automatically when every check passes | ❌ No |

This repo is a test automation project with no application of its own, so there is nothing to deliver or deploy.

### Who does which part

| Part | Usually owned by | Work involved |
| --- | --- | --- |
| Application code, build and unit tests | Developers | Write the feature, unit tests, and the build |
| Automation tests (this repo) | QA / automation engineers (SDET) | Write UI and API tests, run them in CI, report results, and flag failures |
| CD pipeline: packaging, servers, staging, production release, rollback | Developers and DevOps / platform engineers | Docker images, cloud setup, deployment scripts, environment secrets, monitoring |

A QA automation engineer does not usually build or run the CD part. Their job is the **test stage** inside the pipeline: making sure the tests run reliably and that a failure stops a bad release. That makes them the pipeline's **quality gate**.

### The full flow in a company

```mermaid
flowchart TD
    A[Developer pushes code or opens a PR] --> B[CI: build the app]
    B --> C[CI: unit tests]
    C -->|Fail| X[Stop and notify the developer]
    C -->|Pass| D[CD: package the app, e.g. a Docker image]
    D --> E[CD: deploy to staging]
    E --> F[QA stage: Playwright UI and API tests run against staging]
    F -->|Fail| Y[Stop the release; QA and developers check the reports]
    F -->|Pass| G{Delivery or deployment?}
    G -->|Continuous Delivery| H[Manual approval, then release to production]
    G -->|Continuous Deployment| I[Release to production automatically]
    H --> J[Monitor production; roll back if needed]
    I --> J
```

| Step | Who sets it up | What happens |
| --- | --- | --- |
| 1. Push or PR | Developer | The pipeline starts automatically |
| 2. Build and unit tests (CI) | Developer | Compiles the app and runs fast code-level tests |
| 3. Package and deploy to staging (CD) | Developer / DevOps | Builds the app image and puts it on a test server |
| 4. Automation tests on staging | **QA automation engineer** | Tests like the ones in this repo run against the real app on staging |
| 5. Release to production (CD) | Developer / DevOps | Done automatically or after an approval, but only if step 4 passes |
| 6. Monitor and roll back | DevOps / developers | Watch production and undo a bad release |

In this repo, only step 4 is built: the tests run against public websites (Google, Amazon) instead of a company's staging server.

## 🧰 Tools in the CD part

Each tool does one job in the pipeline. Jenkins (or GitHub Actions) runs the steps in order, and the other tools are what those steps call.

| Tool | What it is | Its job in CD | CI or CD? |
| --- | --- | --- | --- |
| **Jenkins** / GitHub Actions | Pipeline runner (orchestrator) | Runs every stage in order: build, test, package, deploy, and stops when a stage fails | Both |
| **Docker** | Packages an app with everything it needs into an *image* | Builds the app image once, so the same image runs on staging and production | CD (packaging) |
| **Docker registry** (Docker Hub, AWS ECR) | Storage for images | Keeps each version of the image, tagged by build number | CD |
| **Kubernetes** (K8s; on AWS, EKS) | Runs and manages many containers | Starts the new version, rolls it out gradually, restarts crashed containers, scales up under load, rolls back | CD (deployment) |
| **AWS** (or Azure, GCP) | Cloud: servers, network, databases | Provides the machines that staging and production run on | CD (infrastructure) |
| **New Relic** (or Datadog, Grafana) | Monitoring / observability | Watches production after release: errors, response time, CPU; raises alerts that can trigger a rollback | After CD (monitoring) |

New Relic is part of the delivery cycle, but it deploys nothing. It is the **feedback** step after a release: it shows whether the new version is healthy in production.

### How they work together

```mermaid
flowchart TD
    A[Developer merges code into main] --> B[Jenkins pipeline starts]
    B --> C[Build and unit tests]
    C --> D[Docker: build the app image]
    D --> E[Push the image to a registry such as AWS ECR]
    E --> F[Kubernetes on AWS: deploy the image to staging]
    F --> G[QA: Playwright tests run against staging]
    G -->|Fail| X[Pipeline stops; nothing goes to production]
    G -->|Pass| H[Approval, or automatic]
    H --> I[Kubernetes on AWS: rolling update to production]
    I --> J[New Relic: monitor errors and response time]
    J -->|Problems| K[Alert; Kubernetes rolls back to the previous image]
    J -->|Healthy| L[Release done]
```

### What a Jenkins CD pipeline looks like

A simplified `Jenkinsfile`. The `Playwright tests` stage is the part a QA automation engineer owns; DevOps and developers own the rest.

```groovy
pipeline {
    agent any
    environment {
        IMAGE = "123456789.dkr.ecr.us-east-1.amazonaws.com/shop-app:${BUILD_NUMBER}"
    }
    stages {
        stage('Build and unit tests') {               // CI - developers
            steps { sh 'mvn clean package' }
        }
        stage('Docker image') {                       // CD - DevOps
            steps {
                sh "docker build -t ${IMAGE} ."
                sh "docker push ${IMAGE}"             // to AWS ECR
            }
        }
        stage('Deploy to staging') {                  // CD - DevOps
            steps { sh "kubectl -n staging set image deployment/shop-app app=${IMAGE}" }
        }
        stage('Playwright tests') {                   // QA automation engineer
            steps { sh 'mvn test -DbaseUrl=https://staging.shop.example.com' }
            post { always { allure results: [[path: 'target/allure-results']] } }
        }
        stage('Approve release') {                    // Continuous Delivery only
            steps { input message: 'Deploy to production?' }
        }
        stage('Deploy to production') {              // CD - DevOps
            steps {
                sh "kubectl -n production set image deployment/shop-app app=${IMAGE}"
                sh 'kubectl -n production rollout status deployment/shop-app'
            }
        }
    }
    post {
        failure { echo 'Pipeline failed: notify the team (Slack, email)' }
    }
}
```

- Remove the `Approve release` stage and this becomes **Continuous Deployment**.
- New Relic is not a stage here. Its agent runs inside the app in production and reports to the New Relic dashboard. Some teams add a step that sends New Relic a "deployment marker", so a spike in errors can be tied to a release.

### Who uses which tool

| Role | Tools they mostly use |
| --- | --- |
| Developer | Git, Maven or npm, unit test tools, sometimes the Dockerfile |
| QA automation engineer | Playwright or Selenium, TestNG, Allure, the test stage in Jenkins or GitHub Actions |
| DevOps / platform engineer | Jenkins setup, Docker, Kubernetes, AWS, Terraform, New Relic alerts |

What QA needs to know about the CD tools: which **staging URL** to test, how the test stage **blocks** a release, and how to read New Relic or logs when a test fails because of the environment rather than the code.

## 🐙 Argo CD and how images reach pods

Docker does not deploy anything to pods. Docker **builds** the image and **pushes** it to a registry. Kubernetes **pulls** the image and runs it in pods. **Argo CD** decides *which* image version Kubernetes runs, by reading it from Git.

### Who does what

| Piece | What it does | Who manages it |
| --- | --- | --- |
| **Docker** | Builds the app image (`docker build`) and pushes it to a registry | Developers write the `Dockerfile`; the CI pipeline runs the build |
| **Registry** (AWS ECR, Docker Hub) | Stores image versions, e.g. `shop-app:1.4.2` | DevOps |
| **GitOps repo** | Kubernetes YAML files (often Helm charts), e.g. "run `shop-app:1.4.2` with 3 copies" | DevOps writes them; CI or a developer updates the image tag |
| **Argo CD** | Runs **inside** the Kubernetes cluster, watches the GitOps repo, and makes the cluster match it | DevOps / platform team installs and maintains it |
| **Kubernetes** (on AWS: EKS) | Creates pods, places them on servers (nodes), restarts them if they crash | Platform team |
| **Pods** | Where the app runs, as containers started from the image | Kubernetes creates and manages them automatically; nobody starts pods by hand |

### Full flow: from code to a running pod

```mermaid
flowchart TD
    A[Developer merges code] --> B[CI: Jenkins or GitHub Actions builds and tests the app]
    B --> C[docker build: image shop-app:1.4.2]
    C --> D[docker push: image stored in AWS ECR]
    D --> E[CI updates the image tag in the GitOps repo: 1.4.1 to 1.4.2]
    E --> F[Argo CD sees Git changed: status OutOfSync]
    F --> G[Argo CD syncs: sends the new Deployment YAML to Kubernetes]
    G --> H[Kubernetes creates new pods: rolling update]
    H --> I[Scheduler picks a node for each pod]
    I --> J[kubelet on the node tells containerd to pull shop-app:1.4.2 from ECR and start it]
    J --> K[Health checks pass: old 1.4.1 pods removed. Argo CD shows Synced and Healthy]
    K --> L[New Relic monitors the new version]
    L -->|Problem| M[git revert the tag, or roll back in Argo CD: old version synced back]
```

1. **CI builds the image.** After the tests pass, `docker build` creates `shop-app:1.4.2` and `docker push` stores it in ECR.
2. **CI updates Git.** The image tag in the GitOps repo changes from `1.4.1` to `1.4.2`. This commit is the "deploy" request.
3. **Argo CD syncs.** It notices that Git and the cluster differ (OutOfSync) and applies the new Deployment YAML to Kubernetes.
4. **Kubernetes rolls out the pods.** The Deployment creates new pods. The scheduler places each one on a node, and the **kubelet** on that node has the container runtime (**containerd**) pull the image from ECR and start it.
5. **Old pods are removed.** Once the new pods pass their health checks, the `1.4.1` pods are stopped, with no downtime. Argo CD shows **Synced** and **Healthy**.
6. **Monitor and roll back.** New Relic watches the new version. If it misbehaves, reverting the tag in Git (or one click in Argo CD) brings back the old version.

### Jenkins deploying vs Argo CD

| | Jenkins with `kubectl` (push model) | Argo CD (pull model, "GitOps") |
| --- | --- | --- |
| Who changes the cluster | Jenkins logs in and pushes changes | Argo CD, from inside the cluster, pulls from Git |
| Source of truth | Whatever Jenkins last ran | The Git repo |
| Manual changes in the cluster | Go unnoticed | Flagged as OutOfSync and can be undone automatically |
| Rollback | Re-run an old pipeline build | `git revert`, or one click in Argo CD |
| Common setup | Jenkins does both CI and CD | Jenkins or GitHub Actions does **CI**; Argo CD does **CD** |

### Where QA fits

- Argo CD can run a **PostSync hook**: a Kubernetes job that starts after a deployment finishes. Teams often use it for smoke tests, such as a Playwright suite, against the newly deployed version.
- Otherwise, the pipeline waits until Argo CD reports **Synced and Healthy**, then runs the Playwright tests against staging. The production tag is updated only after they pass.
- QA reads Argo CD's status (which version is deployed, whether it is Healthy) but does not manage Argo CD.

## 📚 Additional Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Playwright CI/CD Guide](https://playwright.dev/java/docs/ci)
- [Allure Reporting](https://docs.qameta.io/allure/)

## 🎯 Next Steps

1. ✅ Push workflow files to GitHub
2. ✅ Enable GitHub Pages
3. ✅ Monitor first workflow run
4. ✅ Customize workflows as needed
5. ✅ Add status badges to README

