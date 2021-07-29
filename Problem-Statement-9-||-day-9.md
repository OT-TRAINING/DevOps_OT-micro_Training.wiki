In this Lab, we will be working on creating Dockerfiles and Docker-Compose file and we will also learn about Docker Networking.

> * For the reference of [Dockerfile.](https://docs.docker.com/engine/reference/builder/)
> * For the reference of [Docker-Compose.](https://docs.docker.com/compose/)
> * For the reference of [Docker Networking.](https://docs.docker.com/network/)

### Must-Do:
   - Create a Dockerfile for the Spring3Hibernate application, so that it can run in container mode.
   - Setup MySQL as a database container and define the database properties inside the Spring3Hibernate application.
   - Till now we are using everything in a default network, ideally, as a better practice, we should create a separate network for the same. Create a network called "ot-docker" and deploy the application inside this network. Make sure these applications can communicate using the name of the container.
   - Create a docker-compose file to set up MySQL as a database, Spring3Hibernate application, and a network called "ot-docker-compose".

### Good to Do:
   - Dockerize all applications inside the ot-microservices repository.
   - Create a compose file to set up all applications as containers and make sure the application flow is working fine.
> * For the reference of [OT_Microservice.](https://github.com/opstree/spring3hibernate)