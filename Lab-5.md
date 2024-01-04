# Overview

In this lab, you'll extend the suite of tests in your project by adding integration tests. As we already discussed in the previous course, integration tests focus on integrating different layers of the application. This means no mocking is involved at this step.

# Integration Testing in Spring Boot

The integration tests need to start up a container to execute the test cases. 

Additional setup is required for this:

`@SpringBootTest` annotation is used when we need to bootstrap the entire container. The annotation works by creating the ApplicationContext that will be utilized in our tests. This means we can `@Autowire` any bean that's picked up by component scanning into our test:

```
// integration between two components: informationRepository and helloWorldService
@SpringBootTest
class HelloWorldServiceTestIT {

    @Autowired
    InformationRepository informationRepository;

    @Autowired
    HelloWorldService helloWorldService;

    @Test
    void test_buildGreetingFromInfo_returnsGreetingWithInformation() {
        // Arrange
        String title = "Overview";

        // Act
        Greeting greeting = helloWorldService.buildGreetingFromInfo(title);

        // Assert
        Assertions.assertEquals(1, greeting.getId());
        Assertions.assertEquals("Overview : This is an example of using a data storage engine" +
                " running separately from our applications server!", greeting.getContent());
    }
}
```

To make integration testing easy to automate, we should consider leveraging the mocking support provided by Spring Boot Test:

`@MockBean` creates a Mock for a specific layer: service/repository/etc, which can be used to bypass the call to the actual component:

```
// integration between framework and a developed component - helloWorldService 
@SpringBootTest
class HelloWorldServiceTestIT {

    @MockBean
    InformationRepository mockInformationRepository;

    @Autowired
    HelloWorldService helloWorldService;

    @Test
    void test_buildGreetingFromInfo_returnsGreetingWithInformation() {
        // Arrange
        String title = "Overview";

        InformationEntity informationEntity = new InformationEntity(title, "other description");

        when(mockInformationRepository.findByTitle(title)).thenReturn(informationEntity);

        // Act
        Greeting greeting = helloWorldService.buildGreetingFromInfo(title);

        // Assert
        Assertions.assertEquals(1, greeting.getId());
        Assertions.assertEquals("Overview : other description!", greeting.getContent());
    }
}
```

# Cucumber Spring Integration

Cucumber is a very powerful testing framework, which enables developers to write high-level use cases in plain text that can be verified by non-technical stakeholders, and turn them into executable tests, written in a language called Gherkin.

* Set-up framework dependencies in build.gradle file
```
runtimeOnly "org.junit.vintage:junit-vintage-engine:5.8.2"
testImplementation 'io.cucumber:cucumber-java:6.8.0'
testImplementation 'io.cucumber:cucumber-junit:6.8.0'
testImplementation 'io.cucumber:cucumber-spring:6.8.0'
```
* Configuration

Write a Scenario using Gherkin steps in file with .feature extension located in src/test/resources (eg. helloWorld.feature):
```
Feature: greeting is displayed on hello-world
  Scenario: client makes call to GET /hello-world
    When the client calls /hello-world
    Then the client receives status code of 200
    And the client receives response Hello, Stranger!
```

Tell Cucumber where the scenario is placed:

```
@RunWith(Cucumber.class)
@CucumberOptions(features = "src/test/resources")
public class HelloWorldE2E {
}
```

Write Step Definitions for the scenario:
```
@CucumberContextConfiguration
@SpringBootTest()
public class HelloWorldSteps {

    ....

    @Given("^the client calls /hello-world")
    public void the_client_issues_GET_hello() {
        executeGet("http://localhost:8080/hello-world");
    }
  
    ....
}
```

Run the test `HelloWorldE2E` and check if scenario was reported as passing.

# Performance tests - Testing the Java API with JMeter

1. Set-up JMeter: https://jmeter.apache.org/usermanual/get-started.html#install

   If you have issues with JMeter GUI try to switch the look and feel to **System** from _Options -> Look and feel -> System_;

   * JMeter terminology:

     **Test Plan** = root element of JMeter;

     **Thread Groups** = entry points for all of the tests, eg: no of user requests we want to simulate; _A Test Plan can contain
     several Thread Groups and all these thread groups in the test plan can run concurrently by default._

     **Sampler controllers** = components that can be used to send the request to the server and wait for the response.
     These include HTTP, FTP, JDBC, LDAP, and so on; 

     **Listeners** = components that can gather results and show the summary reports. They allow you to save the data either
     in XML or CSV format.

2. Define performance tests: 

   Use the JMeter terminology and find more information in the [documentation](https://jmeter.apache.org/usermanual/get-started.html).
   An example on how to create a performance test for a web app can be found [here](https://jmeter.apache.org/usermanual/build-web-test-plan.html).

   ![Screen Shot 2022-03-15 at 18 16 40](https://user-images.githubusercontent.com/61543799/158423444-4153d0f1-a6fa-4749-962a-4f8e35cbe72d.png)

   ⚠️ If you run your service in a Github codespace, you need to authenticate your request as described [here](https://docs.github.com/en/codespaces/developing-in-a-codespace/forwarding-ports-in-your-codespace#using-command-line-tools-and-rest-clients-to-access-ports):
   - get the Github token from the codespace: `echo $GITHUB_TOKEN`
   - add it to the HTTP request in the `X-Github-Token` header

There are other tools that can be used for performance testing (such as **Gatling**: https://github.com/gatling/gatling). You can use any tool you are familiar with or you find more intuitive.

# Assignment requirements:

* Each member of the team should implement at least 1 integration test and 1 performance test for the application. Explore test results and fix any failed test cases.

***

Useful Resources: 
* https://spring.io/guides/gs/testing-web/
* https://cucumber.io/docs/guides/10-minute-tutorial/
* https://jmeter.apache.org/usermanual/build-web-test-plan.html
* https://medium.com/javarevisited/rest-api-load-performance-testing-using-apache-jmeter-63605572e862
* [Apache JMeter Listener Tutorial](https://www.youtube.com/playlist?list=PLMPJ2amkI7xP7epGnibfWrsBtXUTWmDcB)
* [JMeter listeners reference](https://jmeter.apache.org/usermanual/component_reference.html#listeners)
