## Prerequisites

In oder to complete this lab, you need to have the following installed:
- a browser, to access GitHub CodeSpaces

<details><summary>If you want to run everything locally</summary>

- [git](https://git-scm.com/downloads)
- java 11
- [docker](https://www.docker.com/products/docker-desktop/)
- make
- [IntelliJ](https://www.jetbrains.com/idea/download/#section=mac)
- [Postman](https://www.postman.com/downloads/)
- [Gradle](https://github.com/UNIBUC-PROD-ENGINEERING/service/blob/main/documentation/GRADLE.md)

</details>

## Detailed introduction in the code example

* We will go in detail over each piece in the code example
    * How the build.gradle file is structured and what does it contain
    * How are API endpoints managed using Spring Boot
    * How is the interaction with MongoDB happening, i.e. how do you insert and extract data
    * How we configure application properties like MongoDB endpoint

* Build the code from IntelliJ and run it in debug mode
    * Start MongoDB ADMIN, add data to MongoDB and query it from the application API
* Discuss where and how you can extend it
* Introduce [Postman](https://www.postman.com) as API testing tool

## Discussions with each team

* We will allocate ~5 minutes for each team

## Homework  assignment 

* Implement basic application functionality until next Lab
  * Implement at least one complete functionality, involving both the API and the database
  * We dedicate two labs for implementing the complete application functionality

### Assignment requirements

* Software as a service application will expose all functionality through APIs
* Data will be stored and retrieved from a Production-ready persistent database engine (NoSQL/SQL) deployed separately from the API 
* **The application should NOT be very complex in terms of functionality.** Focus will be on the things build around it: testing, monitoring, alerting, CI/CD.

## Useful docs
* https://www.baeldung.com/rest-with-spring-series