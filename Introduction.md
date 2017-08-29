# Overview

This course takes you, step-by-step, from a local build of a simple application to a full-fledged 
delivery pipeline. The course has two parts, the course wiki for instructions and the git repository 
for the sample project and associated tools. 

# Prerequisites

You will need the following hardware/software in order to participate in this course
* Computer/Laptop with at least 12 GB of RAM and 30 GB of free disk space
* JDK 8
* Git
* Maven 3
* Docker Community Edition (version at least 17.06) and Docker Compose (version at least 14.0)
* (Optionally) your favorite IDE

## Windows

* JDK 8 (e.g. http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* Maven 3 (http://apache.mirrors.spacedump.net/maven/maven-3/3.5.0/binaries/apache-maven-3.5.0-bin.zip)
* Git-2.14 or later (https://git-scm.com/download/win)
* Docker (https://docs.docker.com/docker-for-windows/install/#download-docker-for-windows)

In order to assure that you have everything in place to participate in this course, open a command shell
and perform the following steps:

```
git clone https://github.com/crispab/continuous-delivery-course.git
cd continuous-delivery-course/tools
git checkout 1-local-build
docker-compose up -d
cd ../code
mvn clean install
mvn spring-boot:run
```

Once all tools have been started (use `docker ps`), roughly 5 to 10 minutes, got the following URLs:
* Jenkins: http://localhost:8080
* Nexus: http://localhost:8081
* GitLab: http://localhost:8050 (please retry to reload the page a few times if it does not appear immediately)
* Our sample application: http://localhost:8090/customers
