# Overview

In this lab, you'll implement a couple of unit tests for your project.
Overall, your test coverage will have to be >80%.

IntelliJ IDEA works with multiple testing frameworks, one of them being JUnit and this is what you'll be using today.

 
# Prepare your project for testing 
Open the _build.gradle_ file and configure it for JUnit.

* Make sure you have the following section


```gradle

    test {
       useJUnitPlatform()
    }

```

* To the **dependencies** section, add

```gradle

    testImplementation 'org.junit.jupiter:junit-jupiter-api:5.3.1'

    testRuntimeOnly 'org.junit.jupiter:junit-jupiter-engine:5.3.1'

```

# Create unit tests

In IntelliJ, you can create a test class directly from the source code.
Just place the caret at the class definition for which you want to create the test, press Alt+Enter, and then select Create Test.

### Unit Tests configuration
```java
class GreetingsControllerTest {

    // Declares a mock object of type GreetingsService to simulate behavior during testing.
    @Mock
    private GreetingsService greetingsService;

    // Injects mock dependencies into the GreetingsController instance to be tested.
    @InjectMocks
    private GreetingsController greetingsController;

    // Declares a MockMvc object, which provides methods for sending HTTP requests to the controller and validating the responses.
    private MockMvc mockMvc;

    // This method is annotated with @BeforeEach, indicating that it runs before each test method. It initializes the mocks using 
    // MockitoAnnotations.openMocks(this), and sets up the MockMvc instance by building a standalone setup of the GreetingsController using 
    // MockMvcBuilders.standaloneSetup(greetingsController).build().
    @BeforeEach
    public void setUp() {
        MockitoAnnotations.openMocks(this);
        mockMvc = MockMvcBuilders.standaloneSetup(greetingsController).build();
    }
```

### Unit Tests Examples
```java
 @Test
    void test_getAllGreetings() throws Exception {
        // Arrange
        List<Greeting> greetings = Arrays.asList(new Greeting("1", "Hello"), new Greeting("2", "Hi"));
        when(greetingsService.getAllGreetings()).thenReturn(greetings);

        // Act & Assert
        mockMvc.perform(get("/greetings"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$[0].id").value("1"))
            .andExpect(jsonPath("$[0].content").value("Hello"))
            .andExpect(jsonPath("$[1].id").value("2"))
            .andExpect(jsonPath("$[1].content").value("Hi"));
    }

    @Test
    void test_createGreeting() throws Exception {
        // Arrange
        Greeting newGreeting = new Greeting("1", "Hello, World!");
        when(greetingsService.saveGreeting(any(Greeting.class))).thenReturn(newGreeting);
    
        // Act & Assert
        mockMvc.perform(post("/greetings")
               .content("{\"content\":\"Hello, World!\"}")
               .contentType(MediaType.APPLICATION_JSON))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$.id").value("1"))
               .andExpect(jsonPath("$.content").value("Hello, World!"));
    }
    
    @Test
    void test_updateGreeting() throws Exception {
        // Arrange
        String id = "1";
        Greeting updatedGreeting = new Greeting(id, "Updated Greeting");
        when(greetingsService.updateGreeting(eq(id), any(Greeting.class))).thenReturn(updatedGreeting);
    
        // Act & Assert
        mockMvc.perform(put("/greetings/{id}", id)
               .content("{\"content\":\"Updated Greeting\"}")
               .contentType(MediaType.APPLICATION_JSON))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$.id").value("1"))
               .andExpect(jsonPath("$.content").value("Updated Greeting"));
    }
    
    @Test
    void test_deleteGreeting() throws Exception {
        String id = "1";
        Greeting greeting = new Greeting(id, "Hello");
        when(greetingsService.saveGreeting(any(Greeting.class))).thenReturn(greeting);
    
        // add greeting
        mockMvc.perform(post("/greetings")
               .content("{\"content\":\"Hello\"}")
               .contentType(MediaType.APPLICATION_JSON))
               .andExpect(status().isOk());
    
        // delete greeting
        mockMvc.perform(delete("/greetings/{id}", id))
               .andExpect(status().isOk());
    
        verify(greetingsService, times(1)).deleteGreeting(id);
    
        // check if greeting is deleted
        mockMvc.perform(get("/greetings"))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$").isEmpty());
    }

```

# Run tests

## IntelliJ
Select the module/package and launch the "Run Context Configuration" action. By default, it is mapped to Ctrl+Shift+F10 or ⌃⇧R.

## Terminal
To run tests from the terminal, run
```shell
./gradlew test
```

A HTML report of the tests will be generated in `./build/reports/tests/test/index.html`

## VSCode

In VSCode you should be able to use the `Testing` tab to run existing tests.

# Explore test results and fix failed test cases

After running the tests, you'll be able to see a detailed overview of which tests failed and why, if any.

In the Event log tab, you'll be able to see how many tests failed and how many have passed.

Fix the failed tests.

# Run with coverage

In Software testing, test coverage is a metric that measures the amount of testing performed by a set of tests.
In simple terms, it shows you how much of your code you exercised by running the current tests.

### IntelliJ

Run tests with coverage from Run -> Run 'Tests in ... with Coverage'

### Terminal

To run tests with coverage in the terminal, we can use the [jacoco gradle plugin](https://docs.gradle.org/current/userguide/jacoco_plugin.html):
```shell
./gradlew jacocoTestReport
```

A HTML coverage report will be generated in `./build/reports/jacoco/test/html/index.html`
The coverage can be visualised by using "Live Server Extension": right click on reports and go index.html folder.
<img width="1104" alt="image" src="https://github.com/UNIBUC-PROD-ENGINEERING/service/assets/61597725/561bc5d2-6f59-451d-814e-52b0f9539431">


---

What do you see? How much coverage do your current tests have?

# Write more tests

Identify which test cases you might have missed, implement them.

Repeat until you've got a coverage of more than 80% (classes, methods, lines).


***


Useful Resources: 
* https://www.jetbrains.com/help/idea/tests-in-ide.html
* https://www.guru99.com/test-coverage-in-software-testing.html