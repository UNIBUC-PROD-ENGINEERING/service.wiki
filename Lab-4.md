# Overview

In this lab, you'll implement a couple of unit tests for your project.
Overall, your test coverage will have to be >80%.

IntelliJ IDEA works with multiple testing frameworks, one of them being JUnit and this is what you'll be using today.

 
# Prepare your project for testing 
Open the _build.gradle_ file and configure it for JUnit.

* Make sure you have the following section


```    

    test {
       useJUnitPlatform()
    }

```

* To the **dependencies** section, add

```

    testImplementation 'org.junit.jupiter:junit-jupiter-api:5.3.1'

    testRuntimeOnly 'org.junit.jupiter:junit-jupiter-engine:5.3.1'

```

# Create tests

In IntelliJ, you can create a test class directly from the source code.
Just place the caret at the class definition for which you want to create the test, press Alt+Enter, and then select Create Test.

Example
```
package ro.unibuc.hello;

import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import ro.unibuc.hello.dto.Greeting;

@SpringBootTest
class GreetingTests {
    Greeting myGreeting = new Greeting(1, "John");

    @Test
    void test_content(){
        Assertions.assertSame("John", myGreeting.getContent());
    }
    @Test
    void test_id(){
        Assertions.assertEquals(1, myGreeting.getId());
    }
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

---

What do you see? How much coverage do your current tests have?

# Write more tests

Identify which test cases you might have missed, implement them.

Repeat until you've got a coverage of more than 80% (classes, methods, lines).


***


Useful Resources: 
* https://www.jetbrains.com/help/idea/tests-in-ide.html
* https://www.guru99.com/test-coverage-in-software-testing.html