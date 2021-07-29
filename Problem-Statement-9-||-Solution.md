# Problem Statement 9 || Solution

## Task 1: Create a Dockerfile for the Spring3Hibernate application, so that it can run in container mode.

### Step 1: Create a Dockerfile for the Spring3Hibernate application and check if it is running or not.
1.1.1: Create a Dockerfile for Spring3Hibernate
```bash
FROM maven:3.3-jdk-8 as builder
COPY . /usr/src/mymaven/
WORKDIR /usr/src/mymaven/
RUN mvn clean package

FROM tomcat:7-jre7-alpine
MAINTAINER "opstree <opstree@gmail.com>"
RUN rm -rf /usr/local/tomcat/webapps/*
COPY --from=builder /usr/src/mymaven/target/Spring3HibernateApp.war /usr/local/tomcat/webapps/ROOT.war
WORKDIR /usr/local/tomcat/webapps/
EXPOSE 8080
```
1.1.2: Build the image from the above Dockerfile using the command ``` docker build -t spring -f Dockerfile . ```

1.1.3: Run the container from the image built from Step 1.1.2 using command ``` docker run -itd --name spring -p 8080:8080 spring```

![](https://github.com/tanya-sapra/Demo-Lab/blob/main/gl/spring3hibernate.png)

1.1.4: Now if you will try to add the Employee and check, it will not work because the data added by you is not getting stored anywhere. So for that now we will create a Database.

## Task 2: Set up MySQL as a database container and define the database properties inside the Spring3Hibernate application.

Step 2.1. Create a Dockerfile for the Database called ``` Dockerfile.mysql ``` and check if it is running or not.
```bash
FROM centos/mysql-57-centos7
ENV MYSQL_USER=root
ENV MYSQL_PASSWORD=password
ENV MYSQL_DATABASE=employeedb
```

Step 2.2: Now add the Database details in the database.properites file
```bash
database.driver=com.mysql.jdbc.Driver
database.url=jdbc:mysql://mysql:3306/employeedb
database.user=root
database.password=password
hibernate.dialect=org.hibernate.dialect.MySQLDialect
hibernate.show_sql=true
hibernate.hbm2ddl.auto=update
upload.dir=c:/uploads
```

Step 2.3: Build the image from the above Dockerfile using the command ``` docker build -t mysql -f Dockerfile.mysql . ```

Step 2.4: We can run the elasticsearch container using the command ``` docker run -itd --name mysql -p 3306:3306 mysql ```

## Task 3: Till now we are using everything in a default network, ideally, as a better practice, we should create a separate network for the same. Create a network called "ot-docker" and deploy the application inside this network. Make sure these applications can communicate using the name of the container.

Step 3.1: Create a network called "ot-docker" using the command:
``` docker network create ot-docker ```

Step 3.2: We now want to add our containers to the newly created network so that they can communicate with each other. We will use commands:
```bash 
docker run -itd --name spring -p 8080:8080 --network ot-docker spring 
```
```bash 
docker run -itd --name mysql -p 3306:3306 --network ot-docker mysql 
```

Step 3.3: After the containers are running, to confirm their communication we can login to any one of the containers and ping the other using their name. For this we will use the command:
```bash
docker exec -it spring bash 
```
```bash
ping mysql 
```

Step 3.4: Now since they are communicating with each other in the same network we will now create a docker-compose file.

## Task 4: Create a docker-compose file to set up MySQL as a database, Spring3Hibernate application, and a network called "ot-docker-compose".

Step 4.1: Create a docker-compose.yml file
```bash
version: '3'
services:
  spring:
    build:
      context: . 
      dockerfile: Dockerfile
    ports:
      - '8080:8080'
    restart: always
    depends_on: 
      - mysql

  mysql:
    build:
      context: .
      dockerfile: Dockerfile.mysql
    expose:
      - 3306
    restart: always
    volumes:
       - mysql:/var/lib/mysql 
    
volumes:
  mysql:
```

Step 4.2: To run a docker-compose file you should have docker-compose installed in your systems.
> * For the reference of [Docker Compose Installation.](https://docs.docker.com/compose/install/)

Step 4.3: Now we will run our docker-compose.yml file using command ```docker-compose up```

Step 4.4: Once both the containers are up and running, you will see that now you are able to list your employees as well.

