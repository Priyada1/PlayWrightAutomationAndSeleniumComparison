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

