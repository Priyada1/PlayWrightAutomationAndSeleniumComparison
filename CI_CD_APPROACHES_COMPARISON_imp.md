# CI/CD Approaches Comparison

## 📊 Three Different Ways to Set Up CI/CD

This document explains the differences between three popular CI/CD setup approaches:

1. **Jenkins Freestyle Project** (UI-based configuration)
2. **Jenkins Pipeline from SCM** (Jenkinsfile in repository)
3. **GitHub Actions** (Workflow files in repository)

---

## 1️⃣ Jenkins Freestyle Project (UI-Based)

### **What is it?**
A traditional Jenkins approach where you configure everything through the Jenkins web UI. No code files needed.

### **How it works:**
```
Developer → Jenkins UI → Configure Job → Save → Run
```

### **Setup Process:**
1. Go to Jenkins Dashboard
2. Click "New Item"
3. Select "Freestyle project"
4. Configure in UI:
   - Source Code Management (Git URL, branch)
   - Build triggers (polling, webhooks)
   - Build steps (Maven commands, shell scripts)
   - Post-build actions (test reports, artifacts)
5. Save and run

### **Example Configuration:**
```
Jenkins UI Configuration:
├── Source Code Management
│   ├── Git
│   ├── Repository URL: https://github.com/user/repo.git
│   └── Branch: */main
├── Build Triggers
│   └── Poll SCM: H/5 * * * *
├── Build
│   └── Execute shell: mvn clean test
└── Post-build Actions
    ├── Publish JUnit test results
    └── Archive artifacts
```

### **Pros:**
✅ **Easy to start** - No coding required  
✅ **Visual configuration** - Point and click interface  
✅ **Quick setup** - Can be configured in minutes  
✅ **Good for beginners** - No need to learn Groovy/YAML  
✅ **Flexible** - Can configure complex workflows in UI  

### **Cons:**
❌ **Not version controlled** - Configuration stored only in Jenkins  
❌ **Manual updates** - Must update in UI for each change  
❌ **No code review** - Changes can't be reviewed via PR  
❌ **Hard to replicate** - Difficult to recreate on another Jenkins instance  
❌ **No "Pipeline as Code"** - Configuration not in repository  
❌ **Limited collaboration** - Only Jenkins admins can modify  

### **Best For:**
- Quick prototypes
- Simple, one-off builds
- Teams new to CI/CD
- Non-technical users
- Temporary or experimental projects

---

## 🛠️ Jenkins Freestyle UI Setup: Java Project vs Playwright Project

Step-by-step setup on a local Mac (Apple chip) Jenkins, for:
- **Java project**: Selenium + TestNG + Maven (`pom.xml`, `testng.xml`)
- **Playwright project**: Playwright + TypeScript + npm (`package.json`, `playwright.config.ts`), e.g. `Playwright-typescripts-prep-2026`

### **Step 1: Install Jenkins (one time)**
```bash
# Install Homebrew if `brew` is "command not found"
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"

# Install and start Jenkins LTS (also installs the Java it needs)
brew install jenkins-lts
brew services start jenkins-lts

# Unlock password for http://localhost:8080
cat ~/.jenkins/secrets/initialAdminPassword
```
Then: **Install suggested plugins** → **create your own admin user** (easier than the random `admin` password) → keep URL `http://localhost:8080/`.

### **Step 2: Install the build tool for your project**

| | Java project | Playwright project |
|---|---|---|
| Tool needed | Maven | Node.js + npm |
| Install | `brew install maven` | `brew install node` (or nodejs.org installer) |
| Check location | `which mvn` → usually `/opt/homebrew/bin/mvn` | `which node npm` → e.g. `/usr/local/bin/node` |

⚠️ **Important:** Jenkins runs as a background service with a short PATH (`/usr/bin:/bin:/usr/sbin:/sbin`). It does **not** read `~/.zshrc`, so `mvn` / `npm` give **"command not found"** unless you add their folder to PATH in the build step (Step 4).

### **Step 3: Create the job**
1. Jenkins Dashboard → **New Item**
2. Name it (e.g. `Test-Jenkins-UI`) → select **Freestyle project** → **OK**
3. **Source Code Management** → **Git**
   - Repository URL: `https://github.com/<user>/<repo>` (public repo = no credentials)
   - Branch Specifier: `*/main` (must match the repo's default branch)
4. **Triggers** (optional) → **Poll SCM**: `H/5 * * * *` = check GitHub every 5 minutes, build only when there's a new commit

### **Step 4: Build step (Execute shell)**

**Java project (Maven + TestNG):**
```bash
export PATH=/opt/homebrew/bin:$PATH
mvn clean test
```
- `testng.xml` **is required** here: Surefire runs it via `<suiteXmlFile>` in `pom.xml`
- Alternative: **Invoke top-level Maven targets** → Goals: `clean test` (after adding Maven in Manage Jenkins → Tools)

**Playwright project (TypeScript + npm):**
```bash
export PATH=/usr/local/bin:/opt/homebrew/bin:$PATH
export CI=true
npm ci
npx playwright install chromium
PLAYWRIGHT_JUNIT_OUTPUT_NAME=results.xml npx playwright test --reporter=line,junit,html
```
- `testng.xml` / `pom.xml` are **NOT needed**: `playwright.config.ts` does that job
- `CI=true` turns on CI settings in `playwright.config.ts` (retries, no slowMo, `forbidOnly`)
- `npm ci` installs exactly what's in `package-lock.json` → always push **both** `package.json` and `package-lock.json`
- The `junit` reporter creates `results.xml` so Jenkins can show test results

### **Step 5: Post-build Actions**

| Action | Java project | Playwright project |
|---|---|---|
| **Publish JUnit test result report** → Test report XMLs | `target/surefire-reports/*.xml` | `results.xml` |
| **Archive the artifacts** → Files to archive | `target/surefire-reports/**` | `playwright-report/**` |

⚠️ Never leave **Test report XMLs** empty: Jenkins then tries to parse every file (e.g. `GIT_NOTES.md`) and fails with *"Content is not allowed in prolog"*.

### **Step 6: Run it**
- **Save** does not start a build → click **Build Now**
- Check: Build #N → **Console Output** (logs), **Test Result** (from JUnit XML), **Build Artifacts** (reports)

### **Step 7 (optional): Allure report in Jenkins**

**Jenkins side (same for both projects):**
1. Manage Jenkins → Plugins → install **Allure Jenkins Plugin**
2. Manage Jenkins → Tools → **Add Allure Commandline** → name `allure` → ✅ Install automatically → Save
3. Job → Post-build Actions → **Allure Report** → Path (see table)

**Project side:**

| | Java project | Playwright project |
|---|---|---|
| Dependency file | `pom.xml` | `package.json` (no `pom.xml`) |
| Add Allure | `allure-testng` dependency + AspectJ agent in Surefire `argLine` | `npm install -D allure-playwright` → commit + push `package.json` and `package-lock.json` |
| Build command change | None | Add reporter: `--reporter=line,junit,html,allure-playwright` |
| Allure Report path in Jenkins | `target/allure-results` | `allure-results` |

Result: an **Allure Report** link on each build page and a trend chart on the job page.

### **Reports generated (Playwright project)**

| Reporter | Output | Where in Jenkins |
|---|---|---|
| `line` | Live pass/fail lines | Console Output |
| `junit` | `results.xml` | Test Result page + trend chart |
| `html` | `playwright-report/index.html` | Build Artifacts (may look blank inside Jenkins due to CSP → download and open locally, or use `npx playwright show-report`) |
| `allure-playwright` | `allure-results/` | Allure Report link |

### **Common errors and fixes**

| Error in Console Output | Cause | Fix |
|---|---|---|
| `zsh: command not found: brew` | Homebrew not installed | Install Homebrew (Step 1) |
| `mvn: command not found` | Maven not on Jenkins PATH, or Maven command on a Playwright repo | Add `export PATH=/opt/homebrew/bin:$PATH`; use npm commands for Playwright |
| `npm: command not found` | Node not on Jenkins PATH | Run `which npm`, add that folder: `export PATH=/usr/local/bin:$PATH` |
| `Content is not allowed in prolog` | JUnit "Test report XMLs" is empty | Set it to `results.xml` / `target/surefire-reports/*.xml` |
| `No test report files were found` | Tests never ran (an earlier step failed) | Fix the first error in the log; this one goes away |
| `npm ci` lock file out of sync | `package-lock.json` not pushed | Commit and push `package-lock.json` |

### **Quick comparison: Java vs Playwright Jenkins setup**

| | Java (Selenium + TestNG) | Playwright (TypeScript) |
|---|---|---|
| Project config | `pom.xml` + `testng.xml` | `package.json` + `playwright.config.ts` |
| Build command | `mvn clean test` | `npm ci` → `npx playwright install` → `npx playwright test` |
| Browser drivers | Selenium Manager (automatic) | `npx playwright install chromium` |
| JUnit XML | `target/surefire-reports/*.xml` | `results.xml` (via `junit` reporter) |
| Allure results | `target/allure-results` | `allure-results` |
| PATH to add (Mac) | `/opt/homebrew/bin` | `/usr/local/bin` (or wherever `which npm` points) |

---

## 2️⃣ Jenkins Pipeline from SCM (Jenkinsfile)

### **What is it?**
A Jenkins approach where the pipeline definition (`Jenkinsfile`) is stored in your Git repository. Jenkins reads and executes it.

### **How it works:**
```
Developer → Write Jenkinsfile → Push to Git → Jenkins reads Jenkinsfile → Executes pipeline
```

### **Setup Process:**
1. Create `Jenkinsfile` in repository root
2. Write pipeline in Groovy (Declarative or Scripted)
3. Push to Git repository
4. In Jenkins UI:
   - Create "Pipeline" job
   - Select "Pipeline script from SCM"
   - Configure Git repository URL
   - Set script path: `Jenkinsfile`
5. Jenkins automatically reads and executes

### **Example Jenkinsfile:**
```groovy
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }
        
        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
    }
}
```

### **Pros:**
✅ **Version controlled** - Pipeline definition in Git  
✅ **Code review** - Changes go through PR process  
✅ **Automatic updates** - Update Jenkinsfile → Push → Pipeline updates  
✅ **Replicable** - Easy to recreate on any Jenkins instance  
✅ **Collaborative** - Team can review and modify pipeline  
✅ **"Pipeline as Code"** - Infrastructure as code principle  
✅ **Branch-specific** - Different branches can have different pipelines  
✅ **History tracking** - Can see pipeline evolution in Git history  

### **Cons:**
❌ **Requires Groovy knowledge** - Need to learn Jenkinsfile syntax  
❌ **More complex** - Steeper learning curve than Freestyle  
✅ **Jenkins dependency** - Still need Jenkins server  
❌ **Initial setup** - More setup steps than Freestyle  

### **Best For:**
- Production projects
- Teams using Git workflows
- Projects requiring code review
- Long-term maintainability
- Multiple environments
- **Your current setup!** ✅

---

## 3️⃣ GitHub Actions (Workflow Files)

### **What is it?**
GitHub's native CI/CD solution. Workflow definitions (YAML files) are stored in `.github/workflows/` directory in your repository.

### **How it works:**
```
Developer → Write workflow.yml → Push to Git → GitHub automatically runs workflow
```

### **Setup Process:**
1. Create `.github/workflows/` directory in repository
2. Create workflow YAML file (e.g., `ci-cd.yml`)
3. Write workflow in YAML syntax
4. Push to Git repository
5. GitHub automatically detects and runs workflows

### **Example Workflow:**
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: 17
      - run: mvn clean test
```

### **Pros:**
✅ **Native GitHub integration** - Built into GitHub  
✅ **No separate server** - No need to maintain Jenkins  
✅ **Free for public repos** - Unlimited minutes for public repos  
✅ **Version controlled** - Workflows in repository  
✅ **Easy YAML syntax** - Simpler than Groovy  
✅ **Automatic execution** - Runs on push/PR automatically  
✅ **Rich marketplace** - Thousands of pre-built actions  
✅ **Matrix builds** - Easy parallel testing  
✅ **Built-in secrets** - Secure secret management  
✅ **GitHub integration** - Check runs, PR comments, status badges  

### **Cons:**
❌ **GitHub-only** - Tied to GitHub platform  
❌ **Limited minutes** - Free tier has usage limits for private repos  
❌ **Less flexible** - Not as customizable as Jenkins  
❌ **Vendor lock-in** - Harder to migrate away from GitHub  
❌ **Learning curve** - Need to learn YAML and Actions syntax  

### **Best For:**
- GitHub-hosted projects
- Open source projects
- Teams already using GitHub
- Projects wanting zero-maintenance CI/CD
- Modern, cloud-native workflows
- **Your GitHub Actions setup!** ✅

---

## 📊 Side-by-Side Comparison

| Feature | Jenkins Freestyle | Jenkins Pipeline (SCM) | GitHub Actions |
|---------|------------------|----------------------|----------------|
| **Configuration Location** | Jenkins UI | Jenkinsfile in Git | Workflow files in Git |
| **Language** | UI Forms | Groovy | YAML |
| **Version Control** | ❌ No | ✅ Yes | ✅ Yes |
| **Code Review** | ❌ No | ✅ Yes | ✅ Yes |
| **Automatic Updates** | ❌ Manual | ✅ Automatic | ✅ Automatic |
| **Server Required** | ✅ Yes (Jenkins) | ✅ Yes (Jenkins) | ❌ No (GitHub) |
| **Setup Complexity** | 🟢 Easy | 🟡 Medium | 🟢 Easy |
| **Learning Curve** | 🟢 Low | 🟡 Medium | 🟢 Low |
| **Flexibility** | 🟡 Medium | 🟢 High | 🟡 Medium |
| **Cost** | Free (self-hosted) | Free (self-hosted) | Free (public), Paid (private) |
| **Maintenance** | 🔴 High | 🟡 Medium | 🟢 Low |
| **Best For** | Quick setup | Production projects | GitHub projects |

---

## 🔄 Workflow Comparison

### **Jenkins Freestyle:**
```
┌─────────────────────────────────────┐
│  Developer                          │
│    │                                │
│    ├─> Push code to Git            │
│    │                                │
│    └─> Go to Jenkins UI            │
│         │                           │
│         ├─> Configure job manually │
│         ├─> Set build steps        │
│         └─> Save configuration     │
│              │                      │
│              ▼                      │
│         Jenkins executes            │
└─────────────────────────────────────┘
```

### **Jenkins Pipeline (SCM):**
```
┌─────────────────────────────────────┐
│  Developer                          │
│    │                                │
│    ├─> Write Jenkinsfile           │
│    ├─> Push to Git                  │
│    │                                │
│    ▼                                │
│  Git Repository                     │
│    ├── Jenkinsfile ← Pipeline def   │
│    └── Source code                  │
│         │                           │
│         ▼                           │
│  Jenkins                            │
│    ├─> Polls Git (or webhook)       │
│    ├─> Reads Jenkinsfile            │
│    └─> Executes pipeline            │
└─────────────────────────────────────┘
```

### **GitHub Actions:**
```
┌─────────────────────────────────────┐
│  Developer                          │
│    │                                │
│    ├─> Write workflow.yml           │
│    ├─> Push to Git                  │
│    │                                │
│    ▼                                │
│  GitHub Repository                  │
│    ├── .github/workflows/           │
│    │   └── ci-cd.yml                │
│    └── Source code                  │
│         │                           │
│         ▼                           │
│  GitHub Actions                     │
│    ├─> Detects workflow file       │
│    ├─> Runs on push/PR              │
│    └─> Executes workflow            │
└─────────────────────────────────────┘
```

---

## 🎯 Real-World Examples

### **Example 1: Simple Build**

**Jenkins Freestyle:**
- Go to Jenkins UI
- Create new Freestyle project
- Add build step: `mvn clean test`
- Save and run

**Jenkins Pipeline:**
```groovy
pipeline {
    agent any
    stages {
        stage('Test') {
            steps {
                sh 'mvn clean test'
            }
        }
    }
}
```

**GitHub Actions:**
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: mvn clean test
```

### **Example 2: Multi-Stage Pipeline**

**Jenkins Freestyle:**
- Configure multiple build steps in UI
- Add post-build actions
- Complex to manage

**Jenkins Pipeline:**
```groovy
pipeline {
    agent any
    stages {
        stage('Build') { steps { sh 'mvn compile' } }
        stage('Test') { steps { sh 'mvn test' } }
        stage('Deploy') { steps { sh 'mvn deploy' } }
    }
}
```

**GitHub Actions:**
```yaml
jobs:
  build:
    steps:
      - run: mvn compile
  test:
    needs: build
    steps:
      - run: mvn test
  deploy:
    needs: test
    steps:
      - run: mvn deploy
```

---

## 💡 Which One Should You Use?

### **Choose Jenkins Freestyle if:**
- ✅ You're just starting with CI/CD
- ✅ You need a quick, one-time setup
- ✅ You don't have Git workflow in place
- ✅ You want visual configuration
- ✅ It's a temporary or experimental project

### **Choose Jenkins Pipeline (SCM) if:**
- ✅ You want "Pipeline as Code"
- ✅ You need code review for CI/CD changes
- ✅ You already have Jenkins infrastructure
- ✅ You need maximum flexibility
- ✅ You want to version control your pipeline
- ✅ **This is what you're currently using!** ✅

### **Choose GitHub Actions if:**
- ✅ Your code is on GitHub
- ✅ You want zero-maintenance CI/CD
- ✅ You prefer cloud-based solutions
- ✅ You want native GitHub integration
- ✅ You're building open source projects
- ✅ **You're also using this!** ✅

---

## 🔄 Migration Path

### **From Freestyle → Pipeline:**
1. Create `Jenkinsfile` based on Freestyle configuration
2. Test locally or in a branch
3. Create Pipeline job pointing to Jenkinsfile
4. Decommission Freestyle job

### **From Jenkins → GitHub Actions:**
1. Create `.github/workflows/` directory
2. Convert Jenkinsfile to YAML workflow
3. Test in a branch
4. Merge to main
5. Keep Jenkins as backup (optional)

### **From GitHub Actions → Jenkins:**
1. Create `Jenkinsfile` based on workflow
2. Set up Jenkins job
3. Configure webhooks or polling
4. Test and switch over

---

## 📝 Summary

| Aspect | Jenkins Freestyle | Jenkins Pipeline | GitHub Actions |
|--------|------------------|------------------|----------------|
| **Philosophy** | UI Configuration | Pipeline as Code | Workflow as Code |
| **Storage** | Jenkins server | Git repository | Git repository |
| **Maintenance** | Manual updates | Automatic (via Git) | Automatic (via Git) |
| **Collaboration** | Limited | Full (via PRs) | Full (via PRs) |
| **Learning** | Easy | Medium | Easy |
| **Flexibility** | Medium | High | Medium |
| **Best Practice** | ❌ Legacy | ✅ Modern | ✅ Modern |

---

## 🎓 Key Takeaways

1. **Jenkins Freestyle** = Old way, UI-based, not version controlled
2. **Jenkins Pipeline** = Modern Jenkins, code-based, version controlled
3. **GitHub Actions** = Cloud-native, GitHub-integrated, zero maintenance

**Your Project Uses:**
- ✅ **Jenkins Pipeline (SCM)** - For Jenkins CI/CD
- ✅ **GitHub Actions** - For GitHub CI/CD

Both are modern, code-based approaches! 🎉

---

**Last Updated:** 25 Dec 2026 (added Jenkins Freestyle UI setup for Java and Playwright projects)

