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

As already discussed in this 10 days workshop we would be covering a n tier micro service application. In this lab we will try to implement Continuous Integration of the microservices.

* Create a Jenkins Pipeline for [OT-Microservice "Salary" Application](https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git)
* Ideally the pipeline should something like below pipeline, though you may choose to have you own view of Pipeline, but make sure it should cover major aspects of CI.
    
![](./img/shared-library-output.png)




## Good To Do :

- Try implementing similarly for each Application of the OT-Microservices (GoLang, Python)


