<html><head></head><body><h1>Azure DevOps &amp; CI/CD for QA Engineers</h1><h2>Complete Training Guide with Hands-on Demos (Postman + Newman)</h2><p><strong>Author:</strong> Lead QA Engineer</p><p><strong>Audience:</strong> Manual QA • Automation QA • API Test Engineers • SDETs</p><p><strong>Training Duration:</strong> 5–6 Hours</p><hr><h1>Learning Objectives</h1><p>After completing this training, participants will be able to:</p><ul><li><p>Understand DevOps and CI/CD concepts.</p></li><li><p>Navigate Azure DevOps.</p></li><li><p>Understand Azure Boards, Repos, Pipelines, and Test Plans.</p></li><li><p>Integrate Postman collections with Azure Pipelines using Newman.</p></li><li><p>Execute API tests automatically.</p></li><li><p>Publish test reports.</p></li><li><p>Troubleshoot pipeline failures.</p></li><li><p>Understand the QA role in DevOps.</p></li></ul><hr><h1>Table of Contents</h1><ol><li><p>Introduction</p></li><li><p>DevOps Overview</p></li><li><p>CI/CD Fundamentals</p></li><li><p>Azure DevOps Overview</p></li><li><p>Azure DevOps Architecture</p></li><li><p>Azure DevOps Components</p></li><li><p>Important Terminologies</p></li><li><p>Azure Boards</p></li><li><p>Azure Repos</p></li><li><p>Azure Pipelines</p></li><li><p>Azure Test Plans</p></li><li><p>QA Workflow</p></li><li><p>Git Basics</p></li><li><p>Postman + Newman Integration</p></li><li><p>Pipeline Setup</p></li><li><p>Live Demo</p></li><li><p>Best Practices</p></li><li><p>Interview Questions</p></li></ol><hr><h1>Chapter 1 – Introduction</h1><p>Traditionally, testing started only after development was completed. This caused delayed releases and late defect detection.</p><p>Modern software development follows DevOps practices where development, testing, and deployment are integrated into one continuous workflow.</p><p>QA engineers are involved from the beginning of the software lifecycle by creating automated tests, validating deployments, and providing rapid feedback.</p><hr><h1>Chapter 2 – What is DevOps?</h1><p>DevOps is a combination of:</p><p>Development + Operations</p><p>with QA integrated throughout the lifecycle.</p><h3>Benefits</h3><p>✔ Faster Releases</p><p>✔ Continuous Testing</p><p>✔ Automated Deployment</p><p>✔ Reduced Production Issues</p><p>✔ Better Collaboration</p><hr><h2>Diagram 1 – Traditional SDLC vs DevOps</h2><pre><code class="language-text">Traditional SDLC

Requirements
      ↓
Development
      ↓
Testing
      ↓
Deployment


DevOps

Requirements
      ↓
Development
      ↓
Continuous Testing
      ↓
Continuous Deployment
      ↓
Monitoring
      ↺
Continuous Feedback
</code></pre><p><strong>Suggested Image:</strong> Search for <strong>"DevOps Lifecycle Diagram"</strong> from Microsoft Learn or Azure DevOps documentation.</p><hr><h1>Chapter 3 – CI/CD Fundamentals</h1><h2>Continuous Integration (CI)</h2><p>Every code commit automatically triggers:</p><p>Developer Commit<br>↓<br>Build<br>↓<br>Unit Tests<br>↓<br>API Tests<br>↓<br>Smoke Tests</p><p>CI ensures early defect detection and fast feedback.</p><hr><h2>Continuous Delivery (CD)</h2><p>Once CI passes, the application is automatically deployed to a QA or UAT environment for validation.</p><hr><h2>Continuous Deployment</h2><p>If all quality gates pass, the application is deployed automatically to Production.</p><hr><h2>Diagram 2 – CI/CD Pipeline</h2><pre><code class="language-text">Developer

↓

Azure Repo

↓

Build Pipeline

↓

Deploy QA

↓

Run Newman Tests

↓

Publish Report

↓

Approval

↓

Production
</code></pre><p><strong>Suggested Image:</strong> Search for <strong>"Azure DevOps CI/CD Pipeline Architecture"</strong>.</p><hr><h1>Chapter 4 – Azure DevOps Overview</h1><p>Azure DevOps consists of five major services:</p><ul><li><p>Azure Boards</p></li><li><p>Azure Repos</p></li><li><p>Azure Pipelines</p></li><li><p>Azure Test Plans</p></li><li><p>Azure Artifacts</p></li></ul><hr><h2>Diagram 3 – Azure DevOps Services</h2><pre><code class="language-text">                Azure DevOps

        ┌──────────────┐
        │    Boards    │
        └──────────────┘

        ┌──────────────┐
        │    Repos     │
        └──────────────┘

        ┌──────────────┐
        │  Pipelines   │
        └──────────────┘

        ┌──────────────┐
        │ Test Plans   │
        └──────────────┘

        ┌──────────────┐
        │  Artifacts   │
        └──────────────┘
</code></pre><p><strong>Suggested Screenshot:</strong> Azure DevOps project home page.</p><hr><h1>Chapter 5 – Important Azure DevOps Terminologies</h1>
Term | Description | QA Example
-- | -- | --
Organization | Top-level Azure account | ABC Technologies
Project | Collection of Boards, Repos, Pipelines | Banking Project
Sprint | 2–3 week iteration | Sprint 12
Epic | Large business goal | Payments
Feature | Functional module | Fund Transfer
User Story | Business requirement | Login
Bug | Defect | Login button disabled
Repository | Git storage | API Automation
Commit | Save changes | Added collection
Branch | Separate development line | feature/login
Pull Request | Merge request | QA review
Build | Compiled application | Build 1.2.5
Release | Deployment | QA Release
Pipeline | Automated workflow | API Pipeline
Artifact | Generated output | HTML Report

<hr><h1>Chapter 6 – QA Usage of Azure DevOps</h1><p>QA engineers use Azure DevOps for:</p><ul><li><p>Requirement Analysis</p></li><li><p>Sprint Planning</p></li><li><p>Test Case Management</p></li><li><p>Bug Tracking</p></li><li><p>Automation Execution</p></li><li><p>API Testing</p></li><li><p>Smoke Testing</p></li><li><p>Regression Testing</p></li><li><p>Release Validation</p></li><li><p>Pipeline Monitoring</p></li><li><p>Report Analysis</p></li></ul><hr><h1>Chapter 7 – Azure Boards</h1><p>QA Activities:</p><ul><li><p>Review User Stories</p></li><li><p>Verify Acceptance Criteria</p></li><li><p>Estimate Testing</p></li><li><p>Create Test Cases</p></li><li><p>Raise Bugs</p></li><li><p>Link Defects</p></li></ul><p><strong>Suggested Screenshot:</strong> Azure Boards → Backlog view.</p><hr><h1>Chapter 8 – Azure Repos</h1><p>Repository Structure</p><pre><code class="language-text">APIAutomation

collections

environments

reports

azure-pipelines.yml
</code></pre><p><strong>Suggested Screenshot:</strong> Azure Repos file explorer.</p><hr><h1>Chapter 9 – Azure Pipelines</h1><p>Pipeline Flow</p><pre><code class="language-text">Developer Push

↓

Azure Repo

↓

Install Node.js

↓

Install Newman

↓

Run Collection

↓

Generate Reports

↓

Publish Results
</code></pre><p><strong>Suggested Screenshot:</strong> Azure Pipeline execution summary.</p><hr><h1>Chapter 10 – Azure Test Plans</h1><p>QA can:</p><ul><li><p>Create Test Plans</p></li><li><p>Create Test Suites</p></li><li><p>Execute Manual Tests</p></li><li><p>Record Results</p></li><li><p>Capture Screenshots</p></li><li><p>Raise Bugs</p></li></ul><p><strong>Suggested Screenshot:</strong> Azure Test Plans execution page.</p><hr><h1>Chapter 11 – Git Commands Every QA Should Know</h1><pre><code class="language-bash">git clone &lt;repo-url&gt;

git status

git add .

git commit -m "Added Postman Collection"

git push origin main

git pull origin main
</code></pre><hr><h1>Chapter 12 – Demo 1: Create Azure DevOps Project</h1><p>Objective:</p><p>Create a project named <strong>API Automation Demo</strong>.</p><p>Steps:</p><ol><li><p>Sign in to Azure DevOps.</p></li><li><p>Create a new project.</p></li><li><p>Open Boards, Repos, Pipelines, and Test Plans.</p></li></ol><p>Expected Result:</p><p>Project created successfully.</p><hr><h1>Chapter 13 – Demo 2: Push Postman Collection</h1><p>Use the public API:<br><a href="https://reqres.in/">https://reqres.in/</a></p><p>Create APIs for:</p><ul><li><p>Login</p></li><li><p>Get Users</p></li><li><p>Create User</p></li><li><p>Delete User</p></li></ul><p>Export:</p><ul><li><p>Collection</p></li><li><p>Environment</p></li></ul><p>Push them into Azure Repos using Git.</p><p>Expected Result:</p><p>Files are version-controlled.</p><hr><h1>Chapter 14 – Demo 3: Create Azure Pipeline</h1><p>Steps:</p><ol><li><p>Open Pipelines.</p></li><li><p>Click <strong>New Pipeline</strong>.</p></li><li><p>Select Azure Repos Git.</p></li><li><p>Select repository.</p></li><li><p>Choose <strong>Existing YAML</strong>.</p></li><li><p>Run the pipeline.</p></li></ol><p>Expected Result:</p><p>Pipeline starts automatically.</p><hr><h1>Chapter 15 – Demo 4: Execute Newman Tests</h1><p>Install Newman:</p><pre><code class="language-bash">npm install -g newman
npm install -g newman-reporter-htmlextra
</code></pre><p>Run the collection:</p><pre><code class="language-bash">newman run collections/UserAPI.postman_collection.json \
-e environments/QA.postman_environment.json \
-r cli,junit,htmlextra \
--reporter-junit-export reports/results.xml \
--reporter-htmlextra-export reports/NewmanReport.html
</code></pre><p>Expected Result:</p><ul><li><p>Tests pass.</p></li><li><p>HTML report is generated.</p></li><li><p>JUnit XML is generated.</p></li></ul><hr><h1>Chapter 16 – Azure Pipeline YAML</h1><pre><code class="language-yaml">trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:

- task: NodeTool@0
  inputs:
    versionSpec: '18.x'

- script: |
    npm install -g newman
    npm install -g newman-reporter-htmlextra

- script: |
    mkdir -p reports
    newman run collections/UserAPI.postman_collection.json \
      -e environments/QA.postman_environment.json \
      -r cli,junit,htmlextra \
      --reporter-junit-export reports/results.xml \
      --reporter-htmlextra-export reports/NewmanReport.html

- task: PublishTestResults@2
  inputs:
    testResultsFormat: JUnit
    testResultsFiles: reports/results.xml

- task: PublishBuildArtifacts@1
  inputs:
    PathtoPublish: reports
    ArtifactName: API-Reports
</code></pre><hr><h1>Chapter 17 – Demo 5: Review Pipeline Results</h1><p>Verify:</p><ul><li><p>Build Success</p></li><li><p>Total Tests</p></li><li><p>Passed Tests</p></li><li><p>Failed Tests</p></li><li><p>HTML Report</p></li><li><p>Pipeline Logs</p></li></ul><p>Discuss common failures:</p><ul><li><p>Invalid environment variables</p></li><li><p>Authentication failures</p></li><li><p>Collection path issues</p></li><li><p>Missing dependencies</p></li></ul><hr><h1>Chapter 18 – Best Practices</h1><ul><li><p>Keep Postman collections modular.</p></li><li><p>Store environment-specific values securely using Azure Pipeline variables.</p></li><li><p>Execute smoke tests on every commit.</p></li><li><p>Schedule nightly regression runs.</p></li><li><p>Publish HTML and JUnit reports after every execution.</p></li><li><p>Review pipeline logs before reporting defects.</p></li><li><p>Link bugs and test cases to user stories.</p></li></ul><hr><h1>Chapter 19 – Interview Questions</h1><ol><li><p>What is DevOps?</p></li><li><p>Explain CI and CD.</p></li><li><p>What is Azure DevOps?</p></li><li><p>Explain Azure Boards, Repos, Pipelines, and Test Plans.</p></li><li><p>What is Newman?</p></li><li><p>Why use Newman instead of Postman in CI/CD?</p></li><li><p>Explain YAML.</p></li><li><p>What are pipeline stages, jobs, and tasks?</p></li><li><p>How do you publish test results?</p></li><li><p>How do you troubleshoot a failed pipeline?</p></li></ol><hr><h1>Summary</h1><p>Azure DevOps enables QA teams to participate throughout the software delivery lifecycle by combining planning, source control, testing, and deployment automation. Integrating Postman collections with Newman in Azure Pipelines allows API tests to run automatically for every code change, providing rapid feedback and improving software quality. Mastering Azure Boards, Repos, Pipelines, Test Plans, Git, YAML, and automated reporting equips QA engineers to contribute effectively in Agile and DevOps environments.</p></body></html>