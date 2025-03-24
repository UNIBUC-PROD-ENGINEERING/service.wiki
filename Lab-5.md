# Overview

In this lab, you'll extend the suite of tests in your project by adding integration tests. As we already discussed in the previous course, integration tests focus on integrating different layers of the application. This means no mocking is involved at this step.

# Integration Testing in Spring Boot

The integration tests need to start up a container to execute the test cases. 

Using TestContainers for running tests with MongoDB involves spinning up a separate container specifically for testing purposes. A tmp Mongo Container will be handled by Testcontainers:
<img width="1727" alt="image" src="https://github.com/UNIBUC-PROD-ENGINEERING/service/assets/61597725/ca7f2588-82a3-4152-9ca2-19e2956e9acd">


Additional setup is required for this:

```java
// integration between two components: `GreetingsService` and `GreetingsController` (the requests are made using mockMvc)
// Annotation to specify that this class contains integration tests for Spring Boot application.
@SpringBootTest
// Annotation to automatically configure a MockMvc instance.
@AutoConfigureMockMvc
// Annotation to enable Testcontainers support.
@Testcontainers
// Tagging this test class as an integration test for categorization.
@Tag("IntegrationTest")
public class GreetingsControllerIntegrationTest {

    // Declaring a Testcontainers MongoDB container.
    @Container
    public static MongoDBContainer mongoDBContainer = new MongoDBContainer("mongo:5.0.2")
            // Exposing port 27017 from the MongoDB container.
            .withExposedPorts(27017)
            // Setting environment variables for MongoDB initialization.
            .withEnv("MONGO_INITDB_ROOT_USERNAME","root") // username
            .withEnv("MONGO_INITDB_ROOT_PASSWORD", "example") // password
            .withEnv("MONGO_INITDB_DATABASE", "testdb") // database name
            .withCommand("--auth"); // enabling authentication

    // Method executed once before all tests to start the MongoDB container.
    @BeforeAll
    public static void setUp() {
        mongoDBContainer.start();
    }

    // Method executed once after all tests to stop the MongoDB container.
    @AfterAll
    public static void tearDown() {
        mongoDBContainer.stop();
    }

    // Method to dynamically set MongoDB connection properties for the test environment.
    @DynamicPropertySource
    static void setProperties(DynamicPropertyRegistry registry) {
        // Constructing MongoDB connection URL with username, password, and mapped port.
        final String MONGO_URL = "mongodb://root:example@localhost:";
        final String PORT = String.valueOf(mongoDBContainer.getMappedPort(27017));

        // Adding MongoDB connection URL property to the registry.
        registry.add("mongodb.connection.url", () -> MONGO_URL + PORT);
    }

    // Autowiring MockMvc instance for HTTP request simulation.
    @Autowired
    private MockMvc mockMvc;

    // Autowiring GreetingsService for interacting with the MongoDB database.
    @Autowired
    private GreetingsService greetingsService;

    // Method executed before each test to clean up and add test data to the database.
    @BeforeEach
    public void cleanUpAndAddTestData() {
        // Creating test Greeting objects.
        Greeting greeting1 = new Greeting("1", "Hello 1");
        Greeting greeting2 = new Greeting("2", "Hello 2");

        // Saving test Greetings to the database via GreetingsService.
        greetingsService.saveGreeting(greeting1);
        greetingsService.saveGreeting(greeting2);
    }

    // Integration test to verify the endpoint for retrieving all greetings.
    @Test
    public void testGetAllGreetings() throws Exception {
        mockMvc.perform(get("/greetings"))
            // Verifying HTTP response status code is 200 OK.
            .andExpect(status().isOk())
            // Verifying content type is JSON.
            .andExpect(content().contentType(MediaType.APPLICATION_JSON))
            // Verifying there are 2 greetings returned.
            .andExpect(jsonPath("$.length()").value(2))
            // Verifying content of the first greeting.
            .andExpect(jsonPath("$[0].content").value("Hello 1"))
            // Verifying content of the second greeting.
            .andExpect(jsonPath("$[1].content").value("Hello 2"));
    }
}

```

## Run Tests

To run integration tests from the terminal, run

```shell
./gradlew testIT
```

This will run all tests annotated with `@Tag("IntegrationTest")`. See definition of the task `testIT` in `build.gradle`.

# Cucumber Spring Integration

Cucumber is a very powerful testing framework, which enables developers to write high-level use cases in plain text that can be verified by non-technical stakeholders, and turn them into executable tests, written in a language called Gherkin.

* Set-up framework dependencies in build.gradle file
```gradle
runtimeOnly "org.junit.vintage:junit-vintage-engine:5.8.2"
testImplementation 'io.cucumber:cucumber-java:6.8.0'
testImplementation 'io.cucumber:cucumber-junit:6.8.0'
testImplementation 'io.cucumber:cucumber-spring:6.8.0'
```
* Configuration

Write a Scenario using Gherkin steps in file with .feature extension located in src/test/resources (eg. helloWorld.feature):
```cucumber
Feature: greeting is displayed on hello-world
  Scenario: client makes call to GET /hello-world
    When the client calls /hello-world
    Then the client receives status code of 200
    And the client receives response Hello, Stranger!
```

Tell Cucumber where the scenario is placed:

```java
@RunWith(Cucumber.class)
@CucumberOptions(features = "src/test/resources")
public class HelloWorldE2E {
}
```

Write Step Definitions for the scenario:
```java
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
