## Labs detail || Pipeline Section

In this lab we will try to explore the concepts of Continuous Integration orchestrated by Jenkins. We would be primarily exploring below aspects of Continuous Integration
* Code Stability
* Code Quality
> * Dockerfile linting
> * Bug Scanning
> * PMD
> * FindBug
* Testing
> * Unit Testing
> * Code Coverage
* Security Analysis
> * Credentials Scanning
> * OWASP analysis
* Artefact Generation
> * Application artefact(war/jar) creation
> * Docker Image generation
* Artefact publishing
> * Repository Server
> * Docker registry 

 
* Unit Testing 

## Must Do :

In this lab we have to implement Jenkins Pipeline exploring basic elements of the pipeline :

- Create a Jenkins Pipeline for [OT-Microservice "Salary" Application](https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git)
    - Try implementing with both types of pipelines : Declarative and Scripted.

<div align="center">
  <img src="https://www.jenkins.io/doc/book/resources/pipeline/new-item-creation.png" height="450" width="750">
</div>

- Add a Stage in the pipeline to perform to Code stability.

- Add a Stage in the pipeline to perform code quality analysis.

- Add a Stage in the pipeline to perform code coverage analysis.

- Add a Stage in the pipeline to generate reports for code quality & analysis and publish them to S3 bucket.

<div align="center">
  <img src="https://devops.com/wp-content/uploads/2018/07/Screen-Shot-2018-07-30-at-7.56.54-AM.png" height="450" width="750">
</div>

- Try exploring multiple parameters, features and Plugins and use them with your existing pipeline job.

- Ensure that your pipeline should look like this.

<div align="center">
  <img src="https://i.stack.imgur.com/2EH9L.png" height="450" width="750">
</div>


## Good To Do :

- Try implementing similarly for each Application of the OT-Microservices (GoLang, Python)


