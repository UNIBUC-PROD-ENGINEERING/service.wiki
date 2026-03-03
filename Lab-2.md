# Lab 2 - Code Walkthrough & First Implementation

## Introduction

Welcome to Lab 2! In the previous lab, you set up your project, learned Git workflows, and documented your project goals. Now it's time to dive into the actual code!

In this lab, you'll get a detailed understanding of how the Spring Boot application works, how to interact with MongoDB, and how to build REST API endpoints. By the end of this lab, you'll start implementing your own application functionality.

### Objectives

- Understand the Spring Boot project structure
- Understand how `build.gradle` manages dependencies and build tasks
- Learn REST API development with Spring Boot
- Understand database integration with MongoDB
- Practice running the application
- Test APIs using tools such as REST Client
- Start implementing your project's core features

### Prerequisites

To complete this lab, you need:
- A browser to access GitHub Codespaces
- Completed Lab 1 (repository set up, team formed)
- Access to your team's repository

---

## Part 1: Understanding the Starter Project

### Task 1.1: Explore the Project Structure

Let's understand what's in the starter project.

**Main directories:**

```
service/
├── src/
│   ├── main/
│   │   ├── java/ro/unibuc/prodeng/
│   │   │   ├── config/             # Configuration classes
│   │   │   ├── controller/         # REST API endpoints
│   │   │   ├── exception/          # Custom exceptions
│   │   │   ├── model/              # Database entities
│   │   │   ├── repository/         # Interaction with database
│   │   │   ├── request/            # Controller request definitions
│   │   │   ├── response/           # Controller response definitions
│   │   │   ├── service/            # Business logic
│   │   │   └── ProdEngApplication  # Application startup code
│   │   └── resources/
│   │       └── application.properties  # Configuration
│   └── test/
│       ├── java/...             # Unit tests integration tests and end-to-end tests (Starting lab 4)
│       └── resources/           # Test resources, used here for end-to-end tests (lab 5)
├── infrastructure/              # Monitoring, CI/CD configs (Starting lab 8)
├── gradle/                      # Gradle wrapper - script used to execute Gradle tasks
├── build.gradle                 # Dependencies and build config
├── Dockerfile                   # Container image definition for running the application
└── docker-compose.yml          # Local development stack
```

**Exercise:**

Using the file explorer in Codespaces (or your IDE), browse through these directories. Get familiar with where different types of files are located.

### Task 1.2: Key Files to Understand

**1. `build.gradle`**
- Defines project dependencies
- Configures build tasks
- We'll explore this in detail further

**2. `application.properties`**
- Application configuration
- Database connection settings
- Server port configuration

**3. `docker-compose.yml`**
- Defines services (MongoDB, your app)
- Configures networking
- Used for local development

**Exercise:**

Open these files and skim through them. Don't worry if you don't understand everything yet - we'll cover them in detail further.

---

## Part 2: Understanding the Build System

### Task 2.1: Exploring build.gradle

**What is Gradle?**

Gradle is a build automation tool used in Java projects. It manages:
- Project dependencies (libraries your project needs)
- Build tasks (compile, test, run, package)
- Plugins that add functionality
- Project configuration

**Let's explore the `build.gradle` file:**

Open [build.gradle](https://github.com/UNIBUC-PROD-ENGINEERING/service/blob/main/build.gradle) in your Codespaces editor.

#### Section 1: Plugins

```gradle
plugins {
	id 'org.springframework.boot' version '3.4.0'
	id 'io.spring.dependency-management' version '1.1.7'
	id 'org.asciidoctor.jvm.convert' version '2.4.0'
	id 'java'
	id 'jacoco'
}
```

**Main plugins**
- `java` - Enables Java compilation and build tasks
- `org.springframework.boot` - Adds Spring Boot specific tasks
- `io.spring.dependency-management` - Manages dependency versions

#### Section 2: Project Metadata

```gradle
group = 'ro.unibuc'
version = '0.0.1-SNAPSHOT'
java {
	sourceCompatibility = JavaVersion.VERSION_21
}
```

- `group` - Your project's group ID (like a package namespace)
- `version` - Current version of your project
- `sourceCompatibility` - Java version required

#### Section 3: Repositories

```gradle
repositories {
    mavenCentral()
}
```

This tells Gradle where to download dependencies from. Maven Central is the main repository for Java libraries.

#### Section 4: Dependencies

This is where you declare all the libraries your project needs:

```gradle
dependencies {
	def cucumberVersion = "7.20.1"
	def junitVersion = "5.11.4"
	def testcontainersVersion = "2.0.3"

	implementation 'org.springframework.boot:spring-boot-starter-actuator'
	implementation 'org.springframework.boot:spring-boot-starter-web'
    ...

	runtimeOnly 'com.h2database:h2'
	runtimeOnly 'io.micrometer:micrometer-registry-prometheus'
	
	...
	testImplementation "org.junit.jupiter:junit-jupiter-api:$junitVersion"
	testRuntimeOnly "org.junit.jupiter:junit-jupiter-engine:$junitVersion"
```

**Key dependency types:**
- `implementation` - Needed for both compile and runtime
- `testImplementation` - Only needed for tests
- `compileOnly` - Only needed at compile time
- `runtimeOnly` - Only needed at runtime

**Common Spring Boot Starters:**
- `spring-boot-starter-web` - REST API support
- `spring-boot-starter-data-mongodb` - MongoDB integration
- `spring-boot-starter-test` - Testing framework

#### Section 5: Tasks

Gradle allows you to define custom tasks / commands or configure existing ones. For example:

```gradle
test {
	outputs.dir snippetsDir
	useJUnitPlatform {
		excludeTags ("IntegrationTest", "E2E")
	}
	finalizedBy jacocoTestReport
}
```

This configures how tests are run (will be expanded upon in Lab 4).

### Task 1.2: Building the Project

Let's build the project to make sure everything works.

**Using Gradle Wrapper**

The Gradle Wrapper (`gradlew`) ensures everyone uses the same Gradle version.

```bash
# On Linux/Mac
./gradlew build

# On Windows
gradlew.bat build
```

**What happens during build?**
1. Downloads dependencies
2. Compiles Java code
3. Runs unit tests
4. Packages application into a JAR file

**Expected output:**

```
BUILD SUCCESSFUL in 17s
9 actionable tasks: 9 up-to-date
```

**Exercise:**

1. Run the build command in your terminal
2. Check the `build/` directory that gets created
3. Find the JAR files in `build/libs/` - `prod-eng-0.0.1-SNAPSHOT-plain.jar` (application code without any dependencies), `prod-eng-0.0.1-SNAPSHOT.jar` (application code with dependencies - "uber jar")

### Task 2.3: Common Gradle Tasks

Here are useful Gradle tasks you'll use frequently:

```bash
# Clean build artifacts - removes build folder, so future builds can start from scratch
./gradlew clean

# Compile without running tests
./gradlew compileJava

# Run tests only
./gradlew test

# Build without tests (faster)
./gradlew build -x test

# View all available tasks
./gradlew tasks
```

**Exercise:**

Try running each of these commands and observe the output.

---

## Part 3: Application Configuration

### Task 3.1: Understanding application.properties

Open [src/main/resources/application.properties](https://github.com/UNIBUC-PROD-ENGINEERING/service/blob/main/src/main/resources/application.properties). This file contains environment-specific application settings.

**Example configuration:**

```properties
# Server Configuration
server.port=8080
spring.application.name=prod-eng-service
mongodb.connection.url=${MONGODB_CONECTION_URL:mongodb://root:example@localhost:27017}
```

`mongodb.connection.url` will be picked up from the environment variable `MONGODB_CONECTION_URL` if it is set, otherwise using the default value afterwards, `mongodb://root:example@localhost:27017`.

More information on application properties can be found [here](https://www.geeksforgeeks.org/springboot/spring-boot-application-properties/).

---

## Part 4: MongoDB Setup and Configuration

### Task 4.1: Understanding MongoDB

**What is MongoDB?**

MongoDB is a NoSQL document database. Instead of tables and rows (like SQL databases), it uses:
- **Collections** (like tables)
- **Documents** (like rows, but in JSON format)

**Why MongoDB for this project?**
- Flexible schema (easy to change data structure)
- JSON-like documents (natural for REST APIs)
- Good for rapid development

**Key concepts:**

```javascript
// A MongoDB document (similar to a JSON object)
{
  "_id": "507f1f77bcf86cd799439011",
  "name": "John Doe",
  "email": "john@example.com",
  "todos": [
    { 
        "title": "Task 1", 
        "completed": false 
    }
  ]
}
```

### Task 4.2: Starting MongoDB

**Using Docker Compose (Recommended):**

The project includes a `docker-compose.yml` file that configures MongoDB.

```bash
# Start MongoDB only
./start_mongo_only.sh
```

**Verify MongoDB is running:**

```bash
# Check running containers
docker ps

# You should see an output like below
CONTAINER ID   IMAGE           COMMAND                  CREATED         STATUS         PORTS                                             NAMES
24452e97a491   mongo:6.0.20    "docker-entrypoint.s…"   3 seconds ago   Up 2 seconds   0.0.0.0:27017->27017/tcp, [::]:27017->27017/tcp   service-mongo-1
3d9449559403   mongo-express   "/sbin/tini -- /dock…"   3 seconds ago   Up 2 seconds   0.0.0.0:8090->8081/tcp, [::]:8090->8081/tcp       service-mongo-admin-ui-1

# Stop MongoDB when done
./stop_mongo_only.sh

# Check containers again to confirm it's stopped
docker ps

# Expected output
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

### Task 4.3: MongoDB Admin Interface

**Accessing MongoDB:**

You can interact with MongoDB using:

**Mongo Express (Web UI):**
   - Mongo Express starts automatically with `./start_mongo_only.sh`
   - If running locally, access at [http://localhost:8090](http://localhost:8090)
   - If running in Codespaces, go to `Ports` -> `8090` -> `Open in Browser` (globe icon)
   - Log in with default username `unibuc`, password `adobe`
   - Browse databases, collections, and documents visually. Database `test` is where we will store our application data (will be created after starting application).

**Exercise:**

1. Start MongoDB using the script
2. Browse through the Mongo Express interface to view created databases and collections

### Task 4.4: Understanding MongoConfig.java

Open [src/main/java/ro/unibuc/prodeng/config/MongoConfig.java](https://github.com/UNIBUC-PROD-ENGINEERING/service/blob/main/src/main/java/ro/unibuc/prodeng/config/MongoConfig.java)

This class configures the MongoDB connection for Spring Boot:

```java
@Configuration
public class MongoConfig extends AbstractMongoClientConfiguration {

   @Value("${mongodb.connection.url}")
   private String connectionURL;

   @Override
   protected String getDatabaseName() {
      return "test";
   }

   @Override
   public MongoClient mongoClient() {
      MongoClientSettings mongoClientSettings = MongoClientSettings.builder()
              .applyConnectionString(new ConnectionString(connectionURL))
              .build();

      return MongoClients.create(mongoClientSettings);
   }

   @Override
   public Collection<String> getMappingBasePackages() {
      return Collections.singleton("ro.unibuc.prodeng.model");
   }
}
```

**Key points:**
- `@Configuration` - Marks this as a configuration class
- `@Value` - Injects property values from `application.properties`
- `getMappingBasePackages` - Classes under the provided package will be picked up as MongoDB collections (database entities)

---

## Part 5: Docker Compose setup

**What is Docker?**

Docker is a platform that packages applications and their dependencies into lightweight, portable containers that can run consistently across different environments.

**What is Docker Compose?**

Docker Compose is a tool for defining and running multi-container Docker applications using a YAML configuration file, allowing you to manage multiple services (like our application and database) together.

**MongoDB Configuration Example:**

The project's `docker-compose.yml` includes MongoDB configuration:

```yaml
  mongo:
    image: mongo:6.0.20
    restart: always
    ports:
      - 27017:27017
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: example
    profiles:
      - "mongo"
  mongo-admin-ui:
    image: mongo-express
    restart: always
    ports:
      - 8090:8081
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: root
      ME_CONFIG_MONGODB_ADMINPASSWORD: example
      ME_CONFIG_MONGODB_URL: mongodb://root:example@mongo:27017/
      ME_CONFIG_BASICAUTH_USERNAME: unibuc
      ME_CONFIG_BASICAUTH_PASSWORD: adobe
    profiles:
      - "mongo"
```

This configuration defines two services:
- `mongo` - The MongoDB database server running on port 27017
- `mongo-admin-ui` - Mongo Express web interface for database management on port 8090

The script `start_mongo_only.sh` contains this line:

```shell
docker compose --profile mongo up -d 
```

- `docker compose up` starts Docker services from a Docker Compose file
- `--profile mongo` ensure only services with this profile defined in Docker Compose (MongoDB and Mongo Express) will start
- `-d` makes services start in detached mode (running in background instead of in the current terminal)

Similarly, `stop_mongo_only.sh` contains the below to shut down Mongo services:

```shell
docker compose --profile mongo down
```

---

## Part 6: Understanding the Application Architecture

### Task 6.1: Spring Boot Layers

Spring Boot applications typically follow a layered architecture:

```
┌─────────────────────────────────────┐
│         Controller Layer            │  ← HTTP Endpoints (REST API)
│  (UserController, TodoController)   │
└─────────────────────────────────────┘
           ↓ calls
┌─────────────────────────────────────┐
│          Service Layer              │  ← Business Logic
│  (UserService, TodoService)         │
└─────────────────────────────────────┘
           ↓ calls
┌─────────────────────────────────────┐
│        Repository Layer             │  ← Database Access
│  (UserRepository, TodoRepository)   │
└─────────────────────────────────────┘
           ↓ queries
┌─────────────────────────────────────┐
│      Database (such as MongoDB)     │  ← Data Storage
└─────────────────────────────────────┘
```

**Layer responsibilities:**

1. **Controller Layer:**
   - Handles HTTP requests
   - Validates input
   - Returns HTTP responses
   - NO business logic here!

2. **Service Layer:**
   - Contains business logic
   - Coordinates between multiple repositories
   - Handles transactions
   - Throws business exceptions

3. **Repository Layer:**
   - Direct database access
   - CRUD operations
   - Custom queries

### Task 6.2: Data Flow Example

Let's trace a request through all layers:

**Request:** `POST /api/users` with body `{"name": "John", "email": "john@example.com"}`

**1. Controller `UserController` receives request:**

```java
@PostMapping
public ResponseEntity<UserResponse> createUser(@RequestBody CreateUserRequest request) {
    // Validate input (Spring does basic validation)
    UserEntity user = userService.createUser(request);
    return ResponseEntity.ok(new UserResponse(user));
}
```

**2. Service processes business logic:**

```java
    public UserResponse createUser(CreateUserRequest request) {
        if (userRepository.findByEmail(request.email()).isPresent()) {
            throw new IllegalArgumentException("Email already exists: " + request.email());
        }
        UserEntity user = new UserEntity(
                null, // ID will be generated by the repository
                request.name(),
                request.email()
        );
        UserEntity saved = userRepository.save(user);
        return toResponse(saved);
    }
```

**3. Repository saves to database:**

```java
@Repository
public interface UserRepository extends MongoRepository<UserEntity, String> {

   Optional<UserEntity> findByEmail(String email);
}
```

**4. MongoDB stores the document**

**5. Response flows back up:**
   - Repository → Service → Controller → HTTP Response

---

## Part 7: Building REST API Endpoints

### Task 7.1: Understanding REST APIs

**REST (REpresentational State Transfer)** is an architectural style for APIs.

**Key principles:**
- Resources identified by URLs
- Standard HTTP methods (GET, POST, PUT, DELETE)
- Stateless (each request is independent)
- JSON format for data exchange

**Common HTTP methods:**

| Method | Purpose | Example                                        |
|--------|---------|------------------------------------------------|
| GET | Retrieve data | `GET /api/users` - Get all users               |
| POST | Create new resource | `POST /api/users` - Create user                |
| PUT | Update entire resource | `PUT /api/users/123` - Update user entirely    |
| PATCH | Partial update | `PATCH /api/users/123` - Update user name only |
| DELETE | Delete resource | `DELETE /api/users/123` - Delete user          |

**HTTP Status Codes:**

| Code | Meaning | Usage |
|------|---------|-------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Invalid input |
| 404 | Not Found | Resource doesn't exist |
| 500 | Server Error | Something went wrong on server |

### Task 7.2: Analyzing UserController

Open [src/main/java/ro/unibuc/prodeng/controller/UserController.java](https://github.com/UNIBUC-PROD-ENGINEERING/service/blob/main/src/main/java/ro/unibuc/prodeng/controller/UserController.java)

Let's break down each endpoint:

#### GET /api/users - List all users

```java
@GetMapping
public ResponseEntity<List<UserResponse>> getAllUsers() {
   List<UserResponse> users = userService.getAllUsers();
   return ResponseEntity.ok(users);
}
```

- `@GetMapping` - Maps HTTP GET requests to this method
- `ResponseEntity<T>` - Wraps response with status code

**What it does:**
1. Calls service to get all users
2. Returns 200 OK with list of users

`UserResponse` is defined as below:

```java
public record UserResponse(
    String id,
    String name,
    String email
) {}
```

Each `UserResponse` will be serialized into a JSON object, and the list of user responses will be serialized into a JSON array inside the HTTP response.

#### POST /api/users - Create a user

```java
@PostMapping
public ResponseEntity<UserResponse> createUser(@Valid @RequestBody CreateUserRequest request) {
   UserResponse user = userService.createUser(request);
   return ResponseEntity.status(HttpStatus.CREATED).body(user);
}
```

**Annotations explained:**
- `@PostMapping` - Maps HTTP POST requests
- `@Valid` - applies Jakarta validation constraints defined in the `CreateUserRequest` class. If the request body does not respect those constraints, the API will return 400 Bad Request for invalid input.
- `@RequestBody` - Deserializes JSON from request body into Java object

`CreateUserRequest` is defined like below:

```java
public record CreateUserRequest(
    @NotBlank(message = "Name is required")
    String name,

    @Email(message = "Invalid email format")
    @NotBlank(message = "Email is required")
    String email
) {}
```

So 400 will be returned if `name` / `email` are blank, or if `email` is not in a valid email format.

**What controller does:**
1. Receives CreateUserRequest from JSON body
2. Calls service to create user
3. Returns 201 CREATED with created user

#### GET /api/users/{id} - Get one user

```java
@GetMapping("/{id}")
public ResponseEntity<UserResponse> getUserById(@PathVariable String id) throws EntityNotFoundException {
   UserResponse user = userService.getUserById(id);
   return ResponseEntity.ok(user);
}
```

**Annotations explained:**
- `@PathVariable` - Extracts value from URL path

**Example:** `GET /api/users/abc123` → `id = "abc123"`

#### PUT /api/users/{id} - Update user

```java
@PutMapping("/{id}")
public ResponseEntity<UserResponse> updateUser(
        @PathVariable String id,
        @Valid @RequestBody ChangeNameRequest request) throws EntityNotFoundException {
   UserResponse user = userService.changeName(id, request.name());
   return ResponseEntity.ok(user);
}
```

**What it does:**
1. Extracts user ID from URL
2. Gets new name from request body after validating it
3. Updates user
4. Returns updated user

#### DELETE /api/users/{id} - Delete user

```java
@DeleteMapping("/{id}")
public ResponseEntity<Void> deleteUser(@PathVariable String id) throws EntityNotFoundException {
   userService.deleteUser(id);
   return ResponseEntity.noContent().build();
}
```

**What it does:**
1. Deletes user
2. Returns 204 NO CONTENT (successful deletion)

### Task 7.3: Understanding DTOs (Data Transfer Objects)

Open [src/main/java/ro/unibuc/prodeng/request/](https://github.com/UNIBUC-PROD-ENGINEERING/service/tree/main/src/main/java/ro/unibuc/prodeng/request) and [src/main/java/ro/unibuc/prodeng/response/](https://github.com/UNIBUC-PROD-ENGINEERING/service/tree/main/src/main/java/ro/unibuc/prodeng/response)

**Why use DTOs?**

Instead of exposing entity classes directly, we use DTOs (request / response objects):

✅ **Benefits:**
- Control exactly what data is exposed
- Different representations for input vs output
- Validation logic separate from entities
- API changes don't affect database structure, or the other way around.

**Example: `CreateUserRequest.java` (see above)**

**Example validation annotations:**
- `@NotBlank` - Field cannot be null or empty
- `@Email` - Must be valid email format
- `@NotNull` - Field cannot be null
- `@Size(min=, max=)` - String length constraints
- `@Min, @Max` - Number range constraints

### Task 7.4: General error handling

Spring Boot provides a centralized way to handle exceptions across all controllers using `@RestControllerAdvice`. This ensures consistent error responses throughout your API.

**Understanding GlobalExceptionHandler:**

Open [src/main/java/ro/unibuc/prodeng/exception/GlobalExceptionHandler.java](https://github.com/UNIBUC-PROD-ENGINEERING/service/blob/main/src/main/java/ro/unibuc/prodeng/exception/GlobalExceptionHandler.java)

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<Map<String, String>> handleIllegalArgument(IllegalArgumentException ex) {
        return ResponseEntity
                .status(HttpStatus.BAD_REQUEST)
                .body(Map.of("error", ex.getMessage()));
    }

    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<Map<String, String>> handleEntityNotFound(EntityNotFoundException ex) {
        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(Map.of("error", ex.getMessage()));
    }
}
```

**How it works:**

- `@RestControllerAdvice` - Marks this class as a global exception handler for all REST controllers
- `@ExceptionHandler` - Specifies which exception type this method handles
- When any controller throws an exception, Spring automatically routes it to the appropriate handler

**Exception handling examples:**

1. **IllegalArgumentException → 400 Bad Request**
   - Used for invalid business logic (e.g., duplicate email, invalid ISBN)
   - Returns error message in JSON format: `{"error": "Email already exists"}`

2. **EntityNotFoundException → 404 Not Found**
   - Used when a requested resource doesn't exist (e.g., user ID not found)
   - Returns error message in JSON format: `{"error": "User not found with id: 123"}`

**Example flow:**

```java
// In UserService.java
public UserResponse getUserById(String id) throws EntityNotFoundException {
   UserEntity user = userRepository.findById(id)
           .orElseThrow(() -> new EntityNotFoundException(id));
   return toResponse(user);
}
```

When a user with the given ID doesn't exist:
1. Service throws `EntityNotFoundException`
2. `GlobalExceptionHandler` catches it
3. Returns `404 Not Found` with `{"error": "User not found with id: 123"}`

### Task 7.5: Creating Your First Endpoint

Let's create a simple "health check" endpoint together.

**Step 1: Create a new controller**

Create `src/main/java/ro/unibuc/prodeng/controller/HealthController.java`:

```java
package ro.unibuc.prodeng.controller;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.time.LocalDateTime;
import java.util.HashMap;
import java.util.Map;

@RestController
@RequestMapping("/api/health")
public class HealthController {
    
    @GetMapping
    public ResponseEntity<Map<String, Object>> healthCheck() {
        Map<String, Object> health = new HashMap<>();
        health.put("status", "UP");
        health.put("timestamp", LocalDateTime.now());
        health.put("service", "Production Engineering Service");
        
        return ResponseEntity.ok(health);
    }
}
```

**Step 2: Test the endpoint**

We'll test this in the next section!

---

## Part 8: Running and Testing the Application

### Task 8.1: Starting the Application

**Using Gradle**

```bash
# Make sure MongoDB is running
./start_mongo_only.sh

# Run the application
./gradlew bootRun
```

Expected output (task will keep running continuously):
```
<==========---> 80% EXECUTING [48s]
> :bootRun
```

You can also run the application like below in Codespaces / VS Code:
1. Open the Run and Debug view (Ctrl+Shift+D / Cmd+Shift+D)
2. Select "Run & Debug Service" configuration and click the green play button (F5)

**Expected output:**

```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::               (v3.2.0)

2024-01-19 10:30:15.123  INFO --- [main] ProdEngApplication : Starting ProdEngApplication
2024-01-19 10:30:15.456  INFO --- [main] ProdEngApplication : Started ProdEngApplication in 2.543 seconds
```

You can now access Mongo Express again to inspect the newly created `test` database, which will contain collections for application entities and some sample data.

### Task 8.2: Testing with cURL

**cURL** is a command-line tool to make HTTP requests.

**Test the health endpoint:**

```bash
curl -i http://localhost:8080/api/health
```

**Expected response:**

```json
{
   "service": "Production Engineering Service",
   "status": "UP",
   "timestamp": "2024-01-19T10:30:00"
}
```

**Create a user:**

```bash
curl -i -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name": "John Doe", "email": "john@example.com"}'
```

**Get all users:**

```bash
curl -i http://localhost:8080/api/users
```

**Get specific user (replace {id} with actual ID from one of the users):**

```bash
curl -i http://localhost:8080/api/users/{id}
```

**Update user:**

```bash
curl -i -X PUT http://localhost:8080/api/users/{id} \
  -H "Content-Type: application/json" \
  -d '{"name": "Jane Doe"}'
```

**Delete user:**

```bash
curl -i -X DELETE http://localhost:8080/api/users/{id}
```

### Task 8.3: Testing with REST Client (VS Code)

**REST Client** is a VS Code extension for testing APIs directly in your editor.

**Installation:**

The extension is pre-installed in Codespaces. For local setup:
1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X)
3. Search for "REST Client"
4. Install extension by Huachao Mao

**Using REST Client:**

Open [requests.http](https://github.com/UNIBUC-PROD-ENGINEERING/service/blob/main/requests.http) in the project root:

```http
### Health Check
GET http://localhost:8080/api/health

### Create a user
POST http://localhost:8080/api/users
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com"
}

### Get all users
GET http://localhost:8080/api/users

...
```

**How to use:**
1. Click "Send Request" link above each request
2. Response appears in a split panel
3. Status code and headers are shown

> **Tip:** Use `###` to separate different requests. You can click "Send Request" on any of them.

---

## Part 9: Debugging the Application

### Task 9.1: Debugging in VS Code/Codespaces

The repository already includes `.vscode/launch.json` with the debug configuration.

**Step 1: Set breakpoints**

1. Open a controller file (e.g., `UserController.java`)
2. Click left of line number to set breakpoint (red dot appears). Set a breakpoint inside the below line in `getAllUsers`:

```java
List<UserResponse> users = userService.getAllUsers();
```

**Step 2: Start debugging**

1. Start application via VS Code (see task 7.1)
2. Make a request to trigger the breakpoint (GET /api/users)
3. Use debug controls:
   - **Continue (F5):** Run to next breakpoint
   - **Step Over (F10):** Execute current line
   - **Step Into (F11):** Enter function call
   - **Step Out (Shift+F11):** Exit current function

### Task 9.2: Common Issues and Solutions

**Issue 1: Port already in use**

```
Port 8080 was already in use
```

**Solution:**
```bash
# Find process using port 8080
lsof -i :8080

# Kill the process (replace PID)
kill -9 <PID>
```

**Issue 2: MongoDB connection refused**

```
MongoSocketOpenException: Exception opening socket
```

**Solution:**
```bash
# Check if MongoDB is running
docker ps | grep mongo

# If not running, start it
./start_mongo_only.sh
```

**Issue 3: Build fails**

```
BUILD FAILED
```

**Solution:**
```bash
# Clean and rebuild
./gradlew clean build

# Check Java version
java -version  # Should be 21

# Clear Gradle cache if needed
rm -rf ~/.gradle/caches
```

---

## Part 10: Implementing Your Project Features

### Task 10.1: Planning Your Implementation

Before coding, plan your features:

**Step 1: Define your entities**

Example for a Book Library project:

```java
// BookEntity
- id: String
- title: String
- author: String
- isbn: String
- available: boolean

// MemberEntity
- id: String
- name: String
- email: String
- borrowedBooks: List<String>
```

**Step 2: Define your API endpoints**

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/books` | GET | List all books |
| `/api/books` | POST | Add new book |
| `/api/books/{id}` | GET | Get book details |
| `/api/books/{id}` | PUT | Update book |
| `/api/books/{id}` | DELETE | Delete book |
| `/api/books/{id}/borrow` | POST | Borrow a book |
| `/api/books/{id}/return` | POST | Return a book |

**Step 3: Create DTOs**

```java
// CreateBookRequest
- title: String
- author: String
- isbn: String

// BorrowBookRequest
- memberId: String

// BookResponse
- id: String
- title: String
- author: String
- isbn: String

```

### Task 10.2: Implementation Checklist

For each feature, follow this order:

1. ✅ **Create Entity class** (`model/` package)
   - Define fields
   - Add `@Document` annotation

2. ✅ **Create Repository interface** (`repository/` package)
   - Extend `MongoRepository`
   - Add custom query methods if needed

3. ✅ **Create DTOs** (`request/` and `response/` packages)
   - Request DTOs (for input)
   - Response DTOs (for output)
   - Add validation annotations for Request DTOs

4. ✅ **Create Service class** (`service/` package)
   - Add `@Service` annotation
   - Implement business logic
   - Handle exceptions

5. ✅ **Create Controller class** (`controller/` package)
   - Add `@RestController` and `@RequestMapping`
   - Create endpoint methods
   - Add proper HTTP methods and status codes

6. ✅ **Test with REST Client**
   - Add requests to code repo (for example to `requests.http`)
   - Test all endpoints
   - Verify responses

### Task 10.3: Example Implementation Walkthrough (optional)

<details>
<summary><b>Click to expand: Complete Book Feature Example</b></summary>

Let's implement a simple "Book" feature together as an example.

**Step 1: Create BookEntity.java**

Create `src/main/java/ro/unibuc/prodeng/model/BookEntity.java`:

```java
package ro.unibuc.prodeng.model;

import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;

@Document(collection = "books")
public record BookEntity(
    @Id
    String id,
    String title,
    String author,
    String isbn,
    boolean available
) {
    // Constructor with default "available" value = true
    public BookEntity(String title, String author, String isbn) {
        this(null, title, author, isbn, true);
    }
}
```

**Why use records?**
- Concise syntax (no boilerplate getters/setters)
- Immutable by default (safer especially for DTOs)
- Automatic `equals()`, `hashCode()`, `toString()`

**Step 2: Create BookRepository.java**

Create `src/main/java/ro/unibuc/prodeng/repository/BookRepository.java`:

```java
package ro.unibuc.prodeng.repository;

import org.springframework.data.mongodb.repository.MongoRepository;
import org.springframework.stereotype.Repository;

import ro.unibuc.prodeng.model.BookEntity;

import java.util.List;
import java.util.Optional;

@Repository
public interface BookRepository extends MongoRepository<BookEntity, String> {
    
    // Spring Data automatically implements these based on method names!
    Optional<BookEntity> findByIsbn(String isbn);
    List<BookEntity> findByAuthor(String author);
    List<BookEntity> findByAvailable(boolean available);
}
```

**Step 3: Create DTOs**

Create `src/main/java/ro/unibuc/prodeng/request/CreateBookRequest.java`:

```java
package ro.unibuc.prodeng.request;

import jakarta.validation.constraints.NotBlank;

public record CreateBookRequest(
    @NotBlank(message = "Title is required")
    String title,
    
    @NotBlank(message = "Author is required")
    String author,
    
    @NotBlank(message = "ISBN is required")
    String isbn
) {}
```

Create `src/main/java/ro/unibuc/prodeng/response/BookResponse.java`:

```java
package ro.unibuc.prodeng.response;

public record BookResponse(
    String id,
    String title,
    String author,
    String isbn,
    boolean available
) {}
```

**Step 4: Create BookService.java**

Create `src/main/java/ro/unibuc/prodeng/service/BookService.java`:

```java
package ro.unibuc.prodeng.service;

import org.springframework.stereotype.Service;
import ro.unibuc.prodeng.model.BookEntity;
import ro.unibuc.prodeng.repository.BookRepository;
import ro.unibuc.prodeng.request.CreateBookRequest;
import ro.unibuc.prodeng.response.BookResponse;
import ro.unibuc.prodeng.exception.EntityNotFoundException;

import java.util.List;
import java.util.stream.Collectors;

@Service
public class BookService {

    private final BookRepository bookRepository;

    public BookService(BookRepository bookRepository) {
        this.bookRepository = bookRepository;
    }

    public List<BookResponse> getAllBooks() {
        return bookRepository.findAll().stream()
            .map(this::toResponse)
            .collect(Collectors.toList());
    }

    public BookResponse getBookById(String id) {
        BookEntity book = bookRepository.findById(id)
            .orElseThrow(() -> new EntityNotFoundException("Book not found with id: " + id));
        return toResponse(book);
    }

    public BookResponse createBook(CreateBookRequest request) {
        // Check if ISBN already exists
        if (bookRepository.findByIsbn(request.isbn()).isPresent()) {
            throw new IllegalArgumentException("Book with ISBN " + request.isbn() + " already exists");
        }

        BookEntity book = new BookEntity(
            request.title(),
            request.author(),
            request.isbn()
        );

        BookEntity saved = bookRepository.save(book);
        return toResponse(saved);
    }

    public void deleteBook(String id) {
        if (!bookRepository.existsById(id)) {
            throw new EntityNotFoundException("Book not found with id: " + id);
        }
        bookRepository.deleteById(id);
    }

    public List<BookResponse> getAvailableBooks() {
        return bookRepository.findByAvailable(true).stream()
            .map(this::toResponse)
            .collect(Collectors.toList());
    }

    private BookResponse toResponse(BookEntity book) {
        return new BookResponse(
            book.id(),
            book.title(),
            book.author(),
            book.isbn(),
            book.available()
        );
    }
}
```

**Step 5: Create BookController.java**

Create `src/main/java/ro/unibuc/prodeng/controller/BookController.java`:

```java
package ro.unibuc.prodeng.controller;

import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import ro.unibuc.prodeng.request.CreateBookRequest;
import ro.unibuc.prodeng.response.BookResponse;
import ro.unibuc.prodeng.service.BookService;

import java.util.List;

@RestController
@RequestMapping("/api/books")
public class BookController {

    private final BookService bookService;

    public BookController(BookService bookService) {
        this.bookService = bookService;
    }

    @GetMapping
    public ResponseEntity<List<BookResponse>> getAllBooks() {
        List<BookResponse> books = bookService.getAllBooks();
        return ResponseEntity.ok(books);
    }

    @GetMapping("/{id}")
    public ResponseEntity<BookResponse> getBookById(@PathVariable String id) {
        BookResponse book = bookService.getBookById(id);
        return ResponseEntity.ok(book);
    }

    @PostMapping
    public ResponseEntity<BookResponse> createBook(@Valid @RequestBody CreateBookRequest request) {
        BookResponse book = bookService.createBook(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(book);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteBook(@PathVariable String id) {
        bookService.deleteBook(id);
        return ResponseEntity.noContent().build();
    }

    @GetMapping("/available")
    public ResponseEntity<List<BookResponse>> getAvailableBooks() {
        List<BookResponse> books = bookService.getAvailableBooks();
        return ResponseEntity.ok(books);
    }
}
```

**Step 6: Test the implementation**

Add to `requests.http`:

```http
### Create a book
# @name createBook
POST http://localhost:8080/api/books
Content-Type: application/json

{
  "title": "Clean Code",
  "author": "Robert C. Martin",
  "isbn": "978-0132350884"
}

### Get all books
GET http://localhost:8080/api/books

### Get available books
GET http://localhost:8080/api/books/available

### Get book by ID
GET http://localhost:8080/api/books/{{createBook.response.body.id}}

### Delete book
DELETE http://localhost:8080/api/books/{{createBook.response.body.id}}
```

</details>

---

## Homework Assignment

### Requirements

By the next lab, each team must have:

1. ✅ **Begun work on implementing one feature per member (to be finalised in lab 4)**
   - Aim to implement partial functionality (IE at least one endpoint) by lab 3, which will mainly be meant for code / project review and feedback. End goal by lab 4 will be at least 4 endpoints per feature
   - All layers: Entity, Repository, Service, Controller
   - Proper validation and error handling

2. ✅ **Working application**
   - Code committed to `main` branch through PRs
   - Application starts without errors
   - MongoDB connected and working

3. ✅ **API testing setup**
   - `requests.http` file (or equivalent) with all endpoints
   - Each endpoint tested and working

4. ✅ **Individual contributions**
   - Each team member implemented distinct features
   - Pull requests created and reviewed
   - Clear commit history following conventions

### Evaluation Criteria

You'll be evaluated on:
- **Functionality:** Does it work correctly?
- **Code quality:** Clean, readable, well-structured?
- **API design:** RESTful, consistent naming, proper status codes?
- **Testing:** Can you demonstrate all operations?
- **Individual contributions:** Clear PR history showing each member's work?
- **Git workflow:** Proper branching, commits, PR reviews?

---

## Part 11: Team Discussion and Planning

### Task 11.1: Team Sync (During Lab)

Allocate ~5 minutes per team to discuss with the teaching assistant:

**Discussion points:**
1. **Project clarification:**
   - Is the project scope appropriate?
   - Are the features well-defined?
   - Any technical concerns?

2. **Work division:**
   - How are features divided among members?
   - Any overlap or conflicts?

---

## Useful Resources

### Spring Boot and REST APIs
- [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Building REST services with Spring](https://spring.io/guides/tutorials/rest/)
- [Spring Data MongoDB Guide](https://spring.io/guides/gs/accessing-data-mongodb/)
- [REST with Spring Series - Baeldung](https://www.baeldung.com/rest-with-spring-series)

### MongoDB
- [MongoDB Manual](https://docs.mongodb.com/manual/)

### API Design
- [REST API Tutorial](https://restfulapi.net/)
- [HTTP Status Codes](https://httpstatuses.com/)
- [JSON API Specification](https://jsonapi.org/)

### Tools
- [REST Client VS Code Extension](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)
- [Postman Learning Center](https://learning.postman.com/)
- [cURL Tutorial](https://everything.curl.dev/)

### Gradle
- [Gradle User Guide](https://docs.gradle.org/current/userguide/userguide.html)
- [Gradle Spring Boot Plugin](https://docs.spring.io/spring-boot/docs/current/gradle-plugin/reference/htmlsingle/)

---

<details>
<summary><b>Summary (Click to expand)</b></summary>

In this lab, you learned:
- ✅ How Gradle manages dependencies and builds
- ✅ Spring Boot application configuration
- ✅ MongoDB setup and integration
- ✅ Layered architecture (Controller, Service, Repository)
- ✅ Building REST API endpoints
- ✅ Using DTOs and validation
- ✅ Testing APIs with multiple tools
- ✅ Debugging techniques
- ✅ Implementing features from scratch


</details>

**Next lab:** We'll evaluate your implementations and discuss challenges faced.

---
