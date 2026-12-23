# Module 06 – AWS DevOps & CI/CD

A practical beginner project demonstrating Git version control and a basic CI/CD workflow using GitHub Actions. The workflow validates the project and publishes a static website to GitHub Pages after changes are pushed to the `main` branch.

## Learning objectives covered

1. Git and GitHub fundamentals.
2. Version control concepts and a basic branching workflow.
3. Continuous Integration (CI) and Continuous Deployment (CD).
4. AWS CI/CD concepts and common AWS deployment services.
5. A basic automated deployment pipeline.
6. Documentation of the deployment workflow.

## Project architecture

```text
Developer
   |
   | git push
   v
GitHub Repository
   |
   v
GitHub Actions Workflow
   |
   +--> CI: validate HTML file exists
   |
   +--> CD: publish static site to GitHub Pages
                    |
                    v
             Public Website
```

## Files

- `src/index.html` – responsive sample landing page.
- `.github/workflows/deploy.yml` – CI/CD workflow for GitHub Pages.
- `docs/CI_CD_WORKFLOW.md` – workflow explanation and AWS service mapping.
- `LEARNING_NOTES.md` – module learning notes.
- `LINKEDIN_POST.txt` – LinkedIn post draft.
- `SUBMISSION_CHECKLIST.txt` – Codomax submission checklist.

## Run locally

Open `src/index.html` in a browser.

## Enable GitHub Pages deployment

1. Create a GitHub repository named `aws-devops-cicd-module6`.
2. Upload all files and folders from this project.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, select **GitHub Actions** if prompted.
5. Push a commit to the `main` branch. The workflow runs automatically.
6. Open the **Actions** tab and confirm the workflow completes successfully.
7. Open **Settings → Pages** to find the published website URL.

The included workflow uses GitHub Pages for the demonstration deployment. It is not an AWS deployment. The AWS section in the notes explains how equivalent CI/CD services can be used in AWS.

## AWS CI/CD service mapping

- AWS CodePipeline: orchestrates source, build and deploy stages.
- AWS CodeBuild: builds and tests application code.
- AWS CodeDeploy: automates supported application deployments.
- Amazon S3: can host static website assets (with suitable architecture and access configuration).
- Amazon CloudWatch: monitors logs, metrics and alarms.

## Important

This package is a learning project template. The GitHub Actions workflow, repository and website must be uploaded/enabled in your GitHub account. No AWS resources are created by generating this package. Do not claim an AWS deployment unless you actually deploy and verify it.
