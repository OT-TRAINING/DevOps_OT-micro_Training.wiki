## Labs detail || Pipeline Section

In this lab we will try to explore the concepts of Continuous Integration orchestrated by Jenkins. We would be primarily exploring below aspects of Continuous Integration


## Must Do :

As already discussed in this 10 days workshop we would be covering a n tier micro service application. In this lab we will try to implement Continuous Integration of the microservices.

* Create a Jenkins Pipeline for [OT-Microservice "Salary" Application](https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git)

*  Intializing the first stage, with checkout from your source code repository.

* Coming up with building your source code of your application.

* Then, performing Static Code Analysis and Security Checks.
  - Code Stability
  - Code Quality : A quality code is one that is clear, simple, well tested, bug-free, refactored, documented, and performant. For eg.   Dockerfile linting, Bug Scanning, PMD, FindBug.
  - Testing : Includes Unit Testing, Code Coverage the parameters metric that determines the number of lines of code that is successfully validated under a test procedure. Tools Used Sonarqube.
  - Security Analysis : Credentials Scanning, OWASP analysis.

* Now, artifact generation or packaging your application. It could be your Application artifact(war/jar) creation or a Docker Image creation.

* And finally, publishing your artifacts to : be it a artifact repository like Nexus, Artifactory or Container Image Registry.

* Ideally the pipeline should something like below pipeline, though you may choose to have you own view of Pipeline, but make sure it should cover major aspects of CI.
    
![](./img/shared-library-output.png)




## Good To Do :

- Try implementing similarly for each Application of the OT-Microservices.

> * Attendance
> * Employee


