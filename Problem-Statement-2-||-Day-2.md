## Lab Details || AWS CodeCommit, Code Deploy, and Code Pipeline

In this lab we will try to explore the concepts of CI orchestrated by AWS. We would be primarily exploring below Components of CI using AWS

* AWS CodeCommit
* AWS CodeBuild and Buildspec Yaml Configuration
* AWS CodePipeline

## Must Do :

As already did in the previous workshop we would be implementing CI/CD of the microservice using AWS CodePipeline

- Migrate your https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git to AWS CodeCommit

- Create Your first Pipeline using AWS CodePipeline, keeping Source provider as CodeCommit Repositoryfor OT-Microservice "Salary" Application.

- Using AWS CodBuild and your Buildspec.yml configuration file to build the OT-Microservice "Salary" application.

- Similarly, add all aspects of CI like code stability, code quality and security the way we did for our previous workshop session. 

- After building and performing different checks, publish your artifacts to S3 bucket.

- Ideally the pipeline components should have something like below pipeline, and make sure it should cover major aspects of CI/CD

<div align="center">
  <img src="http://techieme.in/wp-content/uploads/codedeploy.png" height="450" width="750">
</div>


## Good To Do :

* Try implementing similarly for each Application of the OT-Microservices

> * Attendance

> * Employee
