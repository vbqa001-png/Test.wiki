<html><head></head><body><h1>Azure DevOps &amp; CI/CD for QA Engineers</h1><h2>Complete Beginner's Guide with Hands-on Demos</h2><p><strong>Author:</strong> Lead QA Engineer</p><p><strong>Audience:</strong> Manual QA, Automation QA, API Test Engineers, SDETs</p><p><strong>Prerequisites:</strong></p><ul><li><p>Basic understanding of Software Testing</p></li><li><p>Basic API Testing knowledge</p></li><li><p>Basic Git knowledge (recommended)</p></li><li><p>Postman installed</p></li><li><p>Azure DevOps account</p></li></ul><hr><h1>Table of Contents</h1><ol><li><p>Introduction</p></li><li><p>What is DevOps?</p></li><li><p>What is CI/CD?</p></li><li><p>What is Azure DevOps?</p></li><li><p>Azure DevOps Services</p></li><li><p>Basic Terminologies</p></li><li><p>QA Responsibilities in Azure DevOps</p></li><li><p>Azure DevOps Workflow</p></li><li><p>Git Basics for QA</p></li><li><p>Azure Pipelines</p></li><li><p>Pipeline Components</p></li><li><p>Postman + Newman Integration</p></li><li><p>Demo 1 – Create Azure DevOps Project</p></li><li><p>Demo 2 – Create Git Repository</p></li><li><p>Demo 3 – Push Postman Collection</p></li><li><p>Demo 4 – Create Azure Pipeline</p></li><li><p>Demo 5 – Execute Newman Collection</p></li><li><p>Demo 6 – Publish Test Reports</p></li><li><p>Best Practices</p></li><li><p>Interview Questions</p></li></ol><hr><h1>1. Introduction</h1><p>DevOps combines <strong>Development</strong>, <strong>Quality Assurance</strong>, and <strong>Operations</strong> to deliver software quickly and reliably. Instead of waiting until the end of development to test an application, QA activities are integrated throughout the development lifecycle using automation and CI/CD pipelines.</p><p>For QA engineers, Azure DevOps provides a single platform to manage requirements, defects, test cases, automation, and deployment validation.</p><hr><h1>2. What is DevOps?</h1><p>DevOps is a culture and set of practices that improve collaboration between Development, QA, and Operations teams.</p><h3>Benefits</h3><ul><li><p>Faster releases</p></li><li><p>Continuous testing</p></li><li><p>Faster bug detection</p></li><li><p>Improved software quality</p></li><li><p>Automated deployments</p></li><li><p>Better collaboration</p></li></ul><hr><h1>3. What is CI/CD?</h1><h3>Continuous Integration (CI)</h3><p>Whenever developers push code to the repository:</p><ul><li><p>Source code is downloaded.</p></li><li><p>The application is built.</p></li><li><p>Automated tests are executed.</p></li><li><p>Reports are generated.</p></li></ul><h3>Continuous Delivery (CD)</h3><p>If the CI process succeeds, the application is automatically deployed to a test environment where QA validates it.</p><h3>Continuous Deployment</h3><p>After all automated checks pass, the application is deployed directly to production without manual approval.</p><hr><h1>4. What is Azure DevOps?</h1><p>Azure DevOps is Microsoft's DevOps platform that provides tools for planning, source control, testing, automation, deployment, and monitoring.</p><p>Main services include:</p><ul><li><p>Azure Boards</p></li><li><p>Azure Repos</p></li><li><p>Azure Pipelines</p></li><li><p>Azure Test Plans</p></li><li><p>Azure Artifacts</p></li></ul><hr><h1>5. Azure DevOps Services</h1><h2>Azure Boards</h2><p>Used for:</p><ul><li><p>Epics</p></li><li><p>Features</p></li><li><p>User Stories</p></li><li><p>Tasks</p></li><li><p>Bugs</p></li><li><p>Sprint Planning</p></li></ul><h3>QA Usage</h3><ul><li><p>Review requirements</p></li><li><p>Manage defects</p></li><li><p>Link test cases</p></li><li><p>Track testing progress</p></li></ul><hr><h2>Azure Repos</h2><p>Git repository for source code and automation assets.</p><h3>QA Usage</h3><ul><li><p>Store Postman collections</p></li><li><p>Store environment files</p></li><li><p>Store automation frameworks</p></li><li><p>Review pull requests</p></li></ul><hr><h2>Azure Pipelines</h2><p>Automates:</p><ul><li><p>Build</p></li><li><p>Test</p></li><li><p>Deploy</p></li></ul><h3>QA Usage</h3><ul><li><p>Run Newman API tests</p></li><li><p>Run Selenium or Playwright tests</p></li><li><p>Publish reports</p></li><li><p>Validate deployments</p></li></ul><hr><h2>Azure Test Plans</h2><p>Supports:</p><ul><li><p>Manual testing</p></li><li><p>Exploratory testing</p></li><li><p>Regression testing</p></li></ul><h3>QA Usage</h3><ul><li><p>Create test cases</p></li><li><p>Execute test suites</p></li><li><p>Capture evidence</p></li><li><p>Link bugs</p></li></ul><hr><h1>6. Basic Azure DevOps Terminologies</h1>
Term | Meaning
-- | --
Organization | Top-level Azure DevOps account
Project | Container for Boards, Repos, Pipelines, and Test Plans
Team | Group working within a project
Sprint | Fixed development iteration
Epic | Large business goal
Feature | Functional area
User Story | Business requirement
Task | Development or QA activity
Bug | Defect found during testing
Repository | Git source control location
Branch | Independent line of development
Commit | Save code changes
Pull Request | Request to merge code after review
Build | Compiled application
Release | Deployment of a build
Pipeline | Automated workflow
Agent | Machine executing the pipeline
Artifact | Build output
Stage | Major phase in a pipeline
Job | Group of tasks
Task | Individual execution step
Trigger | Event that starts a pipeline
YAML | Pipeline configuration file

<hr><h1>7. QA Responsibilities in Azure DevOps</h1><ul><li><p>Review user stories and acceptance criteria.</p></li><li><p>Design and execute test cases.</p></li><li><p>Manage defects.</p></li><li><p>Integrate automated tests into CI pipelines.</p></li><li><p>Validate deployments.</p></li><li><p>Review pipeline logs.</p></li><li><p>Publish test reports.</p></li><li><p>Perform smoke and regression testing.</p></li></ul><hr><h1>8. Azure DevOps Workflow</h1><p>Requirement</p><p>↓</p><p>User Story</p><p>↓</p><p>Development</p><p>↓</p><p>Code Commit</p><p>↓</p><p>Azure Repos</p><p>↓</p><p>CI Pipeline</p><p>↓</p><p>Deploy to QA</p><p>↓</p><p>Smoke Testing</p><p>↓</p><p>Regression Testing</p><p>↓</p><p>UAT</p><p>↓</p><p>Production</p><hr><h1>9. Git Basics for QA</h1><p>Common Git commands:</p><pre><code class="language-bash">git clone &lt;repository-url&gt;
git status
git add .
git commit -m "Added API automation"
git push origin main
git pull origin main
</code></pre><hr><h1>10. Azure Pipelines</h1><p>A pipeline automates repetitive tasks.</p><p>Typical QA pipeline:</p><p>Developer Commit</p><p>↓</p><p>Checkout Code</p><p>↓</p><p>Install Node.js</p><p>↓</p><p>Install Newman</p><p>↓</p><p>Run API Tests</p><p>↓</p><p>Generate Reports</p><p>↓</p><p>Publish Reports</p><hr><h1>11. Pipeline Components</h1><p><strong>Trigger:</strong> Starts the pipeline automatically.</p><p><strong>Stage:</strong> Build, Test, Deploy.</p><p><strong>Job:</strong> Collection of tasks.</p><p><strong>Task:</strong> Individual step such as installing Node.js.</p><p><strong>Agent:</strong> Executes the pipeline.</p><p><strong>Artifact:</strong> HTML reports, JUnit XML, logs, etc.</p><hr><h1>12. Postman + Newman Integration</h1><p>Repository structure:</p><pre><code class="language-text">api-automation/
├── collections/
│   └── UserAPI.postman_collection.json
├── environments/
│   └── QA.postman_environment.json
├── reports/
└── azure-pipelines.yml
</code></pre><hr><h1>Demo 1 – Create an Azure DevOps Project</h1><p>Objective:<br>Create a project for API automation.</p><p>Steps:</p><ol><li><p>Sign in to Azure DevOps.</p></li><li><p>Create a new Organization (if required).</p></li><li><p>Click <strong>New Project</strong>.</p></li><li><p>Enter the project name: <code inline="">API Automation Demo</code>.</p></li><li><p>Select <strong>Private</strong> visibility.</p></li><li><p>Click <strong>Create</strong>.</p></li></ol><p>Expected Result:<br>A new Azure DevOps project is ready with Boards, Repos, Pipelines, and Test Plans.</p><hr><h1>Demo 2 – Create a Git Repository</h1><p>Objective:<br>Store Postman assets in Azure Repos.</p><p>Steps:</p><ol><li><p>Open <strong>Repos</strong>.</p></li><li><p>Initialize the repository with a README.</p></li><li><p>Clone the repository locally:</p><pre><code class="language-bash">git clone &lt;repository-url&gt;
</code></pre></li><li><p>Create folders:</p><ul><li><p>collections</p></li><li><p>environments</p></li><li><p>reports</p></li></ul></li></ol><p>Expected Result:<br>Repository structure is ready for API automation.</p><hr><h1>Demo 3 – Push a Postman Collection</h1><p>Objective:<br>Version-control Postman collections.</p><p>Steps:</p><ol><li><p>Export the Postman collection (<code inline="">UserAPI.postman_collection.json</code>).</p></li><li><p>Export the QA environment (<code inline="">QA.postman_environment.json</code>).</p></li><li><p>Copy both files into the repository.</p></li><li><p>Commit and push:</p></li></ol><pre><code class="language-bash">git add .
git commit -m "Added Postman collection and environment"
git push origin main
</code></pre><p>Expected Result:<br>The collection and environment files are visible in Azure Repos.</p><hr><h1>Demo 4 – Create an Azure Pipeline</h1><p>Objective:<br>Create a pipeline that runs Newman automatically.</p><p>Steps:</p><ol><li><p>Open <strong>Pipelines</strong>.</p></li><li><p>Click <strong>New Pipeline</strong>.</p></li><li><p>Select <strong>Azure Repos Git</strong>.</p></li><li><p>Select the repository.</p></li><li><p>Choose <strong>Existing Azure Pipelines YAML file</strong>.</p></li><li><p>Select <code inline="">azure-pipelines.yml</code>.</p></li><li><p>Save and run the pipeline.</p></li></ol><p>Expected Result:<br>The pipeline starts automatically and checks out the repository.</p><hr><h1>Demo 5 – Execute Newman Tests</h1><p>Sample pipeline steps:</p><ol><li><p>Install Node.js.</p></li><li><p>Install Newman.</p></li><li><p>Install the HTML Extra reporter.</p></li><li><p>Run the Postman collection.</p></li><li><p>Generate JUnit and HTML reports.</p></li></ol><p>Example Newman command:</p><pre><code class="language-bash">newman run collections/UserAPI.postman_collection.json \
-e environments/QA.postman_environment.json \
-r cli,junit,htmlextra \
--reporter-junit-export reports/results.xml \
--reporter-htmlextra-export reports/NewmanReport.html
</code></pre><p>Expected Result:<br>API tests execute successfully and reports are generated.</p><hr><h1>Demo 6 – Publish Test Reports</h1><p>Pipeline tasks:</p><ul><li><p>Publish JUnit XML results.</p></li><li><p>Publish HTML report as a build artifact.</p></li></ul><p>Expected Result:</p><ul><li><p>Test summary appears in Azure DevOps.</p></li><li><p>Failed tests are highlighted.</p></li><li><p>HTML report is downloadable from pipeline artifacts.</p></li></ul><hr><h1>Sample Azure Pipeline (YAML)</h1><pre><code class="language-yaml">trigger:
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
    testResultsFormat: 'JUnit'
    testResultsFiles: 'reports/results.xml'

- task: PublishBuildArtifacts@1
  inputs:
    PathtoPublish: 'reports'
    ArtifactName: 'API-Test-Reports'
</code></pre><hr><h1>Best Practices</h1><ul><li><p>Store Postman collections in Git.</p></li><li><p>Use environment variables instead of hard-coded values.</p></li><li><p>Secure secrets using Azure Pipeline variables or variable groups.</p></li><li><p>Execute smoke tests on every commit.</p></li><li><p>Schedule nightly regression pipelines.</p></li><li><p>Publish reports after every execution.</p></li><li><p>Review pipeline logs before reporting defects.</p></li><li><p>Keep collections modular and reusable.</p></li></ul><hr><h1>Common Interview Questions</h1><ol><li><p>What is Azure DevOps?</p></li><li><p>Explain the difference between CI and CD.</p></li><li><p>What are Azure Boards and Azure Repos?</p></li><li><p>What is Newman and why is it used?</p></li><li><p>How do you integrate Postman with Azure Pipelines?</p></li><li><p>What is a pipeline trigger?</p></li><li><p>What is YAML?</p></li><li><p>What are pipeline stages, jobs, and tasks?</p></li><li><p>How do you publish test results in Azure DevOps?</p></li><li><p>How do you troubleshoot a failed pipeline?</p></li></ol><hr><h1>Summary</h1><p>Azure DevOps enables QA teams to integrate testing into the software delivery lifecycle through automation, collaboration, and continuous feedback. By combining Azure Repos, Azure Pipelines, Postman, and Newman, API tests can be executed automatically on every code change, providing fast feedback and improving release quality. Understanding Azure DevOps fundamentals, Git, YAML pipelines, and automated reporting is an essential skill for modern QA engineers working in Agile and DevOps environments.</p></body></html>