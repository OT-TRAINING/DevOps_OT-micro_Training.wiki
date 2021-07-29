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

1.1.4: Now try adding 
