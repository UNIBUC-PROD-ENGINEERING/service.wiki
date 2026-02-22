# Lab 4 - Unit Testing

## Introduction

Welcome to Lab 4! Now that your application is working and you've received feedback on your implementation, it's time to add a crucial component to your project: **tests**.

Testing, besides finding bugs, builds confidence in your code, enabling safe refactoring, documenting behavior and ensuring quality. In production, tests are as important as the code itself.

In this lab, you'll learn to write unit tests for your application and achieve substantial test coverage.

### Objectives

- Understand unit testing principles
- Use JUnit 5 for writing test cases
- Learn Mockito for mocking dependencies
- Write effective unit tests for all layers
- Achieve >80% code coverage
- Run and analyze test results
- Generate coverage reports

### Prerequisites

- ✅ Completed Labs 1-3 (application has features implemented)
- ✅ IntelliJ IDEA or VS Code with Java extensions

---

## Part 1: Understanding Testing

### Task 1.1: The Testing Pyramid

Software testing follows a pyramid structure:

![Testing Pyramid](https://preview.redd.it/what-are-your-thoughts-on-the-testing-pyramid-how-do-your-v0-55fud6mkm4cd1.png?width=1280&format=png&auto=webp&s=ecb1a334f667f41fff683bf1072640acfec5cbbe)

**The Testing Pyramid consists of three layers:**

- **Unit Tests (Base - Many):** Test individual units in isolation. Fast, cheap, highest count.
- **Integration Tests (Middle - Some):** Test multiple components together. Medium speed and cost.
- **E2E Tests (Top - Few):** Test the entire system end-to-end. Slow, expensive, most realistic.

**Today's focus: Unit Tests!**

### Task 1.2: What is Unit Testing?

**Unit Testing** means testing individual "units" of code in isolation.

**A unit is:**
- A single method
- A single class
- A small, independent piece of functionality

**Key characteristics:**
- **Fast** - Runs in milliseconds
- **Isolated** - No external dependencies (DB, network, files)
- **Repeatable** - Same result every time
- **Self-checking** - Automatically verifies results
- **Focused** - Tests one thing at a time

**Example:**

```java
// This is a unit
public class Calculator {
    public int add(int a, int b) {
        return a + b;
    }
}

// This is a unit test
class CalculatorTest {
    @Test
    void testAdd() {
        Calculator calc = new Calculator();
        int result = calc.add(2, 3);
        assertEquals(5, result);
    }
}
```

### Task 1.3: Why Write Tests?

**Benefits of testing:**

1. **Catch bugs early** - Find issues before production
2. **Enable refactoring** - Change code with confidence
3. **Documentation** - Tests show how code should be used
4. **Design feedback** - Hard-to-test code is often poorly designed
5. **Regression prevention** - Ensure old bugs don't come back
6. **Team confidence** - Know your code works

> **Industry perspective:** Most professional software development requires test coverage above a certain threshold, like 80%.

---

## Part 2: Testing Infrastructure

### Task 2.1: Verify Test Dependencies

Open your `build.gradle` file and note these dependencies:

```gradle
dependencies {
    // ... your other dependencies

    // Testing dependencies
	testImplementation 'org.springframework.boot:spring-boot-starter-test'
	testImplementation 'org.springframework.restdocs:spring-restdocs-mockmvc'
	testImplementation 'org.testcontainers:junit-jupiter'
	testImplementation "org.junit.jupiter:junit-jupiter-api:$junitVersion"
	testRuntimeOnly "org.junit.jupiter:junit-jupiter-engine:$junitVersion"
	testRuntimeOnly 'org.junit.platform:junit-platform-launcher:1.11.4'
}

test {
	outputs.dir snippetsDir
	useJUnitPlatform {
		excludeTags ("IntegrationTest", "E2E")
	}
	finalizedBy jacocoTestReport
}
```

The `test` task is configured to run **unit tests only**, excluding integration tests and end-to-end tests (determined by tags placed on these tests).

At the end of this task, a JaCoCo test report will be generated to measure test coverage (we'll expand on this further in this lab).

### Task 2.2: Understanding Test Structure

Tests live in `src/test/java/` mirroring your main code structure:

```
src/
├── main/
│   └── java/
│       └── ro/unibuc/prodeng/
│           ├── controller/
│           │   └── UserController.java
│           └── service/
│               └── UserService.java
└── test/
    └── java/
        └── ro/unibuc/prodeng/
            ├── controller/
            │   └── UserControllerTest.java
            └── service/
                └── UserServiceTest.java
```

**Naming convention:**
- Test class: `[ClassName]Test`
- Test method: `test[MethodName]_[scenario]_[expectedOutcome]`

**Example:**
```java
testGetUserById_whenUserExists_returnsUser()
testGetUserById_whenUserNotFound_throwsException()
testCreateUser_withValidData_savesUser()
testCreateUser_withDuplicateEmail_throwsException()
```

---

## Part 3: JUnit 5 Fundamentals

JUnit is the most widely-used testing framework for Java, providing a modern and flexible platform for writing and running unit tests. We'll use its latest major version, Junit 5.

> When searching for documentation online, be aware that JUnit 4 and JUnit 5 have significant differences in their APIs and annotations - always ensure you're using JUnit 5 resources for this project.

### Task 3.1: Basic JUnit Annotations

**Essential annotations:**

```java
import org.junit.jupiter.api.*;

class MyTest {
    
    @BeforeAll  // Runs once before all tests
    static void setupClass() {
        // Initialize expensive resources
    }
    
    @BeforeEach  // Runs before each test
    void setup() {
        // Initialize test data
    }
    
    @Test  // Marks a test method
    void testSomething() {
        // Your test code
    }
    
    @AfterEach  // Runs after each test
    void cleanup() {
        // Clean up test data
    }
    
    @AfterAll  // Runs once after all tests
    static void cleanupClass() {
        // Clean up expensive resources
    }
    
    @Disabled  // Skip this test
    @Test
    void testNotReady() {
        // Not implemented yet
    }
}
```

### Task 3.2: Assertions

**Assertions verify expected outcomes:**

```java
import static org.junit.jupiter.api.Assertions.*;

@Test
void demonstrateAssertions() {
    // Equality
    assertEquals(expected, actual);
    assertEquals(expected, actual, "Custom failure message");
    assertNotEquals(unexpected, actual);
    
    // Boolean conditions
    assertTrue(condition);
    assertFalse(condition);
    
    // Null checks
    assertNull(object);
    assertNotNull(object);
    
    // Object identity
    assertSame(expected, actual);  // Same reference
    assertNotSame(obj1, obj2);
    
    // Exceptions
    assertThrows(ExceptionType.class, () -> {
        // Code that should throw
    });
    
    Exception ex = assertThrows(IllegalArgumentException.class, () -> {
        service.doSomething();
    });
    assertEquals("Expected message", ex.getMessage());
    
    // Collection assertions
    assertIterableEquals(expectedList, actualList);
    assertArrayEquals(expectedArray, actualArray);
    
    // Multiple assertions
    assertAll(
        () -> assertEquals(expected1, actual1),
        () -> assertEquals(expected2, actual2),
        () -> assertTrue(condition)
    );
}
```

### Task 3.3: Your First Test (Example)

Let's write a simple test together.

**Step 1: Create a test class**

Create `src/test/java/ro/unibuc/prodeng/service/TodoServiceTest.java`:

```java
package ro.unibuc.prodeng.service;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.springframework.test.context.junit.jupiter.SpringExtension;

import ro.unibuc.prodeng.model.TodoEntity;
import ro.unibuc.prodeng.model.UserEntity;
import ro.unibuc.prodeng.repository.TodoRepository;
import ro.unibuc.prodeng.request.CreateTodoRequest;
import ro.unibuc.prodeng.response.TodoResponse;
import ro.unibuc.prodeng.exception.EntityNotFoundException;

import java.util.Arrays;
import java.util.List;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.*;

@ExtendWith(SpringExtension.class)
class TodoServiceTest {

   @Mock
   private TodoRepository todoRepository;

   @Mock
   private UserService userService;

   @InjectMocks
   private TodoService todoService;

   @Test
   void testGetTodoById_existingTodoRequested_returnsTodo() throws EntityNotFoundException {
      // Arrange
      UserEntity user = new UserEntity("1", "Alice", "alice@example.com");
      TodoEntity todo = new TodoEntity("todo-1", "Complete project", false, "1");

      when(todoRepository.findById("todo-1")).thenReturn(Optional.of(todo));
      when(userService.getUserEntityById("1")).thenReturn(user);

      // Act
      TodoResponse result = todoService.getTodoById("todo-1");

      // Assert
      assertNotNull(result);
      assertEquals("todo-1", result.id());
      assertEquals("Complete project", result.description());
      assertFalse(result.done());
      assertEquals("Alice", result.assigneeName());
      assertEquals("alice@example.com", result.assigneeEmail());
   }

   @Test
   void testGetTodoById_nonExistingTodoRequested_throwsEntityNotFoundException() {
      // Arrange
      when(todoRepository.findById("non-existing")).thenReturn(Optional.empty());

      // Act & Assert
      assertThrows(EntityNotFoundException.class, () -> todoService.getTodoById("non-existing"));
   }
}
```

**Step 2: Run the test**

```bash
# Run all tests
./gradlew test
```

Expected output: 
```
BUILD SUCCESSFUL in 9s
```

You can temporarily add this line inside one of the tests to simulate a test failure:
```java
assertTrue(false); // checks if the input resolves to true, but it is hardcoded as false
```

Then
```
./gradlew test
```

Expected output:
```
TodoServiceTest > testGetTodoById_existingTodoRequested_returnsTodo() FAILED
    org.opentest4j.AssertionFailedError at TodoServiceTest.java:33

10 tests completed, 1 failed

> Task :test FAILED

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':test'.
> There were failing tests. See the report at: file:///workspaces/service/build/reports/tests/test/index.html
```

The line of code where the expected behavior differed (assertion failed) is outlined in the error message (line 33).

---

## Part 4: Mocking with Mockito

### Task 4.1: Why Mocking?

**Problem:** Unit tests should be isolated, but services depend on repositories, and repositories need databases.

**Solution:** **Mocking** - Creating fake objects that simulate real behavior.

```
Real flow:
Service → Repository → Database
  ↓          ↓          ↓
Slow      Slow       Slow

Mocked flow:
Service → Mock Repository (in memory)
  ↓          ↓
Fast      Fast
```

### Task 4.2: Creating Mocks

Mocks can be created via annotations like below:

```java
import org.mockito.Mock;
import org.mockito.InjectMocks;
import org.mockito.junit.jupiter.MockitoExtension;
import org.junit.jupiter.api.extension.ExtendWith;

@ExtendWith(SpringExtension.class)
class UserServiceTest {
    
    @Mock  // Creates a mock
    private UserRepository userRepository;
    
    @InjectMocks  // Injects all defined mocks into this object
    private UserService userService;
    
    @Test
    void testSomething() {
        // userService already has mockRepository injected
    }
}
```

### Task 4.3: Stubbing (Defining Behavior)

**Stubbing** tells mocks what to return:

```java
import static org.mockito.Mockito.*;

// Return a value
when(mockRepo.findById("123"))
    .thenReturn(Optional.of(user));

// Return different values on successive calls
when(mockRepo.count())
    .thenReturn(5L)
    .thenReturn(6L);

// Throw an exception
when(mockRepo.findById("invalid"))
    .thenThrow(new IllegalArgumentException("Invalid ID"));

// Return based on any argument
when(mockRepo.findById(anyString()))
    .thenReturn(Optional.of(user));

// Return based on argument matcher
when(mockRepo.findByEmail(startsWith("admin")))
    .thenReturn(Optional.of(adminUser));

// Do nothing (for void methods)
doNothing().when(mockRepo).deleteById(anyString());

// Custom logic with Answer
when(mockRepo.save(any(UserEntity.class)))
    .thenAnswer(invocation -> {
        UserEntity user = invocation.getArgument(0);
        user.setId("generated-id");
        return user;
    });
```

### Task 4.4: Verification

**Verification** ensures methods were called correctly:

```java
// Verify method was called with expected parameters
verify(mockRepo).findById("123");

// Verify call count
verify(mockRepo, times(2)).findAll();
verify(mockRepo, atLeastOnce()).save(any());
verify(mockRepo, atMost(3)).findById(anyString());
verify(mockRepo, never()).deleteById(anyString());

// Verify with argument matchers
verify(mockRepo).save(argThat(user -> 
    user.getEmail().contains("@example.com")
));

// Verify order of calls
InOrder inOrder = inOrder(mockRepo);
inOrder.verify(mockRepo).findById("123");
inOrder.verify(mockRepo).save(any());

// Verify no more interactions
verify(mockRepo).findById("123");
verifyNoMoreInteractions(mockRepo);
```

---

## Part 5: Testing Service Layer

### Task 5.1: Testing Service Methods

Sample test for Create Todo method (Happy Path):
```java
@Test
void testCreateTodo_newTodoWithValidData_createsAndReturnsTodo() throws EntityNotFoundException {
   // Arrange
   UserEntity assignee = new UserEntity("1", "Alice", "alice@example.com");
   CreateTodoRequest request = new CreateTodoRequest("Finish unit tests", "alice@example.com");

   when(userService.getUserEntityByEmail("alice@example.com")).thenReturn(assignee);
   when(todoRepository.save(any(TodoEntity.class))).thenAnswer(invocation -> {
      TodoEntity entity = invocation.getArgument(0);
      // Simulate MongoDB generating an ID for new entities
      String id = "generated-todo-id-123";
      return new TodoEntity(id, entity.description(), entity.done(), entity.assignedUserId());
   });

   // Act
   TodoResponse result = todoService.createTodo(request);

   // Assert
   assertNotNull(result);
   assertNotNull(result.id());
   assertEquals("Finish unit tests", result.description());
   assertFalse(result.done());
   assertEquals("Alice", result.assigneeName());
   assertEquals("alice@example.com", result.assigneeEmail());
   verify(todoRepository, times(1)).save(any(TodoEntity.class));
}
```

<details>
<summary><b>Other Examples (Click to expand)</b></summary>

### Testing other CRUD operations

**Test Create (Error Path):**

```java
@Test
void testCreateTodo_nonExistingAssigneeEmail_throwsEntityNotFoundException() throws EntityNotFoundException {
   // Arrange
   CreateTodoRequest request = new CreateTodoRequest("Finish unit tests", "nonexistent@example.com");

   when(userService.getUserEntityByEmail("nonexistent@example.com"))
           .thenThrow(new EntityNotFoundException("nonexistent@example.com"));

   // Act & Assert
   assertThrows(EntityNotFoundException.class, () -> todoService.createTodo(request));
   verify(todoRepository, never()).save(any(TodoEntity.class));
}
```

**Test Read:**

```java
    @Test
    void testGetTodosByUserEmail_existingUserWithTodos_returnsTodos() throws EntityNotFoundException {
        // Arrange
        UserEntity user = new UserEntity("1", "Alice", "alice@example.com");
        List<TodoEntity> todos = Arrays.asList(
            new TodoEntity("todo-1", "Task 1", false, "1"),
            new TodoEntity("todo-2", "Task 2", true, "1")
        );
        
        when(userService.getUserEntityByEmail("alice@example.com")).thenReturn(user);
        when(todoRepository.findByAssignedUserId("1")).thenReturn(todos);

        // Act
        List<TodoResponse> result = todoService.getTodosByUserEmail("alice@example.com");

        // Assert
        assertEquals(2, result.size());
        assertEquals("Task 1", result.get(0).description());
        assertFalse(result.get(0).done());
        assertEquals("Task 2", result.get(1).description());
        assertTrue(result.get(1).done());
    }
```

**Test Delete:**

```java
@Test
void testDeleteTodo_existingTodoRequested_deletesSuccessfully() throws EntityNotFoundException {
   // Arrange
   when(todoRepository.existsById("todo-1")).thenReturn(true);

   // Act
   todoService.deleteTodo("todo-1");

   // Assert
   verify(todoRepository, times(1)).deleteById("todo-1");
}

@Test
void testDeleteTodo_nonExistingTodoRequested_throwsEntityNotFoundException() {
   // Arrange
   when(todoRepository.existsById("non-existing")).thenReturn(false);

   // Act & Assert
   assertThrows(EntityNotFoundException.class, () -> todoService.deleteTodo("non-existing"));
   verify(todoRepository, never()).deleteById(anyString());
}
```

</details>

---

## Part 6: Testing Controller Layer

### Task 6.1: Controller Test Setup

Controllers need special testing setup to test HTTP behavior.

Note the use of `MockMvc` for simulating HTTP requests and responses.

Create `src/test/java/ro/unibuc/prodeng/controller/TodoControllerTest.java`:

```java
package ro.unibuc.prodeng.controller;

import com.fasterxml.jackson.databind.ObjectMapper;

import ro.unibuc.prodeng.exception.EntityNotFoundException;
import ro.unibuc.prodeng.request.AssignTodoRequest;
import ro.unibuc.prodeng.request.CreateTodoRequest;
import ro.unibuc.prodeng.request.EditTodoRequest;
import ro.unibuc.prodeng.response.TodoResponse;
import ro.unibuc.prodeng.service.TodoService;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.springframework.http.MediaType;
import org.springframework.test.context.junit.jupiter.SpringExtension;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.setup.MockMvcBuilders;

import java.util.Arrays;
import java.util.List;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;
import static org.hamcrest.Matchers.*;

@ExtendWith(SpringExtension.class)
class TodoControllerTest {

   @Mock
   private TodoService todoService;

   @InjectMocks
   private TodoController todoController;

   private MockMvc mockMvc;

   private ObjectMapper objectMapper = new ObjectMapper();

   private TodoResponse testTodo1 = new TodoResponse("todo-1", "Complete project", false, "Alice", "alice@example.com");
   private TodoResponse testTodo2 = new TodoResponse("todo-2", "Write documentation", true, "Alice", "alice@example.com");
   private CreateTodoRequest createTodoRequest = new CreateTodoRequest("Complete project", "alice@example.com");
   private AssignTodoRequest assignTodoRequest = new AssignTodoRequest("bob@example.com");
   private EditTodoRequest editTodoRequest = new EditTodoRequest("Updated description");

   @BeforeEach
   void setUp() {
      mockMvc = MockMvcBuilders.standaloneSetup(todoController).build();
   }

   @Test
   void testGetTodosByUserEmail_withMultipleTodos_returnsList() throws Exception {
      // Arrange
      List<TodoResponse> todos = Arrays.asList(testTodo1, testTodo2);
      when(todoService.getTodosByUserEmail("alice@example.com")).thenReturn(todos);

      // Act & Assert
      mockMvc.perform(get("/api/todos")
                      .param("assigneeEmail", "alice@example.com")
                      .contentType(MediaType.APPLICATION_JSON))
              .andExpect(status().isOk())
              .andExpect(jsonPath("$", hasSize(2)))
              .andExpect(jsonPath("$[0].id", is("todo-1")))
              .andExpect(jsonPath("$[0].description", is("Complete project")))
              .andExpect(jsonPath("$[0].done", is(false)))
              .andExpect(jsonPath("$[0].assigneeName", is("Alice")))
              .andExpect(jsonPath("$[0].assigneeEmail", is("alice@example.com")))
              .andExpect(jsonPath("$[1].id", is("todo-2")))
              .andExpect(jsonPath("$[1].description", is("Write documentation")))
              .andExpect(jsonPath("$[1].done", is(true)))
              .andExpect(jsonPath("$[1].assigneeName", is("Alice")))
              .andExpect(jsonPath("$[1].assigneeEmail", is("alice@example.com")));

      verify(todoService, times(1)).getTodosByUserEmail("alice@example.com");
   }

   @Test
   void testGetTodosByUserEmail_withNoTodos_returnsEmptyList() throws Exception {
      // Arrange
      when(todoService.getTodosByUserEmail("alice@example.com")).thenReturn(Arrays.asList());

      // Act & Assert
      mockMvc.perform(get("/api/todos")
                      .param("assigneeEmail", "alice@example.com")
                      .contentType(MediaType.APPLICATION_JSON))
              .andExpect(status().isOk())
              .andExpect(jsonPath("$", hasSize(0)));

      verify(todoService, times(1)).getTodosByUserEmail("alice@example.com");
   }
   
   // Further tests go here
```

### Task 6.2: Sample tests for endpoints

<details>
<summary><b>Examples (Click to expand)</b></summary>

### Testing GET Endpoints

**Test GET by email (Error path)**

```java
@Test
void testGetTodosByUserEmail_nonExistingUserRequested_returnsNotFound() throws Exception {
   // Arrange
   when(todoService.getTodosByUserEmail("nonexistent@example.com"))
           .thenThrow(new EntityNotFoundException("User"));

   // Act & Assert
   mockMvc.perform(get("/api/todos")
                   .param("assigneeEmail", "nonexistent@example.com")
                   .contentType(MediaType.APPLICATION_JSON))
           .andExpect(status().isNotFound());

   verify(todoService, times(1)).getTodosByUserEmail("nonexistent@example.com");
}
```

**Test GET by ID:**

```java
@Test
void testGetTodoById_existingTodoRequested_returnsTodo() throws Exception {
   // Arrange
   String todoId = "todo-1";
   when(todoService.getTodoById(todoId)).thenReturn(testTodo1);

   // Act & Assert
   mockMvc.perform(get("/api/todos/{id}", todoId)
                   .contentType(MediaType.APPLICATION_JSON))
           .andExpect(status().isOk())
           .andExpect(jsonPath("$.id", is("todo-1")))
           .andExpect(jsonPath("$.description", is("Complete project")))
           .andExpect(jsonPath("$.done", is(false)))
           .andExpect(jsonPath("$.assigneeName", is("Alice")))
           .andExpect(jsonPath("$.assigneeEmail", is("alice@example.com")));

   verify(todoService, times(1)).getTodoById(todoId);
}

@Test
void testGetTodoById_nonExistingTodoRequested_returnsNotFound() throws Exception {
   // Arrange
   String todoId = "non-existing";
   when(todoService.getTodoById(todoId)).thenThrow(new EntityNotFoundException("Todo"));

   // Act & Assert
   mockMvc.perform(get("/api/todos/{id}", todoId)
                   .contentType(MediaType.APPLICATION_JSON))
           .andExpect(status().isNotFound());

   verify(todoService, times(1)).getTodoById(todoId);
}
```

### Testing POST Endpoints

```java
@Test
void testCreateTodo_validRequestProvided_createsAndReturnsTodo() throws Exception {
   // Arrange
   when(todoService.createTodo(any(CreateTodoRequest.class))).thenReturn(testTodo1);

   // Act & Assert
   mockMvc.perform(post("/api/todos")
                   .contentType(MediaType.APPLICATION_JSON)
                   .content(objectMapper.writeValueAsString(createTodoRequest)))
           .andExpect(status().isCreated())
           .andExpect(jsonPath("$.id", is("todo-1")))
           .andExpect(jsonPath("$.description", is("Complete project")))
           .andExpect(jsonPath("$.done", is(false)))
           .andExpect(jsonPath("$.assigneeName", is("Alice")))
           .andExpect(jsonPath("$.assigneeEmail", is("alice@example.com")));

   verify(todoService, times(1)).createTodo(any(CreateTodoRequest.class));
}

@Test
void testCreateTodo_nonExistingAssigneeEmail_returnsNotFound() throws Exception {
   // Arrange
   when(todoService.createTodo(any(CreateTodoRequest.class)))
           .thenThrow(new EntityNotFoundException("User"));

   // Act & Assert
   mockMvc.perform(post("/api/todos")
                   .contentType(MediaType.APPLICATION_JSON)
                   .content(objectMapper.writeValueAsString(createTodoRequest)))
           .andExpect(status().isNotFound());

   verify(todoService, times(1)).createTodo(any(CreateTodoRequest.class));
}
```

### Testing PATCH and DELETE

**Test PATCH:**

```java
@Test
void testSetDone_existingTodoRequested_updatesDoneStatus() throws Exception {
   // Arrange
   String todoId = "todo-1";
   TodoResponse updatedTodo = new TodoResponse("todo-1", "Complete project", true, "Alice", "alice@example.com");
   when(todoService.setDone(eq(todoId), eq(true))).thenReturn(updatedTodo);

   // Act & Assert
   mockMvc.perform(patch("/api/todos/{id}/done", todoId)
                   .contentType(MediaType.APPLICATION_JSON)
                   .content("true"))
           .andExpect(status().isOk())
           .andExpect(jsonPath("$.id", is("todo-1")))
           .andExpect(jsonPath("$.description", is("Complete project")))
           .andExpect(jsonPath("$.done", is(true)))
           .andExpect(jsonPath("$.assigneeName", is("Alice")))
           .andExpect(jsonPath("$.assigneeEmail", is("alice@example.com")));

   verify(todoService, times(1)).setDone(todoId, true);
}
```

**Test DELETE:**

```java
@Test
void testDeleteTodo_existingTodoRequested_deletesSuccessfully() throws Exception {
   // Arrange
   String todoId = "todo-1";
   doNothing().when(todoService).deleteTodo(todoId);

   // Act & Assert
   mockMvc.perform(delete("/api/todos/{id}", todoId)
                   .contentType(MediaType.APPLICATION_JSON))
           .andExpect(status().isNoContent());

   verify(todoService, times(1)).deleteTodo(todoId);
}

@Test
void testDeleteTodo_nonExistingTodoRequested_returnsNotFound() throws Exception {
   // Arrange
   String todoId = "non-existing";
   doThrow(new EntityNotFoundException("Todo")).when(todoService).deleteTodo(todoId);

   // Act & Assert
   mockMvc.perform(delete("/api/todos/{id}", todoId)
                   .contentType(MediaType.APPLICATION_JSON))
           .andExpect(status().isNotFound());

   verify(todoService, times(1)).deleteTodo(todoId);
}
```

</details>

---

## Part 7: Running Tests and Coverage

### Task 7.1: Running Tests

**From command line:**

```bash
# Run all tests
./gradlew test

# Run tests from specific package
./gradlew test --tests "ro.unibuc.prodeng.service.*"

# Run specific test class
./gradlew test --tests UserServiceTest

# Run specific test method
./gradlew test --tests UserServiceTest.testGetAllUsers_withMultipleUsers_returnsAllUsers

# Run tests continuously (re-run on code change)
./gradlew test --continuous
```

**From IntelliJ IDEA:**
- Right-click on test class → Run
- Keyboard shortcut: `Ctrl+Shift+F10` (Windows/Linux) or `⌃⇧R` (Mac)
- Run all tests: Right-click on `test` folder → Run Tests

**From VS Code:**
- Use Testing sidebar
- Click play button next to test method
- Run all tests from command palette

### Task 7.2: Understanding Test Reports

After running tests, view the HTML report: open `build/reports/tests/test/index.html` (in Codespaces: Right Click HTML -> `Open with Live Server`).

**Report sections:**
- **Test Summary:** Total tests, failed, ignored
- **Packages:** Tests organized by package
- **Classes:** Individual test classes
- **Tests:** Select a class to see each test method inside it, with duration and result

### Task 7.3: Test Coverage with JaCoCo

JaCoCo is a code coverage library that integrates with Gradle to measure what percentage of your code is covered by tests. 

Generally, the higher code coverage is, the more safe the code is considered, due to being secured by tests.

Note JaCoCo plugin in `build.gradle`:

```gradle
test {
	outputs.dir snippetsDir
	useJUnitPlatform {
		excludeTags ("IntegrationTest", "E2E")
	}
	finalizedBy jacocoTestReport
}

jacoco {
	toolVersion = "0.8.9"
}

jacocoTestReport {
	dependsOn test
	reports {
		xml.required = true
		html.required = true
	}
	afterEvaluate {
		classDirectories.setFrom(files(classDirectories.files.collect {
			fileTree(dir: it, exclude: [
				'**/config/**',
				'**/exception/**',
				'**/model/**',
				'**/repository/**',
				'**/request/**',
				'**/response/**',
				'**/*Application.class'
			])
		}))
	}
}
```

The task `jacocoTestReport` is configured to generate coverage reports both in HTML format (human readable) and XML format, which can be more easily interpreted by automated checks (CI/CD).

`afterEvaluate` is configured to exclude specific packages from coverage evaluation. These packages are considered to either not be testable or not bring value in unit testing, since when tested by themselves in isolation, without interacting with other components (as opposed to integration testing - lab 5), these classes do not contain much logic to test. 

Unit test coverage should concentrate on pieces of code where unit tests bring value (such as services, controllers).

**Generate coverage report:**

```bash
./gradlew jacocoTestReport
```

**View coverage report: open `build/reports/jacoco/test/html/index.html`**

**Report shows:**
- **Overall coverage percentage**
- **Coverage by package**
- **Coverage by class**
- **Line-by-line coverage** (green = covered, red = not covered, yellow = partially covered)

### Task 7.4: Improving Coverage

**Coverage metrics:**
- **Line coverage:** % of code lines executed
- **Branch coverage:** % of decision branches (if/else) tested

**Goal: >80% coverage on:**
- Lines
- Branches

**Finding uncovered code:**

1. Open coverage report
2. Click on a package
3. Click on a class with low coverage
4. See which lines are red (not covered)
5. Write tests to cover those lines

**Example:**

```java
// This method has 2 branches
public String getUserStatus(UserEntity user) {
    if (user.isActive()) {
        return "Active";  // Branch 1
    } else {
        return "Inactive";  // Branch 2
    }
}

// To get 100% branch coverage, test both:
@Test
void testGetUserStatus_whenActive_returnsActive() {
    user.setActive(true);
    assertEquals("Active", service.getUserStatus(user));
}

@Test
void testGetUserStatus_whenInactive_returnsInactive() {
    user.setActive(false);
    assertEquals("Inactive", service.getUserStatus(user));
}
```

---

## Part 8: Best Practices and Common Patterns

### Task 8.1: Test Naming Conventions

**Use descriptive names that explain the test:**

✅ **Good:**
```java
testCreateUser_withValidData_savesUserSuccessfully()
testCreateUser_withDuplicateEmail_throwsIllegalArgumentException()
testGetUserById_whenUserExists_returnsUser()
testGetUserById_whenUserNotFound_throwsEntityNotFoundException()
```

❌ **Bad:**
```java
testCreate()
testUser()
test1()
testMethod()
```

**Pattern:**
```
test[MethodName]_[Scenario]_[ExpectedResult]
```

### Task 8.2: AAA Pattern (Arrange-Act-Assert)

**Structure every test with AAA:**

```java
@Test
void testExample() {
    // ARRANGE - Set up test data and expectations
    UserEntity user = new UserEntity();
    user.setId("123");
    when(repository.findById("123")).thenReturn(Optional.of(user));
    
    // ACT - Execute the method being tested
    UserEntity result = service.getUserById("123");
    
    // ASSERT - Verify the results
    assertNotNull(result);
    assertEquals("123", result.getId());
    verify(repository).findById("123");
}
```

### Task 8.3: Parametrized Tests

**Where relevant, test same logic with multiple inputs:**

```java
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;
import org.junit.jupiter.params.provider.CsvSource;

@ParameterizedTest
@ValueSource(strings = {"", " ", "  ", "\t", "\n"})
void testCreateUser_withBlankName_throwsException(String blankName) {
    CreateUserRequest request = new CreateUserRequest();
    request.setName(blankName);
    request.setEmail("test@example.com");
    
    assertThrows(ValidationException.class, 
        () -> service.createUser(request));
}

@ParameterizedTest
@CsvSource({
    "john@example.com, true",
    "invalid-email, false",
    "@example.com, false",
    "john@, false"
})
void testEmailValidation(String email, boolean expected) {
    assertEquals(expected, validator.isValidEmail(email));
}
```

---

## Homework Assignment

### Requirements

By the next lab, your team must:

1. **Achieve >80% test coverage**
   - Lines: >80%
   - Branches: >80%

2. **Follow best practices**
   - AAA pattern used consistently
   - Descriptive test names
   - Proper use of mocks
   - No test dependencies (unit tests run independently)

### Deliverables

- [ ] All tests pass (`./gradlew test` succeeds)
- [ ] Coverage report generated (`./gradlew jacocoTestReport`)
- [ ] Coverage exceeds 80% for all metrics
- [ ] Tests committed and merged to main branch
- [ ] Each team member wrote tests for their features
- [ ] Pull requests show test additions

---

## Useful Resources

### JUnit and Testing
- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [Mockito Documentation](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html)
- [Spring Boot Testing Guide](https://spring.io/guides/gs/testing-web/)
- [Test Coverage - Baeldung](https://www.baeldung.com/jacoco)

### Best Practices
- [Unit Testing Best Practices](https://www.baeldung.com/java-unit-testing-best-practices)
- [Test Naming Conventions](https://dzone.com/articles/7-popular-unit-test-naming)
- [Writing Clean Tests](https://medium.com/@lxmsc/how-to-write-clean-unit-tests-5b66bda5fc93)

### Video Tutorials
- [JUnit 5 Tutorial](https://www.youtube.com/watch?v=flpmSXVTqBI)
- [Mockito Tutorial](https://www.youtube.com/watch?v=d2FKUkRKMXY)

---

<details>
<summary><b>Summary (Click to expand)</b></summary>

In this lab, you learned:
- The importance and types of testing
- JUnit 5 fundamentals and assertions
- Mocking with Mockito
- Testing service layer with unit tests
- Testing controller layer with MockMvc
- Running tests and generating coverage reports
- Best practices for writing effective tests

</details>

**Next lab:** Integration Testing, End-to-End Testing, and Performance Testing!

---
