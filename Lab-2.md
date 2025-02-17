## Prerequisites

In oder to complete this lab, you need to have the following installed:
- a browser, to access GitHub Codespaces

<details><summary>If you want to run everything locally</summary>

- [git](https://git-scm.com/downloads)
- java 21
- [docker](https://www.docker.com/products/docker-desktop/)
- make
- [IntelliJ](https://www.jetbrains.com/idea/download/#section=mac)
- [Postman](https://www.postman.com/downloads/) (or any other tool to create & send HTTP requests; `curl` works just fine)
- [Gradle](https://github.com/UNIBUC-PROD-ENGINEERING/service/blob/main/documentation/GRADLE.md)

</details>

## Detailed introduction in the code example

* We will go in detail over each piece in the code example
    * How the `build.gradle` file is structured and what does it contain
    * How are API endpoints managed using Spring Boot
    * How the interaction with MongoDB happens, _i.e._ how you insert and extract data
    * How we configure application properties like MongoDB endpoint

* Build the code and run it in debug mode
    * Start MongoDB ADMIN, add data to MongoDB and query it from the application API
* Discuss where and how you can extend the application
* Introduce [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) as an API testing tool

## Discussions with each team

* We will allocate ~5 minutes for each team

## Homework  assignment 

* Implement basic application functionality until next Lab
  * Implement at least one complete functionality, involving both the API and the database
  * We dedicate two labs for implementing the complete application functionality

### Assignment requirements

* Software as a service application will expose all functionality through APIs
* Data will be stored and retrieved from a persistent database engine (MongoDB is the default, but you can use a relational
  database such as MySQL or PostgreSQL if you want) deployed separately from the API 
* **The application should NOT be very complex in terms of functionality** (but neither too simplistic). Focus will be on the things built around it: testing, monitoring, alerting, CI/CD.

## Useful docs
* https://www.baeldung.com/rest-with-spring-series