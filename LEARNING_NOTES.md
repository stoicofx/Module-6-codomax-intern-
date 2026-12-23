# MODULE 06 – AWS DevOps & CI/CD

**Internship module:** AWS DevOps & CI/CD  
**Module duration shown in dashboard:** 30 December 2026 – 01 January 2027  
**Project:** Automated Static Website Validation and Deployment

## 1. Introduction to DevOps

DevOps is a set of practices that brings software development and IT operations closer together. It encourages collaboration, automation, continuous feedback and reliable software delivery.

### Main benefits
- Faster and more consistent software delivery.
- Repeatable build and deployment processes.
- Earlier detection of errors.
- Better collaboration between development and operations teams.

## 2. Git and GitHub Fundamentals

**Git** is a distributed version control system. It records changes to files so developers can track history and work on different versions.

**GitHub** is a platform for hosting Git repositories and collaborating on software projects.

### Common Git terms
- Repository: project folder tracked by Git.
- Commit: saved snapshot of changes.
- Branch: independent line of development.
- Merge: combine changes from branches.
- Remote: hosted copy of a repository.

### Basic Git commands

```bash
git init
git status
git add .
git commit -m "Initial project"
git branch
git remote add origin REPOSITORY_URL
git push -u origin main
git pull
```

## 3. Version Control Workflow

A simple workflow:
1. Create or clone a repository.
2. Create a feature branch for a change.
3. Edit project files.
4. Review changes using `git status` and `git diff`.
5. Stage and commit the changes.
6. Push the branch to GitHub.
7. Review and merge the changes into `main`.

Version control helps preserve project history and makes collaboration easier.

## 4. Continuous Integration (CI)

Continuous Integration is the practice of frequently integrating code changes into a shared repository and automatically checking them.

Typical CI activities:
- Check out source code.
- Install dependencies.
- Run code quality checks.
- Run automated tests.
- Report success or failure.

## 5. Continuous Deployment (CD)

Continuous Deployment automates releasing validated changes to a target environment. In some workflows, a manual approval stage is used before production deployment; this is often called Continuous Delivery.

Typical CD activities:
- Package build output.
- Publish an artifact.
- Deploy to a target environment.
- Verify deployment.
- Monitor application health.

## 6. AWS CI/CD Services

| AWS service | Main purpose |
|---|---|
| AWS CodePipeline | Orchestrates source, build, test and deploy stages |
| AWS CodeBuild | Builds source code and runs tests |
| AWS CodeDeploy | Automates application deployments to supported targets |
| Amazon S3 | Stores build artifacts and can host static assets |
| Amazon CloudWatch | Collects logs, metrics and alarms |

These services can be combined to create an automated delivery pipeline. The exact architecture depends on the application and deployment target.

## 7. Practical Project – Automated Website Pipeline

This repository contains a simple static website and a GitHub Actions workflow.

### Workflow
1. A developer pushes code to the `main` branch.
2. GitHub Actions starts the workflow.
3. The validation job checks that `src/index.html` exists and contains HTML.
4. If validation succeeds, the deployment job packages the website.
5. GitHub Pages publishes the website.
6. The deployment URL is available in the workflow run.

### Pipeline diagram

```text
Developer
   |
   | git push
   v
GitHub Repository
   |
   v
GitHub Actions
   |
   +---- CI: Validate website source
   |
   v
CD: Publish website
   |
   v
GitHub Pages
   |
   v
Live Website
```

**Note:** This hands-on demonstration uses GitHub Actions and GitHub Pages. It demonstrates CI/CD principles, while the AWS services section explains the corresponding AWS toolchain. It is not proof that an AWS CodePipeline deployment was performed.

## 8. Security and Good Practices

- Use least-privilege permissions for deployment identities.
- Never commit passwords, API keys or access keys.
- Store secrets in an approved secrets manager or protected CI/CD secrets.
- Review workflow permissions before running deployment jobs.
- Protect the main branch and review changes before merging.
- Keep dependencies and workflow actions updated.
- Review build logs and deployment status.

## 9. Conclusion

Git and GitHub provide version control and collaboration. CI automatically checks code changes, while CD automates delivery to a target environment. AWS CodePipeline, CodeBuild and CodeDeploy provide AWS services for implementing these stages. The practical project demonstrates an automated validation and website publishing workflow using GitHub Actions.

## Learning Outcome

After completing this module, the learner should be able to explain Git and GitHub fundamentals, describe version control, distinguish CI from CD, identify core AWS DevOps services, and document a basic automated deployment pipeline.
