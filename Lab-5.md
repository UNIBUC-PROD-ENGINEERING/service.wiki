# Lab 5 - Integration, E2E & Performance Testing

## Introduction

Welcome to Lab 5! You've successfully implemented your application and added unit tests. Now it's time to expand your testing strategy with integration tests, end-to-end (E2E) tests, and performance tests.

While unit tests verify individual components in isolation, integration tests ensure that multiple components work together correctly. E2E tests validate entire user flows, and performance tests ensure your application can handle real-world load.

### Objectives

- Understand the difference between unit, integration, and E2E tests
- Use Testcontainers for integration testing with MongoDB
- Write integration tests for API endpoints with real database
- Implement behavior-driven development (BDD) with Cucumber
- Write feature files in Gherkin syntax
- Perform performance testing with JMeter
- Analyze performance test results
- Understand testing strategy and when to use each test type

### Prerequisites

- Completed Labs 1-4
- Working application with unit tests
- Test coverage >80%

---

## Part 1: Understanding Integration Testing

### Task 1.1: Unit vs Integration vs E2E Tests

**Comparison:**

| Aspect | Unit Test                  | Integration Test                       | E2E Test                  |
|--------|----------------------------|----------------------------------------|---------------------------|
| **Scope** | Single unit (method/class) | Multiple components                    | Entire system             |
| **Dependencies** | Mocked                     | Real or containers                     | All real                  |
| **Speed** | Very fast (ms)             | Medium (seconds)                       | Slow (seconds to minutes) |
| **Database** | Mocked                     | Real (in this project, Testcontainers) | Real                      |
| **Network** | No                         | Sometimes                              | Yes                       |
| **Cost** | Low                        | Medium                                 | High                      |
| **Quantity** | Many (IE hundreds)         | Some (IE tens)                         | Few (IE 5-10)             |
| **Maintenance** | Easy                       | Medium                                 | Hard                      |

**When to use each:**

**Unit Tests:**
- Testing business logic
- Testing algorithms
- Testing utility methods
- Testing validation rules
- Fast feedback during development

**Integration Tests:**
- Testing database operations
- Testing API endpoints with real DB
- Testing multiple components together
- Testing data persistence
- Testing transactions

**E2E Tests:**
- Testing critical user journeys
- Testing complete workflows
- Testing system behavior
- Smoke tests for deployment
- Acceptance criteria validation

---

## Part 2: Setting Up Integration Tests

### Task 2.1: Testcontainers Dependencies

Testcontainers starts real Docker containers for testing (in this project, a MongoDB database).

**Note in `build.gradle`:**

```gradle
dependencies {
	def testcontainersVersion = "2.0.3"
    
    // Integration tests - test containers dependencies
    testImplementation "org.testcontainers:testcontainers:$testcontainersVersion"
    testImplementation "org.testcontainers:testcontainers-mongodb:$testcontainersVersion"
    ...
}
```

### Task 2.2: Integration Test Base Class

Using a base class for integration tests allows us to set up and tear down the MongoDB container only once for all tests, and to configure Spring Boot to connect to it. 

A main advantage of this class would be that we only need to define shared logic of all tests, such as database connections, in a single location. It will then be reusable by all inheriting tests.

**Note `src/test/java/ro/unibuc/prodeng/IntegrationTestBase.java`:**

```java
package ro.unibuc.prodeng;

import org.junit.jupiter.api.Tag;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.testcontainers.containers.MongoDBContainer;
import org.testcontainers.junit.jupiter.Testcontainers;

/**
 * Base class for integration tests that need a real MongoDB database.
 * Uses Testcontainers to spin up a MongoDB instance in Docker.
 */
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureMockMvc
@Testcontainers
@Tag("IntegrationTest")
public abstract class IntegrationTestBase {
   private static final MongoDBContainer mongoDBContainer =
           new MongoDBContainer("mongo:6.0.20")
                   .withExposedPorts(27017)
                   .withSharding()
                   .withLabel("ro.unibuc.prodeng", "integration-test-mongo");

   static {
      mongoDBContainer.start();
   }

   @DynamicPropertySource
   static void setProperties(DynamicPropertyRegistry registry) {
      String mongoUrl = "mongodb://localhost:" + mongoDBContainer.getMappedPort(27017);
      registry.add("mongodb.connection.url", () -> mongoUrl);
   }
}
```

**What this does:**
- Starts a real MongoDB container before tests
- Configures Spring Boot to connect to test container
- Provides common setup for all integration tests
- Stops container after all tests complete

### Task 2.3: Gradle Configuration for Integration Tests

**Note in `build.gradle`:**

```gradle
task testIT(type: Test) {
	outputs.dir snippetsDir
	outputs.upToDateWhen { false }

	useJUnitPlatform {
		includeTags "IntegrationTest"
	}
}
```

The task `testIT` will thus run all tests annotated with `@Tag("IntegrationTest")`.

**Usage:**

```bash
# Run only integration tests (slower)
./gradlew testIT

# Run only unit tests (faster)
./gradlew test

# Run unit and integration tests
./gradlew test testIT
```

> **Note:** Since integration tests here use test containers relying on Docker, they rely on Docker to be active. Make sure Docker is running (IE on a local setup, open Docker Desktop. Codespaces will automatically start up Docker soon after container initialization). Validate by running `docker ps`.

---

## Part 3: Writing Integration Tests

### Task 3.1: Controller Integration Test Template

**Create `src/test/java/ro/unibuc/prodeng/controller/UserControllerIntegrationTest.java`:**

```java
package ro.unibuc.prodeng.controller;

import com.fasterxml.jackson.databind.ObjectMapper;

import ro.unibuc.prodeng.IntegrationTestBase;
import ro.unibuc.prodeng.repository.UserRepository;
import ro.unibuc.prodeng.request.CreateUserRequest;

import org.junit.jupiter.api.*;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@DisplayName("UserController Integration Tests")
class UserControllerIntegrationTest extends IntegrationTestBase {

   @Autowired
   private MockMvc mockMvc;

   @Autowired
   private UserRepository userRepository;

   @Autowired
   private ObjectMapper objectMapper;

   // clean database before each test
   @BeforeEach
   void cleanUp() {
      userRepository.deleteAll();
   }
   
   // tests go here
}
```

**Key differences from unit tests:**
- ❌ No mocking - real components
- ✅ Real database (MongoDB in Docker)
- ✅ Tests actual data persistence
- ✅ Tests full request/response cycle

### Task 3.2: Writing Integration Tests

Write a shared test method to make test code more readable and avoid repeating logic between tests:

```java
    private String createUser(String name, String email) throws Exception {
        CreateUserRequest request = new CreateUserRequest(name, email);

        String response = mockMvc.perform(post("/api/users")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.name").value(name))
                .andExpect(jsonPath("$.email").value(email))
                .andExpect(jsonPath("$.id").exists())
                .andReturn().getResponse().getContentAsString();

        return objectMapper.readTree(response).get("id").asText();
    }
```

Then use it in tests:

```java
@Test
void testCreateAndGetUser_validUserCreation_retrievesUserSuccessfully() throws Exception {
   // Arrange
   String userId = createUser("Alice", "alice@example.com");

   // Act & Assert
   mockMvc.perform(get("/api/users/" + userId))
           .andExpect(status().isOk())
           .andExpect(jsonPath("$.name").value("Alice"))
           .andExpect(jsonPath("$.email").value("alice@example.com"));
}

@Test
void testUpdateUserWithPut_validUserData_updatesUserSuccessfully() throws Exception {
   // Arrange
   String userId = createUser("Alice", "alice@example.com");

   // Act & Assert
   mockMvc.perform(put("/api/users/" + userId)
                   .contentType(MediaType.APPLICATION_JSON)
                   .content("{\"name\":\"Alicia\"}"))
           .andExpect(status().isOk())
           .andExpect(jsonPath("$.name").value("Alicia"))
           .andExpect(jsonPath("$.email").value("alice@example.com"));
}
```

<details>
<summary><b>More Examples (Click to expand)</b></summary>

### Testing Read Operations


```java
@Test
void testGetAllUsers_multipleUsersExist_returnsAllUsers() throws Exception {
   // Arrange
   createUser("Alice", "alice@example.com");
   createUser("Bob", "bob@example.com");

   // Act & Assert
   mockMvc.perform(get("/api/users"))
           .andExpect(status().isOk())
           .andExpect(jsonPath("$.length()").value(2));
}
```

### Testing Update and Delete Operations

```java
@Test
void testChangeNameWithPatch_validNameChange_updatesNameSuccessfully() throws Exception {
   // Arrange
   String userId = createUser("Alice", "alice@example.com");

   // Act & Assert
   mockMvc.perform(patch("/api/users/" + userId + "/name")
                   .contentType(MediaType.APPLICATION_JSON)
                   .content("{\"name\":\"Alicia\"}"))
           .andExpect(status().isOk())
           .andExpect(jsonPath("$.name").value("Alicia"))
           .andExpect(jsonPath("$.email").value("alice@example.com"));
}

@Test
void testDeleteUser_existingUser_deletesSuccessfully() throws Exception {
   // Arrange
   String userId = createUser("Alice", "alice@example.com");

   // Act & Assert
   mockMvc.perform(delete("/api/users/" + userId))
           .andExpect(status().isNoContent());

   mockMvc.perform(get("/api/users"))
           .andExpect(status().isOk())
           .andExpect(jsonPath("$.length()").value(0));
}
```

### Testing Error Scenarios

```java
@Test
void testCreateUser_duplicateEmail_returnsBadRequest() throws Exception {
   // Arrange
   createUser("Alice", "alice@example.com");

   // Act & Assert
   CreateUserRequest duplicateRequest = new CreateUserRequest("Bob", "alice@example.com");
   mockMvc.perform(post("/api/users")
                   .contentType(MediaType.APPLICATION_JSON)
                   .content(objectMapper.writeValueAsString(duplicateRequest)))
           .andExpect(status().isBadRequest())
           .andExpect(jsonPath("$.error").value("Email already exists: alice@example.com"));
}
```

</details>

---

## Part 4: Behavior-Driven Development with Cucumber

### Task 4.1: Understanding BDD and Gherkin

**BDD (Behavior-Driven Development)** describes system behavior in plain language that non-technical stakeholders can understand.

**Gherkin** is the language used to write BDD scenarios.

**Key concepts:**

```cucumber
Feature: High-level functionality
  Describes what the feature does

Scenario: Specific test case
  Given [initial context]
  When [action occurs]
  Then [expected outcome]
  And [additional conditions]
```

**Example:**

```cucumber
Feature: User Management
  As a system administrator
  I want to manage users
  So that I can control access to the system

Scenario: Create a new user
  Given I have user creation credentials
  When I create a user with name "John Doe" and email "john@example.com"
  Then the user should be saved in the system
  And I should receive a success response
```

### Task 4.2: Gradle configuration for Cucumber

**Note in `build.gradle`:**

```gradle
dependencies {
	def cucumberVersion = "7.20.1"
	def junitVersion = "5.11.4"
    
	//	E2E tests
	runtimeOnly "org.junit.vintage:junit-vintage-engine:$junitVersion"
	testImplementation 'org.apache.httpcomponents.client5:httpclient5:5.4.1'
	testImplementation "io.cucumber:cucumber-core:$cucumberVersion"
	testImplementation "io.cucumber:cucumber-java:$cucumberVersion"
	testImplementation "io.cucumber:cucumber-junit:$cucumberVersion"
	testImplementation "io.cucumber:cucumber-spring:$cucumberVersion"
}
```

```gradle
task testE2E() {
	dependsOn assemble, testClasses
	doLast {
		javaexec {
			mainClass.set("io.cucumber.core.cli.Main")
			classpath = configurations.cucumberRuntime + sourceSets.main.output + sourceSets.test.output
			args = [
					'--plugin', 'pretty',
					'--plugin', 'html:target/cucumber-report.html',
					'--glue', 'ro.unibuc.prodeng.e2e',
					'src/test/resources']
		}
	}
}
```

Run E2E tests with:

```bash
./gradlew testE2E
```

> **Warning:** E2E test setup in this project requires the application to be running! Make sure to start your application before running Cucumber tests.

Open `build/reports/cucumber/cucumber-report.html`.

**Cucumber report shows:**
- Feature descriptions
- Scenario results (passed/failed)
- Step-by-step execution
- Failure details
- Execution time

### Task 4.3: Create Feature File

**Create `src/test/resources/users.feature`:**

```gherkin
@E2E
Feature: user management
  Scenario: client creates and retrieves users
    When the client creates a user named "Anakin" with email anakin@jedi.org
    Then the user response status code is 201
    When the client creates a user named "Obi-Wan" with email obiwan@jedi.org
    Then the user response status code is 201
    When the client retrieves all users
    Then the client can see at least 2 users

  Scenario: client retrieves user by id
    Given a user named "Yoda" with email yoda@jedi.org exists
    When the client retrieves the user by id
    Then the user response status code is 200
    And the user has name "Yoda" and email yoda@jedi.org

  Scenario: client retrieves user by email
    Given a user named "Mace" with email mace@jedi.org exists
    When the client retrieves the user by email mace@jedi.org
    Then the user response status code is 200
    And the user has name "Mace" and email mace@jedi.org

  Scenario: client updates user name
    Given a user named "Padme" with email padme@naboo.org exists
    When the client changes the user name to "Queen Amidala"
    Then the user response status code is 200
    And the user has name "Queen Amidala" and email padme@naboo.org

  Scenario: client deletes user
    Given a user named "Jar Jar" with email jarjar@naboo.org exists
    When the client deletes the user
    Then the user response status code is 204
    When the client tries to retrieve the deleted user by id
    Then the user response status code is 404

  Scenario: client cannot create duplicate email
    Given a user named "Qui-Gon" with email quigon@jedi.org exists
    When the client tries to create a user named "Qui-Gon Clone" with email quigon@jedi.org
    Then the user response status code is 400
```

### Task 4.4: Implement Step Definitions

**Note `src/test/java/ro/unibuc/prodeng/e2e/CucumberSpringConfiguration.java`:**

```java
package ro.unibuc.prodeng.e2e;

import io.cucumber.spring.CucumberContextConfiguration;
import org.springframework.boot.test.context.SpringBootTest;

@CucumberContextConfiguration
@SpringBootTest(classes = CucumberSpringConfiguration.class)
public class CucumberSpringConfiguration {
   // Empty configuration - we don't need Spring context for E2E tests
   // since we're calling an already running server via REST
}
```

**Create `src/test/java/ro/unibuc/prodeng/e2e/steps/UserSteps.java`:**

```java
package ro.unibuc.prodeng.e2e.steps;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import io.cucumber.java.After;
import io.cucumber.java.en.Given;
import io.cucumber.java.en.Then;
import io.cucumber.java.en.When;
import org.springframework.http.*;
import org.springframework.http.client.HttpComponentsClientHttpRequestFactory;
import org.springframework.web.client.HttpClientErrorException;
import org.springframework.web.client.RestTemplate;
import ro.unibuc.prodeng.request.ChangeNameRequest;
import ro.unibuc.prodeng.request.CreateUserRequest;
import ro.unibuc.prodeng.response.UserResponse;

import java.util.ArrayList;
import java.util.List;

import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.greaterThanOrEqualTo;
import static org.hamcrest.Matchers.is;

public class UserSteps {

   private static final String BASE_URL = "http://localhost:8080";

   private final RestTemplate restTemplate = new RestTemplate(new HttpComponentsClientHttpRequestFactory());
   private final ObjectMapper objectMapper = new ObjectMapper();

   private ResponseEntity<String> latestResponse;
   private final List<String> createdUserIds = new ArrayList<>();
   private String lastCreatedUserId;
   private UserResponse lastRetrievedUser;

   @After
   public void cleanup() {
      // Clean up users created during tests
      for (String userId : createdUserIds) {
         try {
            restTemplate.delete(BASE_URL + "/api/users/" + userId);
         } catch (Exception e) {
            // Ignore errors during cleanup
         }
      }
      createdUserIds.clear();
   }

   @Given("a user named {string} with email {word} exists")
   public void createUserForTest(String name, String email) throws Exception {
      CreateUserRequest request = new CreateUserRequest(name, email);
      HttpHeaders headers = new HttpHeaders();
      headers.setContentType(MediaType.APPLICATION_JSON);
      HttpEntity<CreateUserRequest> entity = new HttpEntity<>(request, headers);

      ResponseEntity<String> response = restTemplate.postForEntity(BASE_URL + "/api/users", entity, String.class);
      UserResponse user = objectMapper.readValue(response.getBody(), UserResponse.class);
      createdUserIds.add(user.id());
      lastCreatedUserId = user.id();
   }

   @When("the client creates a user named {string} with email {word}")
   public void createUser(String name, String email) throws Exception {
      CreateUserRequest request = new CreateUserRequest(name, email);
      HttpHeaders headers = new HttpHeaders();
      headers.setContentType(MediaType.APPLICATION_JSON);
      HttpEntity<CreateUserRequest> entity = new HttpEntity<>(request, headers);

      latestResponse = restTemplate.postForEntity(BASE_URL + "/api/users", entity, String.class);
      UserResponse user = objectMapper.readValue(latestResponse.getBody(), UserResponse.class);
      createdUserIds.add(user.id());
      lastCreatedUserId = user.id();
   }

   @When("the client tries to create a user named {string} with email {word}")
   public void tryCreateUser(String name, String email) {
      CreateUserRequest request = new CreateUserRequest(name, email);
      HttpHeaders headers = new HttpHeaders();
      headers.setContentType(MediaType.APPLICATION_JSON);
      HttpEntity<CreateUserRequest> entity = new HttpEntity<>(request, headers);

      try {
         latestResponse = restTemplate.postForEntity(BASE_URL + "/api/users", entity, String.class);
      } catch (HttpClientErrorException e) {
         latestResponse = ResponseEntity.status(e.getStatusCode()).body(e.getResponseBodyAsString());
      }
   }

   @When("the client retrieves all users")
   public void retrieveAllUsers() {
      latestResponse = restTemplate.getForEntity(BASE_URL + "/api/users", String.class);
   }

   @When("the client retrieves the user by id")
   public void retrieveUserById() throws Exception {
      latestResponse = restTemplate.getForEntity(BASE_URL + "/api/users/" + lastCreatedUserId, String.class);
      lastRetrievedUser = objectMapper.readValue(latestResponse.getBody(), UserResponse.class);
   }

   @When("the client retrieves the user by email {word}")
   public void retrieveUserByEmail(String email) throws Exception {
      latestResponse = restTemplate.getForEntity(BASE_URL + "/api/users/by-email?email=" + email, String.class);
      lastRetrievedUser = objectMapper.readValue(latestResponse.getBody(), UserResponse.class);
   }

   @When("the client changes the user name to {string}")
   public void changeUserName(String newName) throws Exception {
      ChangeNameRequest request = new ChangeNameRequest(newName);
      HttpHeaders headers = new HttpHeaders();
      headers.setContentType(MediaType.APPLICATION_JSON);
      HttpEntity<ChangeNameRequest> entity = new HttpEntity<>(request, headers);

      latestResponse = restTemplate.exchange(BASE_URL + "/api/users/" + lastCreatedUserId + "/name",
              HttpMethod.PATCH, entity, String.class);
      lastRetrievedUser = objectMapper.readValue(latestResponse.getBody(), UserResponse.class);
   }

   @When("the client deletes the user")
   public void deleteUser() {
      latestResponse = restTemplate.exchange(BASE_URL + "/api/users/" + lastCreatedUserId,
              HttpMethod.DELETE, null, String.class);
   }

   @When("the client tries to retrieve the deleted user by id")
   public void tryRetrieveDeletedUser() {
      try {
         latestResponse = restTemplate.getForEntity(BASE_URL + "/api/users/" + lastCreatedUserId, String.class);
      } catch (HttpClientErrorException e) {
         latestResponse = ResponseEntity.status(e.getStatusCode()).body(e.getResponseBodyAsString());
      }
   }

   @Then("the user response status code is {int}")
   public void verifyUserResponseStatusCode(int statusCode) {
      assertThat("status code is incorrect", latestResponse.getStatusCode().value(), is(statusCode));
   }

   @Then("the client can see at least {int} users")
   public void verifyUserCount(int minCount) throws Exception {
      List<UserResponse> users = objectMapper.readValue(latestResponse.getBody(), new TypeReference<List<UserResponse>>() {});
      assertThat("user count is less than expected", users.size(), greaterThanOrEqualTo(minCount));
   }

   @Then("the user has name {string} and email {word}")
   public void verifyUserDetails(String name, String email) {
      assertThat("user name is incorrect", lastRetrievedUser.name(), is(name));
      assertThat("user email is incorrect", lastRetrievedUser.email(), is(email));
   }
}
```

### Task 4.5: Run newly added Cucumber Tests

```bash
# Run Cucumber tests
./gradlew testE2E
```

---

## Part 5: Performance Testing

JMeter is a powerful tool for load testing and performance measurement. It allows you to simulate multiple users sending requests to an application and analyze how your service performs under load.

Through JMeter, tests are defined as a series of requests (samplers) that can be configured to run concurrently (thread groups) and with various parameters (timers, assertions). JMeter provides real-time results and detailed reports to help identify performance bottlenecks.

Tests in JMeter are defined via an user interface which does not require coding knowledge, then saved as XML files. Other performance testing tools use different approaches for writing tests (such as [Gatling](https://github.com/gatling/gatling), where performance tests are written as Java code). 

**You can use any tool you are familiar with or you find more intuitive.**

### Task 5.1: Installing JMeter

> **Warning:** JMeter does not work well inside Codespaces. It will need to be set up locally, but can run either against a local application instance or against one in Codespaces.

**Option 1: Download**
1. Go to [https://jmeter.apache.org/download_jmeter.cgi](https://jmeter.apache.org/download_jmeter.cgi)
2. Download the latest binary
3. Extract and run `bin/jmeter` (or `jmeter.bat` on Windows)

**Option 2: Homebrew (Mac)**
```bash
brew install jmeter
jmeter
```

**Option 3: Package Manager (Linux)**
```bash
sudo apt install jmeter  # Ubuntu/Debian
```

### Task 5.2: JMeter Terminology

Understanding key components:

**Test Plan:** Root element - contains everything

**Thread Group:** Simulates users
- Number of threads (users)
- Ramp-up period (how long to start all users)
- Loop count (how many times each user repeats)

**Samplers:** Requests to test
- HTTP Request

**Listeners:** Collect and display results
- View Results Tree
- Summary Report
- Aggregate Report
- Graph Results

**Assertions:** Validate responses
- Response code
- Response time
- Response content

**Timers:** Add delays between requests
- Constant Timer
- Gaussian Random Timer
- Uniform Random Timer

### Task 5.3: Create Your First Performance Test

**Scenario: Test user creation endpoint**

**Step 1: Start your application**

```bash
./gradlew bootRun
```

**Step 2: Open JMeter**

```bash
jmeter
```

**Step 3: Create Test Plan**

1. Right-click on "Test Plan" → Add → Threads (Users) → Thread Group
2. Configure Thread Group:
   - **Number of Threads:** 10 (10 concurrent users)
   - **Ramp-Up Period:** 10 (start 1 user per second)
   - **Loop Count:** 5 (each user makes 5 requests)
   - **Total requests:** 10 users × 5 loops = 50 requests

3. Right-click Thread Group → Add → Sampler → HTTP Request
4. Configure HTTP Request:
   - **Name:** Create User Request
   - **Protocol:** http
   - **Server Name:** localhost (or, if you're using Codespaces, get the hostname from the Ports tab or via `echo "$CODESPACE_NAME-8080.app.github.dev"`)
   - **Port:** 8080 (if using Codespaces, do NOT set. It will be contained in the URL obtained above, which will automatically forward to this port)
   - **HTTP Request:** POST
   - **Path:** /api/users
   - **Redirect Automatically** instead of the default _Follow Redirects_
   - **Body Data:**
   ```json
   {
     "name": "Test User ${__Random(1,10000)}",
     "email": "user${__Random(1,10000)}@example.com"
   }
   ```

5. Right-click HTTP Request → Add → Config Element → HTTP Header Manager
6. Add header:
   - **Name:** Content-Type
   - **Value:** application/json

> **Warning:**  If you run your service in a Github codespace, you need to authenticate your request as described [here](https://docs.github.com/en/codespaces/developing-in-a-codespace/forwarding-ports-in-your-codespace#using-command-line-tools-and-rest-clients-to-access-ports). Get the Github token from the codespace: `echo $GITHUB_TOKEN`, then similarly add it to the HTTP request in the `X-Github-Token` header.

7. Right-click Thread Group → Add → Listener → Summary Report
8. Right-click Thread Group → Add → Listener → View Results Tree
9. Right-click Thread Group → Add → Listener → Graph Results

**Step 4: Run the test**

1. Click the green "Start" button (or Ctrl+R)
2. Watch results in real-time
3. View different listeners for different perspectives

### Task 5.4: Understanding JMeter Results

**Summary Report metrics:**

| Metric | Description | Good Value |
|--------|-------------|------------|
| **Samples** | Number of requests | Should match your config |
| **Average** | Average response time (ms) | < 200ms for simple APIs |
| **Median** | 50% of requests faster than this | < 150ms |
| **90% Line** | 90% of requests faster than this | < 500ms |
| **95% Line** | 95% of requests faster than this | < 1000ms |
| **99% Line** | 99% of requests faster than this | < 2000ms |
| **Min** | Fastest response | - |
| **Max** | Slowest response | - |
| **Error %** | % of failed requests | 0% |
| **Throughput** | Requests/second | Higher is better |
| **Received KB/sec** | Data received | Depends on response size |
| **Sent KB/sec** | Data sent | Depends on request size |

**What to look for:**

✅ **Good:**
- Error rate: 0%
- Average response time: < 200ms
- 95th percentile: < 1000ms
- Throughput: Stable and high

❌ **Bad:**
- Error rate: > 1%
- Average response time: > 1000ms
- 95th percentile: > 5000ms
- Throughput: Declining over time

### Task 5.5: Advanced JMeter Test Plan

**Create a realistic test with multiple scenarios:**

```
Test Plan
├── Thread Group 1: Normal Users (70% load)
│   ├── HTTP Request: GET /api/users
│   ├── HTTP Request: GET /api/users/${userId}
│   ├── Constant Timer: 1000ms (think time)
│   └── View Results Tree
│
├── Thread Group 2: Creating Users (20% load)
│   ├── HTTP Request: POST /api/users
│   ├── JSON Extractor: Extract userId from response
│   ├── Constant Timer: 2000ms
│   └── Summary Report
│
├── Thread Group 3: Heavy Users (10% load)
│   ├── HTTP Request: GET /api/users (all users)
│   ├── Loop through results
│   ├── HTTP Request: GET each user detail
│   └── Aggregate Report
│
└── Global Listeners
    ├── Summary Report
    ├── Response Time Graph
    └── Active Threads Over Time
```

### Task 5.6: Example Testing for Different Scenarios

**Scenario 1: Load Testing**
- Simulate normal expected load
- **Config:** 50 users, ramp-up 30s, loop 10 times
- **Goal:** Verify system handles normal load
- **Success:** Error rate < 1%, response time < 500ms

**Scenario 2: Stress Testing**
- Push system beyond normal capacity
- **Config:** 500 users, ramp-up 60s, loop 5 times
- **Goal:** Find breaking point
- **Success:** Identify maximum capacity before failures

**Scenario 3: Spike Testing**
- Sudden traffic increase
- **Config:** Start with 10 users, jump to 200, back to 10
- **Goal:** Test recovery from spikes
- **Success:** System recovers without crashes

**Scenario 4: Endurance Testing**
- Sustained load over time
- **Config:** 100 users, continuous for 30 minutes
- **Goal:** Find memory leaks, resource exhaustion
- **Success:** Stable performance over time

---

## Homework Assignment

### Requirements

By the end of this lab cycle, your project must have:

1. **One integration test per feature / team member**
   - Verification of database state

2. **At least one performance test plan per team member**
   - JMeter (or equivalent) test plan created

3. **At least one complete E2E test (optional)**
   - Cucumber feature file with scenarios
   - Step definitions implemented
   - Tests passing
   - HTML report generated

### Deliverables

- [ ] Integration tests passing (`./gradlew testIT`)
- [ ] Performance test plans committed and functional (IE `.jmx`)
- [ ] Test reports generated and accessible

---

## Useful Resources

### Integration Testing
- [Spring Boot Testing Guide](https://spring.io/guides/gs/testing-web/)
- [Testcontainers Documentation](https://www.testcontainers.org/)
- [Testing with MockMvc](https://www.baeldung.com/integration-testing-in-spring)

### BDD and Cucumber
- [Cucumber Documentation](https://cucumber.io/docs/cucumber/)
- [Cucumber with Spring Boot](https://www.baeldung.com/cucumber-spring-integration)
- [Gherkin Reference](https://cucumber.io/docs/gherkin/reference/)
- [Writing Good Gherkin](https://cucumber.io/docs/bdd/better-gherkin/)

### Performance Testing
- [JMeter Documentation](https://jmeter.apache.org/usermanual/index.html)
- [JMeter Best Practices](https://jmeter.apache.org/usermanual/best-practices.html)
- [Performance Testing Tutorial](https://www.guru99.com/performance-testing.html)
- [Load Testing Guide](https://www.baeldung.com/java-jmeter)

### Testing Strategy
- [Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)
- [Testing Best Practices](https://testing.googleblog.com/)
- [Effective Testing Strategies](https://www.baeldung.com/java-testing)

---

<details>
<summary><b>Summary (Click to expand)</b></summary>

In this lab, you learned:
- Difference between unit, integration, and E2E tests
- Setting up Testcontainers for real database testing
- Writing comprehensive integration tests
- Implementing BDD with Cucumber and Gherkin
- Performance testing with JMeter
- Analyzing and interpreting test results
- Building a complete test strategy

</details>

**Next steps:** In future labs, you'll learn about monitoring, alerting, CI/CD pipelines, and deployment strategies!

---
