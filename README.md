GitHub Actions CI/CD Pipeline: Complete Documentation
1. Project Overview

Project Name: Payment Service CI/CD Pipeline

Technology: GitHub Actions, Python, YAML

Purpose: Automate application build, testing, artifact management, and production deployment.

Features Implemented
Automatic and manual workflow triggers
Repository checkout
Environment variables
Build artifact creation
Artifact upload and download
Python matrix testing
Python dependency caching
GitHub Actions permissions
Concurrency control
Production deployment conditions
Production environment approval
Deployment wait timer

Note: This is a learning pipeline. The build, tests, and deployment are simulated using shell commands.

2. Complete CI/CD YAML

Save as:

.github/workflows/application-cicd.yml

name: sample cicd flow
 
on:
  push:
    branches:
      - main
 
  pull_request:
    branches:
      - main
 
  workflow_dispatch:
 
permissions:
  contents: read
 
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: false
 
env:
  APP_NAME: payment-service
  AWS_REGION: ap-south-1
  BUILD_VERSION: '1.0.0'
 
jobs:
  build:
    runs-on: ubuntu-latest
 
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4
 
      - name: Start Build and Create File
        run: |
          echo "Starting Application Build"
          echo "Application: $APP_NAME"
          echo "Version: $BUILD_VERSION"
          echo "Application: $APP_NAME, Version: $BUILD_VERSION" > build.txt
 
      - name: Upload Build Artifact
        uses: actions/upload-artifact@v4
        with:
          name: application-build
          path: build.txt
 
      - name: Complete Build
        run: echo "Build Completed Successfully"
 
  test:
    runs-on: ubuntu-latest
    needs: build
 
    strategy:
      fail-fast: false
      max-parallel: 2
      matrix:
        python-version: ['3.10', '3.11', '3.12']
 
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4
 
      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: pip
 
      - name: Download Build Artifact
        uses: actions/download-artifact@v4
        with:
          name: application-build
 
      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
 
      - name: Display Build Info and Run Tests
        run: |
          cat build.txt
          python --version
          echo "Running Unit Tests"
          echo "All Tests Passed"
 
  deploy-prod:
    runs-on: ubuntu-latest
    needs: test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    environment: production
 
    steps:
      - name: Deploy to Production
        run: |
          echo "Deploying Application to Production"
          echo "Production Deployment Successful"
3. Workflow Name
name: sample cicd flow
Explanation

name defines the workflow name.

This name appears in the GitHub Actions tab.

Example:

GitHub Repository
    Actions
        sample cicd flow

This helps developers identify the pipeline.

4. Workflow Triggers
on:
Explanation

The on keyword defines when GitHub should execute the workflow.

Your pipeline has three triggers.

4.1 Push Trigger
push:
  branches:
    - main

Meaning:

Automatically execute the workflow when someone pushes code to main.

Example:

git add .
git commit -m "Updated application"
git push origin main

GitHub detects the push and starts the pipeline.

4.2 Pull Request Trigger
pull_request:
  branches:
    - main

Meaning:

Execute the workflow when a pull request is opened or updated against main.

Example:

feature/login → main

GitHub runs the build and test jobs.

Production deployment is skipped because the event is a pull request.

4.3 Manual Trigger
workflow_dispatch:

Meaning:

Allows users to manually start the workflow.

Steps:

Open GitHub.
Select Actions.
Select the workflow.
Click Run workflow.

This is useful when testing pipelines.

5. GitHub Actions Permissions
permissions:
  contents: read
Explanation

permissions controls access granted through the workflow's GITHUB_TOKEN.

contents: read allows the workflow to read repository contents.

Why Do We Need It?

Your build and test jobs use:

uses: actions/checkout@v4

Checkout needs permission to read repository contents.

Security Benefit

The workflow does not need permission to modify repository contents.

Therefore, read-only access is sufficient.

Real-world concept: Principle of least privilege.

6. Concurrency
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: false

This controls overlapping workflow executions.

Line 1
concurrency:

Enables concurrency control.

Line 2
group: ${{ github.workflow }}-${{ github.ref }}

Creates a concurrency group using two values.

github.workflow

Returns the workflow name.

Example:

sample cicd flow

github.ref

Returns the Git reference.

For a push to main:

refs/heads/main

Therefore, the group could be:

sample cicd flow-refs/heads/main

Workflow runs with the same group cannot execute simultaneously.

Line 3
cancel-in-progress: false

Means a new run will not cancel an already running workflow.

Real-World Example

Two developers push to main at nearly the same time.

Without concurrency:

Pipeline 1 starts.
Pipeline 2 starts.
Both might attempt production deployment.

With your configuration:

Pipeline 1 starts.
Pipeline 2 waits.
Pipeline 2 can proceed after Pipeline 1 finishes.

Important: GitHub normally allows one running and one pending run per concurrency group. Additional pending runs may replace earlier pending runs, and execution order is not guaranteed.

7. Environment Variables
env:
  APP_NAME: payment-service
  AWS_REGION: ap-south-1
  BUILD_VERSION: '1.0.0'
Explanation

env defines reusable environment variables.

Variable	Value	Purpose
APP_NAME	payment-service	Application name
AWS_REGION	ap-south-1	AWS Mumbai Region
BUILD_VERSION	1.0.0	Application version

These variables are available to all jobs in the workflow.

How Do We Access Them?
run: echo "Application: $APP_NAME"

Output:

Application: payment-service

Another example:

run: echo "Version: $BUILD_VERSION"

Output:

Version: 1.0.0

Real-world use: Application configuration, deployment regions, and build versions.

8. Build Job
jobs:
  build:
    runs-on: ubuntu-latest
Explanation

jobs:

Defines the jobs in the workflow.

build:

Creates a job with the ID build.

runs-on: ubuntu-latest

Tells GitHub to execute the job on an Ubuntu Linux runner.

Each GitHub-hosted job gets its own runner environment.

8.1 Checkout Repository
steps:
  - name: Checkout Repository
    uses: actions/checkout@v4
Explanation

steps defines the individual tasks within the job.

name gives the step a readable display name.

uses executes an existing GitHub Action.

actions/checkout@v4 downloads the repository contents into the runner workspace.

Why Is Checkout Needed?

Suppose the repository contains:

application-cicd.yml
requirements.txt
app.py

Checkout makes the repository files available to the job.

9. Create Build Artifact
- name: Start Build and Create File
  run: |
    echo "Starting Application Build"
    echo "Application: $APP_NAME"
    echo "Version: $BUILD_VERSION"
    echo "Application: $APP_NAME, Version: $BUILD_VERSION" > build.txt
Explanation

run:

Executes commands on the runner.

|

Allows multiple shell commands to be written across separate lines.

Command 1
echo "Starting Application Build"

Prints:

Starting Application Build
Command 2
echo "Application: $APP_NAME"

Prints:

Application: payment-service
Command 3
echo "Version: $BUILD_VERSION"

Prints:

Version: 1.0.0
Command 4
echo "Application: $APP_NAME, Version: $BUILD_VERSION" > build.txt

Creates a file named build.txt.

The > operator writes the output into the file.

File Contents
Application: payment-service, Version: 1.0.0

Important: The file is created on the runner, not automatically committed to GitHub.

10. Upload Build Artifact
- name: Upload Build Artifact
  uses: actions/upload-artifact@v4
  with:
    name: application-build
    path: build.txt
Explanation

uses: actions/upload-artifact@v4

Uploads a file from the runner as a GitHub Actions artifact.

with:

Provides configuration inputs to the action.

name: application-build

Defines the artifact name.

path: build.txt

Specifies the file to upload.

Why Upload Artifacts?

The build and test jobs run on separate runners.

Files created during the build job are not automatically available in the test job.

Artifacts allow you to transfer files between jobs.

11. Test Job
test:
  runs-on: ubuntu-latest
  needs: build
Explanation

test:

Creates a job with the ID test.

runs-on: ubuntu-latest

Runs the job on Ubuntu.

needs: build

Makes the test job depend on the build job.

Execution Behavior

If build succeeds:

Build Success → Test Starts

If build fails:

Build Failed → Test Skipped

By default, the dependent job is skipped when its required job fails.

12. Matrix Strategy
strategy:
  fail-fast: false
  max-parallel: 2
  matrix:
    python-version: ['3.10', '3.11', '3.12']
Explanation

strategy:

Defines how GitHub should execute the job.

fail-fast: false
fail-fast: false

If one matrix job fails, GitHub does not automatically cancel the other matrix jobs.

max-parallel: 2
max-parallel: 2

Allows a maximum of two matrix job executions to run simultaneously.

matrix:
matrix:
  python-version: ['3.10', '3.11', '3.12']

Creates three test job variations.

Job	Python Version
Test 1	Python 3.10
Test 2	Python 3.11
Test 3	Python 3.12
Why Use a Matrix?

Instead of writing three separate test jobs, you write one job definition.

GitHub automatically creates the variations.

Real-world use: Testing applications across different Python, Java, Node.js, or operating system versions.

13. Python Setup
- name: Set up Python ${{ matrix.python-version }}
  uses: actions/setup-python@v5
  with:
    python-version: ${{ matrix.python-version }}
    cache: pip
Explanation

name:

Displays the Python version assigned to the job.

uses: actions/setup-python@v5

Sets up Python on the runner.

python-version: ${{ matrix.python-version }}

Selects the version from the matrix.

For example, one job receives:

3.10

Another receives:

3.11

The third receives:

3.12
What Does ${{ }} Mean?

This is GitHub Actions expression syntax.

GitHub evaluates the expression and substitutes the appropriate value.

14. Python Caching
cache: pip
Explanation

Enables pip dependency caching through the Python setup action.

Why Is Caching Useful?

Without caching, Python dependencies may need to be downloaded repeatedly.

With caching, GitHub can restore previously downloaded packages.

This can reduce dependency installation time.

Your Actual Result

You observed:

Cache hit occurred on the primary key ...

This means GitHub found a matching cache.

You also observed:

not saving cache

This is normal because the existing cache already matched.

Important: Pip caching stores reusable downloaded packages. It does not mean the dependency installation command can be removed.

15. Download Build Artifact
- name: Download Build Artifact
  uses: actions/download-artifact@v4
  with:
    name: application-build
Explanation

actions/download-artifact@v4

Downloads an artifact uploaded earlier in the workflow.

name: application-build

Specifies which artifact to download.

The artifact name must match the name used during upload.

After downloading, the test job can access:

build.txt
16. Install Python Dependencies
- name: Install Dependencies
  run: |
    python -m pip install --upgrade pip
    pip install -r requirements.txt
Explanation
First Command
python -m pip install --upgrade pip

Upgrades pip in the selected Python environment.

Pip is Python's package installer.

Second Command
pip install -r requirements.txt

Installs dependencies listed in requirements.txt.

For your practice repository, the file contains:

requests==2.32.3

This installs the specified version of the Requests library.

Why Is Checkout Required in the Test Job?

The test job runs on a separate runner.

Therefore, it must checkout the repository to access requirements.txt.

17. Display Build Information and Run Tests
- name: Display Build Info and Run Tests
  run: |
    cat build.txt
    python --version
    echo "Running Unit Tests"
    echo "All Tests Passed"
Explanation

cat build.txt

Displays the contents of the downloaded build artifact.

Expected output:

Application: payment-service, Version: 1.0.0

python --version

Displays the Python version installed for that matrix job.

Example:

Python 3.11.18

echo "Running Unit Tests"

Prints a testing message.

echo "All Tests Passed"

Prints a success message.

Important: These commands do not run actual unit tests.

In a real Python project, you might use:

python -m pytest
18. Production Deployment Job
deploy-prod:
  runs-on: ubuntu-latest
  needs: test
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  environment: production
Explanation

deploy-prod:

Creates the production deployment job.

runs-on: ubuntu-latest

Runs the deployment job on Ubuntu.

needs: test

Requires the test job to succeed.

Because your test job uses a matrix, all three Python test executions must succeed.

Deployment Condition
if: github.event_name == 'push' && github.ref == 'refs/heads/main'

This checks two conditions.

Condition 1:

github.event_name == 'push'

The workflow must have been triggered by a push.

Condition 2:

github.ref == 'refs/heads/main'

The push must be to the main branch.

&& means AND.

Both conditions must be true.

Expected Behavior
Event	Production Deployment
Push to main	✅ Runs
Pull request to main	⏭️ Skipped
Manual run on main	⏭️ Skipped

This prevents production deployment during pull request validation or manual testing.

19. Production Environment
environment: production
Explanation

Associates the deployment job with the GitHub Environment named production.

GitHub Environments support:

Deployment protection rules
Required reviewers
Wait timers
Environment-specific secrets
Environment-specific variables
Your Configuration

You configured:

Production approval
Five-minute wait timer
How It Works
Build completes.
All three matrix tests complete.
Production deployment becomes eligible.
GitHub evaluates production protection rules.
Required reviewer approves.
The wait timer must also finish.
Deployment starts after all protection rules are satisfied.
Important

The five-minute wait timer is configured in:

Repository → Settings → Environments → production

It is not defined in your YAML.

20. Production Deployment Commands
steps:
  - name: Deploy to Production
    run: |
      echo "Deploying Application to Production"
      echo "Production Deployment Successful"
Explanation

The first command prints:

Deploying Application to Production

The second command prints:

Production Deployment Successful

These commands simulate deployment.

No AWS resources are created or modified.

In a real project, this job could deploy an application to AWS EC2, ECS, EKS, or another approved deployment target.

21. Complete Pipeline Execution
Scenario 1: Push to Main
Order	Action	Result
1	Push to main	Workflow starts
2	Build	Creates build.txt
3	Artifact upload	Stores build.txt
4	Matrix tests	Runs three Python versions
5	Artifact download	Retrieves build.txt
6	Dependency installation	Installs pip packages
7	Production approval	Reviewer approves
8	Wait timer	Waits five minutes
9	Deployment	Simulated deployment completes
Scenario 2: Pull Request
Build runs.
All matrix tests run.
Production deployment is skipped.
Scenario 3: Manual Execution
Build runs.
All matrix tests run.
Production deployment is skipped.
Scenario 4: Test Failure
Build succeeds.
One matrix test fails.
Production deployment is skipped.
22. GitHub Actions Keywords Reference
Keyword	Meaning
name	Display name
on	Workflow triggers
permissions	GitHub token access
concurrency	Controls overlapping runs
group	Concurrency group identifier
cancel-in-progress	Controls cancellation of running workflows
env	Environment variables
jobs	Workflow jobs
runs-on	Runner operating system
steps	Individual job tasks
uses	Execute a reusable action
with	Provide action inputs
run	Execute shell commands
needs	Job dependencies
strategy	Job execution strategy
matrix	Multiple job configurations
fail-fast	Matrix failure cancellation behavior
max-parallel	Maximum simultaneous matrix jobs
cache	Enable dependency caching
if	Conditional execution
environment	Deployment environment
23. Important Learning Notes
1. Each job gets a separate runner

Files created in one GitHub-hosted job are not automatically available in another.

Use artifacts to transfer files.

2. Matrix jobs can execute in parallel

Your matrix creates three Python test executions, with at most two running simultaneously.

3. Caching improves performance

Caching can reduce repeated dependency downloads.

4. Concurrency controls overlapping runs

It prevents runs in the same concurrency group from executing simultaneously.

5. Production approval is configured separately

The environment: production line connects your job to the environment.

Approval rules and wait timers are configured in repository settings.

6. Job success does not always mean real deployment

Your current pipeline uses echo commands.

A successful deployment job means those commands executed successfully, not that an application was deployed.

24. Future Improvements

Once you start working with actual application code, you can extend this pipeline to include:

Real application builds
Unit tests using pytest
Code quality checks
Security scanning
Docker image builds
Container registry publishing
AWS authentication using OIDC
Actual application deployment
Deployment verification
Rollback procedures
✅ Final Summary

Your GitHub Actions learning pipeline now demonstrates the major CI/CD concepts used in real DevOps projects.

You have practiced the complete flow from GitHub triggers → Build → Artifacts → Matrix testing → Caching → Production approval → Simulated deployment.

Recommended README structure: Keep sections 1–2 for the project overview and workflow code, sections 3–20 for line-by-line explanations, and sections 21–24 for execution behavior and future improvements.

This documentation will also be useful when you move to your next assignment: Terraform CI/CD with AWS OIDC authentication, Terraform validation, plan, approval, and apply.
