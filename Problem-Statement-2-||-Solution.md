# Solution || Day 2

## Problem Statement

- Migrate your <https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git> to AWS CodeCommit
- Create Your first Pipeline using AWS CodePipeline, keeping Source provider as CodeCommit Repositoryfor OT-Microservice "Salary" Application.
- Using AWS CodBuild and your Buildspec.yml configuration file to build the OT-Microservice "Salary" application.
- Similarly, add all aspects of CI like code stability, code quality and security the way we did for our previous workshop session.
- After building and performing different checks, publish your artifacts to S3 bucket.
- Ideally the pipeline components should have something like below pipeline, and make sure it should cover major aspects of CI/CD

## Solution

### Setting up AWS CODECOMMIT

**Step 1: Setup git based Repository on AWS CODECOMMIT:**  Browse the CodeCommit service in AWS and create a repository.
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day2step1.png" width="750"></kbd>
</div>
</br>

**Step 2: Migrate code of Employee-Application to git based repository on CodeCommit just created above **</br>

2.1: Browse **IAM service > Users > [your user name] > Security credentials**
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day2step2.1.png" width="750"></kbd>
</div>

2.2: Generate HTTPS Git credentials for AWS CodeCommit
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day2step2.2.png" width="750"></kbd>
</div>

2.3: Clone the git repository in your workspace using the generted HTTPS Git credentials

2.4: Add the code to the clonned repository and push the changes to the repository.
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day2step2.4.png" width="750"></kbd>
</div>

### Setting up AWS CODEBUILD

**Step 3: Initializing our CODEBUILD project**</br>

3.1: Browse CodeBuild and create your first build project.
Intialize your project with providing source code repository and in our case it will be our CodeCommit repository.
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day2step3.1.1.png" width="750"></kbd>
</div>
 - Here we are providing an environment, with the standard and default configurations where all your build codes would run for your Employee-Application.
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day2step3.1.2.png" width="750"></kbd>
</div>
- Here we need Buildspec.yml configuration, which defines your phases. And after that we need to define do we need to publish artefacts or not. Here we will be using S3 bucket.
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day2step3.1.3.png" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day2step3.1.4.png" width="750"></kbd>
</div>

3.2: Create CodeBuild configuration file, CODEBUILD service  uses "buildspec.yaml" file for build configuration. Create a "buildspec.yaml" file in the root directory of repository and push the changes to git repository.
```yaml
version: 0.2
phases:
  build:
    commands:
      - echo "Welcome to opstree Labs"
```
3.3: Start build for the CODEDEPLOY project
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day2step3.3.1.png" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day2step3.3.2.png" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day2step3.3.3.png" width="750"></kbd>
</div>

### Setting up AWS CODEPIPELINE

**Step 4: Setup our CODEPIPELINE project**: Browse CodePipeline and create your firt pipeline
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day2step4.1.png" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day2step4.2.png" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day2step4.3.png" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day2step4.4.png" width="750"></kbd>
</div>
