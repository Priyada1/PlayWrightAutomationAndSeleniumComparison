# GitHub Actions CI/CD workflow

## What the workflow does

`.github/workflows/ci-cd-github-actions.yml` runs the project's Playwright Java tests on a GitHub server, builds an Allure report and publishes it as a website. It covers the two TestNG tests in `PlayWrightTest.java`: the Google title check and the Amazon add-to-cart flow.

| Event | Tests run | Report published |
| --- | --- | --- |
| Push to `main` (including merging a PR) | Yes | Yes, to GitHub Pages |
| Push to `develop` | Yes | No |
| Pull request into `main` or `develop` | Yes, plus a results comment on the pull request | No |
| **Run workflow** button on the Actions tab | Yes | Only when run on `main` |
| Push to any other branch | No | No |

Allure report: https://priyada1.github.io/PlayWrightAutomationAndSeleniumComparison/allure-report/

## What GitHub does on each run

GitHub starts a fresh Ubuntu machine for each run, which gets the code, Java 17 and Chromium, runs the tests, saves the reports, and is then deleted.

1. **Start a machine.** GitHub switches on a ready-made virtual machine with Ubuntu already set up; nothing is installed to create it. `runs-on: ubuntu-latest` picks the kind.
2. **Copy the code.** `actions/checkout` copies the repo onto the machine.
3. **Set up Java 17.** `actions/setup-java` sets up JDK 17, then Maven downloads the libraries in `pom.xml`: Playwright, TestNG, Allure and the rest.
4. **Install Chromium.** Playwright's own tool installs Chromium and the Linux libraries it needs to run headless.
5. **Run the tests and make the reports.** `mvn clean test` runs the test cases, `mvn allure:report` builds the report, and the results are uploaded to the run.
6. **Delete the machine.** Nothing stays on it; only the uploaded reports and results are kept on GitHub.

On a merge into `main`, the **Publish Allure Report** job runs on a second, separate machine. It downloads the results from the first machine, builds the report and publishes it to the website.

## CI vs CD: what this repo does

This workflow is **CI (Continuous Integration)**. Every push or pull request is checked out, built and tested automatically, and the reports are generated.

The only part that resembles CD is publishing the Allure report to GitHub Pages after a merge into `main`. That deploys **test reports**, not an application, so it is not usually called CD.

| Stage | What it means | In this repo |
| --- | --- | --- |
| **CI**: Continuous Integration | Every change is built and tested automatically | Yes: build, Playwright tests, reports |
| **CD**: Continuous Delivery | The tested app is packaged and deployed to staging; going live takes one manual approval | No |
| **CD**: Continuous Deployment | The tested app goes live in production automatically | No |

This repo is a test automation project, so it has no application to deploy, and CI is the right fit. In a real company, these Playwright tests usually run as one stage inside the application's pipeline:

```mermaid
flowchart LR
    A[Build the app] --> B[Deploy to staging]
    B --> C[Run Playwright tests against staging]
    C -->|Pass| D[Release to production]
    C -->|Fail| E[Stop and report]
```

## How it works

```mermaid
flowchart TD
    T["Trigger<br/>Push to main or develop<br/>Pull request, or manual run"] --> J1["Job 1: test (runs every time)<br/>1. Check out the code and set up Java 17<br/>2. Install Chromium with the Playwright Java CLI<br/>3. mvn clean test, headless<br/>4. mvn allure:report<br/>5. Upload Allure and TestNG results, kept 30 days<br/>6. Post results on the commit and pull request"]
    J1 --> D{"Push to main?"}
    D -- no --> E["Run ends<br/>Results stay on the commit and the pull request"]
    D -- yes --> J2["Job 2: publish-report<br/>Download Allure results from Job 1<br/>Rebuild the report<br/>Push it to the gh-pages branch<br/>Runs even when tests fail"]
    J2 --> P["GitHub Pages site<br/>.../allure-report/"]
```

Job 1 runs on every trigger. Job 2 starts after Job 1 finishes, only for a push to `main`, and still runs when tests fail; a cancelled run publishes nothing.

## Step by step on a pull request

```mermaid
flowchart TD
    S1["1. PR opened or updated<br/>pull_request trigger, base branch main or develop"] --> S2["2. Fresh Ubuntu machine<br/>GitHub starts a ready-made Ubuntu 26.04 runner"]
    S2 --> S3["3. Check out code<br/>actions/checkout copies the repo onto the machine"]
    S3 --> S4["4. Set up Java 17<br/>setup-java: JDK 17 and the cached Maven files"]
    S4 --> S5["5. Install Playwright browser<br/>Playwright Java CLI: Chromium + Linux libraries"]
    S5 --> S6["6. Run tests: mvn clean test<br/>Headless; TestNG runs testng.xml"]
    S6 --> S7["7. Generate Allure report<br/>mvn allure:report, runs even if tests fail"]
    S7 --> S8["8. Upload artifacts<br/>Allure files, TestNG results, screenshots, 30 days"]
    S8 --> S9["9. Publish test results<br/>Pass/fail check and a comment on the PR"]
    S9 --> S10["10. Clean up<br/>Machine deleted; publish-report skipped on PRs"]

    S6 -.-> A
    subgraph INSIDE["Inside step 6, for each test (Allure and Extent listeners record results)"]
        A["@BeforeMethod setUp<br/>Playwright.create(), launch headless Chromium, open a new page"] --> B["@Test method<br/>Google: open page, check the title<br/>Amazon: skipped on GitHub Actions"]
        B --> C["@AfterMethod tearDown<br/>Screenshot if the test failed<br/>Close Playwright"]
        C -- next test --> A
    end
```

Ubuntu is not installed during the run: GitHub starts a ready-made Ubuntu machine, and step 5 adds Chromium to it. Steps 7 to 9 run even when a test fails, so the reports and screenshots are always saved.

## Pros

- **No server to look after.** GitHub provides the machine for each run, unlike the Jenkins setup, which needs a Mac with Jenkins, Java, Maven and Node installed.
- **Runs on its own.** Every push and pull request to `main` or `develop` is tested without anyone starting a job.
- **Clean machine every run.** Each run starts on a fresh Ubuntu machine, so leftovers from earlier runs can't affect the results.
- **Results where the code is.** Pass/fail shows on each commit and as a pull request comment, and the Allure report is published to GitHub Pages.
- **Setup lives in the repo.** The workflow is a file in Git, so changes to it are reviewed and tracked like code.
- **Free for public repos.** GitHub doesn't charge for standard runners on public repositories.

## Cons

- **Tied to GitHub.** The file only works on GitHub (see below). Moving the repo to another host means rewriting it.
- **Limits for private repos.** Private repositories get a monthly allowance of free minutes; runs beyond it are paid.
- **Tests can be flaky.** The tests use the live Google and Amazon sites. Requests from cloud servers are more likely to get CAPTCHAs or blocks, which is why the Amazon test is skipped on GitHub Actions.
- **Harder to debug.** Tests run headless on a remote machine, so failures have to be understood from logs, reports and failure screenshots instead of watching the browser.
- **Downloads every run.** Chromium and its Linux libraries are installed on each run; only Maven files are cached.
- **Extra token permission.** Pushing changes to the workflow file needs a token with `workflow` permission.
- **Third-party actions.** Two steps use community actions (`EnricoMi/publish-unit-test-result-action` and `peaceiris/actions-gh-pages`), so they depend on outside maintainers.
- **No report history.** Each publish replaces the previous Allure report, so trends across runs aren't kept.

## Works on GitHub only

The workflow file runs only on GitHub. Other hosts, such as GitLab or Bitbucket, ignore the `.github/workflows` folder, and Jenkins reads the `Jenkinsfile` instead. The Maven commands inside it are not GitHub-specific: the `Jenkinsfile` runs the same `mvn clean test` and `mvn allure:report`.

| Part of the workflow | GitHub-only? | Elsewhere it becomes |
| --- | --- | --- |
| Triggers (`on: push`, `pull_request`) | Yes | Jenkins webhooks or Poll SCM |
| `uses:` steps (`actions/checkout`, `actions/setup-java`, `actions/upload-artifact`) | Yes, GitHub's own actions | `checkout scm`, tools installed on the Jenkins machine, `archiveArtifacts` |
| Pull request results comment | Yes | Jenkins test results page |
| Report on GitHub Pages | Yes | Allure Jenkins plugin |
| `mvn` commands, `HEADLESS=true`, Playwright browser install | No | The same commands |
| `GITHUB_TOKEN` and `permissions` | Yes | Jenkins credentials |

## Java vs TypeScript Playwright projects

Maven is needed because this is a Java project. In a TypeScript + Playwright project, Node.js and npm do Maven's job instead.

| Job | Java + Playwright (this repo) | TypeScript + Playwright |
| --- | --- | --- |
| Language runtime | Java 17 (`actions/setup-java`) | Node.js (`actions/setup-node`) |
| Build tool | Maven | npm |
| List of libraries | `pom.xml` | `package.json` and `package-lock.json` |
| Download libraries | Maven does it when running | `npm ci` |
| Install the browser | `mvn exec:java … CLI install --with-deps chromium` | `npx playwright install --with-deps chromium` |
| Test runner | TestNG | Playwright Test, built in |
| Test settings | `testng.xml` | `playwright.config.ts` |
| Run tests | `mvn clean test` | `npx playwright test` |
| Report | Allure, which needs `mvn allure:report` | Playwright's built-in HTML report (Allure is optional) |

The TypeScript version of the GitHub Actions steps:

```yaml
- uses: actions/checkout@v4
- uses: actions/setup-node@v4
  with:
    node-version: 20
- run: npm ci
- run: npx playwright install --with-deps chromium
- run: npx playwright test
- uses: actions/upload-artifact@v4
  if: always()
  with:
    name: playwright-report
    path: playwright-report/
```

What stays the same:
- **The machine:** the same fresh Ubuntu machine, checkout step, browser install, test run, report upload, and deletion at the end.
- **The Playwright engine:** Playwright for Java runs the same Node.js-based engine in the background, and the Maven library includes it, so Node.js doesn't need to be installed separately.
