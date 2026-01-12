<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Continuous Integration with CodeBuild

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-devops-codebuild-updated)

**Author:** Kwame Ameyaw  
**Email:** kwameameyaw@aol.com

---

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codebuild-updated_35588a47)

---

## Introducing Today's Project!

In this project, I will demonstrate hands-on experience with AWS CodeBuild, GitHub integration, CI pipeline configuration using buildspec.yml, and automated testing. I’m doing this project to learn industry-standard CI/CD workflows, cloud automation, and DevOps engineering best practices.

### Key tools and concepts

Services I used were CodeBuild, CodeArtifact, S3, CloudWatch, and IAM. Key concepts I learnt include automated builds, dependency management, artifact packaging, configuring CI pipelines, and monitoring builds using CloudWatch Logs.

### Project reflection

This project took me approximately two hours to complete. The most challenging part was diagnosing build failures and correctly configuring buildspec.yml and IAM roles. It was most rewarding to run a successful build, see the artifacts in S3, and confirm that my CI/CD pipeline was fully functional.

This is part four of a series of DevOps projects building a CI/CD pipeline. This project focused on configuring AWS CodeBuild, connecting it to GitHub, handling dependencies with CodeArtifact, and generating build artifacts. The next project will extend this pipeline with automated deployments to staging and production environments.

---

## Setting up a CodeBuild Project

CodeBuild is a continuous integration service, which means it enables automated builds and tests as part of a CI/CD pipeline. Engineering teams use it because it integrates seamlessly with CodeArtifact, GitHub, CodePipeline, and other AWS services while providing on-demand, scalable build environments.

My CodeBuild project’s source configuration means the build process is tied directly to my version-controlled repository, and I selected GitHub to ensure changes are automatically built and tested through a CI workflow.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codebuild-updated_fewgrhte)

---

## Connecting CodeBuild with GitHub

There are multiple credential types for GitHub, including personal access tokens, OAuth-based integrations, and GitHub Apps. I used a GitHub App because it offers short-lived credentials, granular permission control, and tighter security compared to long-lived access tokens.

The service that helped connect GitHub to AWS CI pipelines is AWS CodeConnections, supporting secure source control integration.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codebuild-updated_a7c98e2d)

---

## CodeBuild Configurations

### Environment

My CodeBuild project’s Environment configuration means I am defining the build runtime and resources used to compile and test my application. It includes settings like the provisioning model, compute type, build image, and environment variables needed for the CI workflow.

### Artifacts

Build artifacts are the final outputs of the CI process.
They’re important because they allow the same tested build to be reused across environments. My build process will create a deployable application package. To store them, I created an S3 bucket to persist build outputs beyond the build lifecycle.

### Packaging

When setting up CodeBuild, I also chose to package artifacts in a ZIP file because it allows for easy artifact management and deployment while keeping all build outputs organized in a single file.

### Monitoring

For monitoring, I enabled CloudWatch Logs, which is a service that captures and stores logs from my builds, making it easy to review output, detect errors, and monitor the CI pipeline.

---

## buildspec.yml

My first build failed because CodeBuild did not have a build specification to follow. A buildspec.yml file is needed because it tells CodeBuild how to compile, test, and package the application, which is essential for CI/CD automation.

The first two phases in my buildspec.yml file are install and pre_build. The third phase in my buildspec.yml file is build. The fourth phase in my buildspec.yml file is post_build.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codebuild-updated_35588a47)

---

## Success!

My second build also failed, but with a different error that said the build process could not fetch dependencies from CodeArtifact due to insufficient permissions. To fix this, I updated the CodeBuild service role with an IAM policy allowing access to CodeArtifact and verified that CodeBuild could retrieve packages before running the build again.

To resolve the second error, I gave the CodeBuild service role permission to access the CodeArtifact repository. When I built my project again, I saw that the build ran successfully, tests passed, and the application artifacts were stored in S3 ready for deployment.

To verify the build, I checked the S3 bucket where CodeBuild stores artifacts and reviewed the logs for any errors. Seeing the artifact tells me that the build completed successfully and the web application is packaged and ready for deployment.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codebuild-updated_d9cc6191)

---

## Automating Testing

---

---
